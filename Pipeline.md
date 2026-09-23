# The pipeline

One `DirectionPipeline`, instantiated twice. Nothing in the class knows which
direction it is beyond its config: `IN` reads the remote track and speaks into
your headphones, `OUT` reads your microphone and speaks into the virtual mic.

```mermaid
sequenceDiagram
    participant REC as pw-record
    participant VAD as SilenceGate
    participant ASR as RecognitionWorker
    participant SEG as Segmenter
    participant PIPE as DirectionPipeline
    participant PLAY as Playout
    participant DUCK as DuckControl

    REC->>VAD: 100 ms block
    VAD->>ASR: forward; silence dropped past a 500 ms tail
    ASR->>SEG: every result, interim and final
    Note over SEG: an interim commits only what the one before it agreed on
    SEG->>PIPE: Unit
    PIPE->>PIPE: translate, about 350 ms
    PIPE->>PLAY: begin, queued and empty
    Note over PLAY: synthesis has not started; the entry grows as chunks arrive
    loop 240 ms of audio every 30 ms
        PIPE->>PLAY: append
    end
    PLAY->>DUCK: close, once 400 ms is buffered
    PIPE->>PLAY: finish
    alt more of this run is coming
        PIPE->>PLAY: expect_continuation
        Note over DUCK: stays shut across the gap, bounded at 2 s
    else the utterance ended
        PLAY->>DUCK: open
    end
```

The listener hears the sentence begin while the rest is still synthesising:
playout starts on the **first** chunk, not the last, and synthesis runs
4.7-7.1x faster than playback so it stays ahead once started. Note also that
`begin()` is called before any audio exists — the queue entry is a buffer that
fills, which is why an unstartable head needs a bound of its own.

Measured medians over 17 utterances: recognition 676 ms, translation 350 ms,
synthesis 872 ms for a whole utterance. Playout starts on the first chunk
rather than the last, so what the listener waits for is about 200 ms of that
synthesis — roughly **1.2 s end to end**. See
[[Latency and Cost|Latency-and-Cost]].

## The silence gate

`webrtcvad` at aggressiveness 2, with a **500 ms tail** after every utterance so
the engine has enough trailing audio to finalise.

This is the single biggest cost lever in the project — see
[[Latency and Cost|Latency-and-Cost]] for what it is worth in money, and why
`doctor` treats a missing `webrtcvad` as a failure rather than degrading
quietly.

## Keepalive lives in the worker, not the gate

If the gate simply stopped forwarding during silence, the recognition stream
would time out. So `RecognitionWorker` sends a silence block every 2 s when
nothing else has gone out.

It has to live there rather than in the gate, because **an unlinked PipeWire
capture node delivers zero bytes, not silence**. The gate never sees anything
at all in that case, so it has nothing to react to. The worker, which is
driving the stream, does.

That same fact is why `no_audio` is tracked separately from `dead_air`: nothing
arriving and nothing coming out are different failures with different causes,
and the arrival counter on the capture queue is the only place the first one is
visible.

## Stream rotation

Google caps `StreamingRecognize` at 5 minutes. sidetap rotates at **240 s**,
building a fresh stream and timeline.

```mermaid
sequenceDiagram
    participant W as RecognitionWorker
    participant SC as StreamClock
    participant AT as AudioTimeline
    participant G as Google StreamingRecognize

    W->>G: open stream 1
    W->>G: only the blocks that passed the gate
    Note over AT: a result at t = 30 s means 30 s into what was SENT, not into the call
    SC-->>W: should_rotate, 240 s elapsed
    Note over SC: Google caps one stream at 5 minutes, measured in elapsed time
    W->>G: close
    W->>SC: rotated, carrying the last chunk's session-absolute timestamp
    Note over SC: not the amount of audio sent, and not passed through absolute first
    W->>G: open stream 2
    Note over G: a fresh stream numbers its results from zero
    G-->>W: result at stream t = 3 s
    W->>W: maps to session t of about 243 s
```

Two details in there were each a bug first. What `rotated()` carries forward is
the **session-absolute timestamp of the last chunk**, taken straight from
`AudioChunk.t_start` — not the amount of audio sent, and not passed through
`absolute()` first, which double-applies the offset and compounds on every
rotation. And because a fresh stream numbers its results from zero, dropping
the offset would restart every timestamp after the first rotation and stop the
transcript's two columns lining up.

Note the two clocks diverging: 240 s of wall clock is a much smaller amount of
audio actually sent — the gate dropped the rest. (How much depends entirely on
how talkative the call is; the figure in the diagram is illustrative, not
measured.) Rotation is driven by wall
clock (the API limit is wall clock), while transcript timestamps come from the
audio timeline. Confusing them drifts the transcript by the amount of silence
removed.

## The segmenter seam

Recognition is **Chirp 2** (`chirp_2`) in `europe-west4`. Not Chirp 3, which
Google withdrew from general availability — it now returns 403 for every locale.
Not Frankfurt either: `chirp_2` does not exist there, and the models that do
(`long`, `short`) accept `en-US` but reject `ru-RU`. Synthesis is a different
model generation, **Chirp 3 HD**, which is unaffected.

