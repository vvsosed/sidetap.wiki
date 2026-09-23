# Failure modes

Every fail-safe in sidetap answers one question:

> **If this breaks mid-call, does the user still hear the person they are
> talking to?**

Silence is the worst outcome. Hearing the other party untranslated is a
degraded call; hearing nothing is a broken one with no way to tell why.

```mermaid
stateDiagram-v2
    state "OPEN, you hear the original" as Open
    state "CLOSED, original silenced" as Closed
    state "HELD, mid-sentence gap" as Starved
    state "HELD, between two clauses" as Hold

    [*] --> Open: starts open, deliberately
    Open --> Closed: a translation begins playing
    Closed --> Open: nothing left to speak
    Closed --> Starved: synthesis ran dry mid-sentence
    Starved --> Closed: more audio arrived
    Starved --> Open: 2 s bound reached, utterance given up on
    Closed --> Hold: queue drained, but more of this sentence is coming
    Hold --> Closed: the next clause plays
    Hold --> Open: the final arrived, or the 2 s bound was reached
```

This cycles **on every playout tick**, with no user involvement, and
`DuckControl` calls `wpctl` only on a transition — one call per utterance
rather than fifty a second. Neither HELD state is a third `DuckControl` state:
the class holds one boolean and `close()` is idempotent, so holding shut costs
no extra call. What differs is that playout declines to reopen.

The duck cycles automatically on every playout tick. **Bypass** and **mute** are
separate, manual overrides that sit on top of it rather than states of it — they
are covered in [[Operating]]. They are tracked as two flags rather than read
back off the playout they share, because both end in the same suppressed
state and reading it could not tell them apart.

## The duck defaults to open

`DuckControl` starts open and only ever closes while it is actively writing
speech. If sidetap crashes, the recognition stream dies, or a translation
fails, the duck is left open and the original remains audible.

Closed-by-default would invert this: any failure would cut you off from the
call entirely, by the tool meant to help you follow it.

### The two cases where it stays shut on purpose

Both are deliberate silences, and both are bounded for exactly the reason this
page exists.

**A sentence that runs dry.** Playout starts an utterance before synthesis has
finished, so it can run out part-way through. Reopening for that gap would let
a burst of the untranslated original through the middle of a translated
sentence, which is more jarring than a brief silence.

**A gap between two clauses of one sentence.** Committing early means the queue
drains between clauses although the sentence is not over. Without a hold, the
original would leak through roughly every 5 s of a monologue.

After **2 s** each gives up, the duck reopens, and the original returns. A duck
that stayed shut would leave the other party talking to someone who cannot hear
them, and `Playout.run`'s `finally` cannot clear it if the thread is blocked
rather than dying.

The two count on **separate** counters, and that separation was itself a bug
fix: sharing one let a hold spend an incoming clause's start budget and
truncate it — measured at 10 ticks instead of 100. The continuation hold is
cleared only by a chunk actually written or by `flush()`, never by arming,
because a bound the caller can renew is not a bound: before that was fixed, a
probe arming every 50 ticks with nothing ever queued held the duck shut for the
entire 100 000-tick run. Worst case after the fix is **99 ticks, 1.98 s**,
across every adversarial pattern tried. `pipeline._speak` arms it only after
playout has accepted audio, so a direction whose translator is down cannot
re-arm it at all.

Two things follow from that, and both were bugs before they were rules:

- The drop callback writes the transcript, so it runs **after** the playout
  lock is released. Under the lock, a slow disk froze the playout thread with
  the duck wherever it was last set. Reproduced while fixing it, by blocking
  the callback for three seconds: one tick got through, against the fifty a
  second a healthy loop runs at.
- The synthesis stream carries a **30 s deadline**. Without one a hung RPC
  parked a direction indefinitely with its health marker still green, because
  health is only set when the loop exits.

There is no dead-air watch on the inbound direction, deliberately: a stall
there is not silent. Playout goes idle, the duck opens, and the remote party's
untranslated voice becomes audible on its own — a faster signal than any alarm.
Outbound needs the watch precisely because you cannot hear what the far end
hears.

The same reasoning governs `set_volume`, which returns `False` rather than
raising, and only flips the internal flag on a **successful** call. Flipping it
regardless would desync the flag from the real volume, and the next transition
would decide it was already in the target state and skip retrying.

## One direction dying does not drop the call

