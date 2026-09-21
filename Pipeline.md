# The pipeline

One `DirectionPipeline`, instantiated twice. Nothing in the class knows which
direction it is beyond its config: `IN` reads the remote track and speaks into
your headphones, `OUT` reads your microphone and speaks into the virtual mic.

![one utterance end to end](images/utterance-sequence.png)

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

![rotation](images/rotation.png)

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

`FinalsOnlySegmenter` today: one `Unit` per final result. Simple and correct.

The seam exists for **LocalAgreement-2**, which commits a clause as soon as two
consecutive interim hypotheses agree on it, rather than waiting for the engine
to declare a sentence final. That is worth roughly a second per utterance.

Which is why `DirectionPipeline.handle()` passes **every** result to the
segmenter, interims included, even though today's implementation discards them.
Filtering interims out before the seam would leave no future segmenter able to
see the input its algorithm needs — the seam would be decorative.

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

Three rules govern an utterance that is not yet complete:

- It does not start until it holds **400 ms** of audio, or is closed. That
  costs about 30 ms — the second chunk lands 30 ms after the first — and
  doubles the margin available to absorb a stall.
- If it has started and then runs dry, the duck **stays shut** across the gap
  rather than letting a burst of the original through mid-sentence — bounded
  at **2 s**, after which the utterance is given up on and the original
  returns. See [[Failure Modes|Failure-Modes]].
- The **lag cap** never drops an utterance that is still arriving: its final
  duration is unknown, so trimming it cannot be shown to help.

The lag cap drops queued utterances once the backlog exceeds **20 s**
(`--lag-cap`), which bounds how far behind the conversation you can drift.
Anything not fully heard is still written to the transcript, marked with why —
audio lost without a marker reads back as silence. What provokes it, and why it
is a property of the design rather than a bug, is in
[[Latency and Cost|Latency-and-Cost]].