Two segmenters ship. `FinalsOnlySegmenter` emits one `Unit` per final result.
**`LocalAgreementSegmenter` is the default**, and commits the longest word
prefix that two consecutive *interim* hypotheses agree on, cut at the last
clause boundary inside it. `--no-early-commit` selects the other.

### What committing early is worth, and what it is not

Not a second per sentence. Measured (`docs/experiments/06-interim-cadence.md`),
Chirp emits **no interim results at all** for short turn-taking utterances, so
there is nothing for a prefix comparison to work on and ordinary conversation
is untouched — including its transcript spans, which a test pins against
`FinalsOnlySegmenter`.

What it buys is the monologue. 34.8 s of continuous speech produced one final
at 7.4 s and then **nothing for 29.3 s**; because routing is full replacement,
the listener hears only untranslated speech for all of it. That becomes a
commit roughly every 5 s.

It is **self-limiting with no constant to tune**: interims arrive once per 5.0 s
of sent audio, so two agreeing hypotheses need about 11 s of continuous speech.
Below that both classes behave identically. A length threshold in the code
would be a second, worse copy of a bound the API already imposes.

### Two agreements, not one

Measured rather than nominal. In the captured monologue the final inserted a
word thirteen from the end of text that had already appeared in one interim.
Two agreements leave that tail uncommitted; one would have spoken text the
final then contradicted, and a synthesised voice cannot take a word back.

Two more decisions come from the same capture. The comparison **key** is
lowercased and stripped of punctuation *at a token's edges only* — `Что` became
`что` and `сверхурочно.` became `сверхурочно,` between two hypotheses whose
words were identical, so comparing surfaces finds a common prefix of zero
characters and the feature silently does nothing; stripping punctuation
throughout instead would key `1.2` and `12` the same. And the **em dash is
deliberately not a clause boundary**: Russian uses it both to separate clauses
and to stand in for the missing copula, and cutting at a copula hands the
translator a subject with no predicate.

### Alignment is by content, never by position

What has been spoken aloud is tracked, and each candidate is aligned against it
before anything is emitted. Slicing by a word *count* was the original design
and it was wrong: when Chirp revises or re-windows a hypothesis, positions
shift, and on a real call that re-spoke 64 words.

Three arms, tried in order:

1. the longest **suffix** of what was spoken that is a **prefix** of the
   candidate — the ordinary case;
2. containment — a candidate wholly inside what was spoken emits nothing;
3. the longest run of the spoken tail found **anywhere** in the candidate,
   requiring at least `MIN_ANCHOR = 8` words, which catches a re-window that
   reaches back past the first commit.

`MIN_ANCHOR` is a safety floor rather than a tuning knob. Lower it and an
ordinary phrase recurring in new speech anchors instead, silently dropping the
new words in front of it — coincidental runs on a real call reached six. A few
repeated words from a re-window shorter than eight are the intended cost, and
the drop is logged.

A stream restart falls out of the same rule: no overlap means the whole
utterance is new, which is exactly right, and no special case is needed.

## Playout, streaming, and the lag cap

Playout writes 20 ms chunks to one long-lived `pw-cat --playback`. There is no
`sleep` anywhere in the loop: `pw-cat` blocking when its buffer is full *is* the
clock. A sleep-paced loop was measured drifting −0.69%, which starves the sink.

The stdin pipe is shrunk to **16 KiB** with `F_SETPIPE_SZ`, which took about
960 ms off every translation — see [[Latency and Cost|Latency-and-Cost]].

A queue entry is an `Utterance` whose audio **is still arriving**: `_speak`
appends each synthesis chunk as it comes back, while the playout thread reads
from the same buffer through a reader offset. One entry is still one sentence,
which is what the lag cap, the drop counter and the transcript all rest on.

Four rules govern an utterance that is not yet complete:

- It does not start until it holds **400 ms** of audio, or is closed. That
  costs about 30 ms — the second chunk lands 30 ms after the first — and
  doubles the margin available to absorb a stall.
- If it has started and then runs dry, the duck **stays shut** across the gap
  rather than letting a burst of the original through mid-sentence — bounded
  at **2 s**, after which the utterance is given up on and the original
  returns. See [[Failure Modes|Failure-Modes]].
- Between two clauses of one sentence the queue drains although the sentence is
  not over, so `expect_continuation` holds the duck shut across that gap too —
  on **its own** counter, and armed only once playout has accepted audio. See
  [Failure Modes](Failure-Modes).
- The **lag cap** never drops an utterance that is still arriving: its final
  duration is unknown, so trimming it cannot be shown to help.

The lag cap drops queued utterances once the backlog exceeds **20 s**
(`--lag-cap`), which bounds how far behind the conversation you can drift.
Anything not fully heard is still written to the transcript, marked with why —
audio lost without a marker reads back as silence. What provokes it, and why it
is a property of the design rather than a bug, is in
[[Latency and Cost|Latency-and-Cost]].