A bad `--their-lang` is a fatal, non-retryable configuration error — for **that
direction**. The two directions carry different language codes, so a failure in
one says nothing about the other.

`stop` is therefore per-direction. Only when both are dead does the session
stop. A dead IN direction still leaves the remote party audible; a dead OUT
direction trips the dead-air alarm. The user is told loudly rather than having
the call dropped out from under them.

## Two different alarms, named separately

| Alarm | Meaning | Where it comes from |
|---|---|---|
| `NO AUDIO ARRIVING` | Nothing is reaching the capture queue | Arrival counter stops advancing |
| `DEAD AIR` | You spoke and nothing came out the far end | Gap between a final and audio queued |

They sit at opposite ends of the pipeline and need opposite responses, so they
are named rather than merely coloured. The no-audio watch is armed for the mic
immediately, but for the inbound direction only once the router has actually
rewired a stream — otherwise starting sidetap before the call, which is
ordinary, alarms every time and trains the real warning out of the user.

## Losing audio silently is treated as a bug

Both capture queues drop rather than block, because blocking would stall
`pw-record` itself. But every drop is **counted and surfaced**:

- capture drops → polled into `Metrics` by a health thread
- playout drops → written to the transcript, marked with **why**

There are three such markers, because the causes are genuinely different and a
marker that names the wrong one is worse than a vague one:

The first is deliberately vague about the cause. Four things produce it — the
lag cap, bypass, mute and `f` — and `transcript.py` names none of them, because
an earlier wording said "backlog dropped" and read as the lag cap even when the
user had pressed bypass and the backlog never fired. A marker that names the
wrong mechanism is worse than one that names none.

| Marker | What happened |
|---|---|
| `_(not spoken)_` | Something discarded it before playout started |
| `_(not spoken: synthesis stalled)_` | The producer went quiet before a chunk played |
| `_(cut short before the end)_` | It was playing, and stopped |

The source line is written in every case. Losing the row loses the other
party's sentence with it, so it reads back as though they never spoke.

The reference implementation this project grew from had a bug where a network
outage overflowed a queue, the drops were logged, and the output carried no
marker — so a lost stretch of conversation read back as if nobody had been
talking. Anywhere audio can be lost, sidetap leaves a mark.

## Errors must be visible

Every run writes a log file beside its own transcript — `<--out>/<session>.log`
— and prints the path before the TUI starts. Stderr is added on top of that
only under `--no-tui`, because Textual paints over the whole screen and every
line written there is destroyed as it is written. A session that cannot write
to `--out` falls back to `~/.local/state/sidetap/sidetap.log`.

This was not theoretical. A real run failed with both directions dying on a 403
at the first audio block; the panes went red, and the reason existed nowhere the
user could reach it.

## The graph always goes back

`shutdown()` restores the audio graph in a `finally`, even when joining workers
raised, and even when the session failed during setup. `run_session` wraps both
`setup()` **and** `start()`, because `start()` runs after the graph has already
been rewired and can still fail — `capture.start()` can time out, and building
a recognition client is a live network call that can fail for the second
direction after the first succeeded.

A `kill -9` is covered by the journal instead: `doctor --repair`, and an
automatic `repair()` at every startup.

## Fail loudly where silence would be plausible

`setup()` refuses to start when `sidetap_tts_sink` is missing, rather than
falling back. `pw-cat` with no `--target` autoconnects to the default sink — so
a fallback would send the outbound translation to your own speakers while the
remote party heard silence, with nothing anywhere saying so.

That check runs *first*, before the router touches anything, because it is a
pure read and the failure it catches is a first-run failure. Checking it after
`engage()` would mean the one machine it fires on gets its call audio rewired
and then an exception.

## Two faults accepted rather than fixed

Both were found on live calls, and both are logged.

- **At `--speaking-rate-in 1.4` the continuation hold reaches its 2 s bound
  roughly once a minute**, and the original leaks through for a moment. The
  gap between clauses widens as the translated audio plays faster, until it
  sits just past the bound. The bound was not raised: it is the fail-open
  guard, and a hold long enough never to expire is a duck that can stay shut —
  the one outcome this page exists to prevent. A lower `--speaking-rate-in`
  narrows the gap instead.
- **A re-window reaching back over fewer than eight already-spoken words still
  repeats them.** Catching those would mean lowering `MIN_ANCHOR` until an
  ordinary recurring phrase anchors instead, which silently drops new speech.
  Repeating a few words is the lesser failure, and it is the one chosen.
