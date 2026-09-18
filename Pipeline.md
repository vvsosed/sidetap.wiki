# The pipeline

One `DirectionPipeline`, instantiated twice. Nothing in the class knows which
direction it is beyond its config: `IN` reads the remote track and speaks into
your headphones, `OUT` reads your microphone and speaks into the virtual mic.

![one utterance end to end](images/utterance-sequence.png)

Measured medians over 17 utterances: recognition 676 ms, translation 350 ms,
synthesis 872 ms, **1928 ms end to end**.

## The silence gate

`webrtcvad` at aggressiveness 2, with a **500 ms tail** after every utterance so
the engine has enough trailing audio to finalise.

This is the single biggest cost lever in the project. Measured against the real
detector: 30 blocks of pure silence pass only the tail and then nothing, while a
pattern that is 40% speech passes 58% of wall clock. That is the difference
between **~$0.10 and ~$1.92 per hour**.

It is also why `sidetap doctor` fails loudly when `webrtcvad` is missing rather
than degrading quietly — without it every direction streams its silence too, and
the cheap case becomes the expensive one with nothing to indicate it.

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

Note the two clocks diverging: 240 s of wall clock is only ~72 s of audio
actually sent, because the gate dropped the rest. Rotation is driven by wall
clock (the API limit is wall clock), while transcript timestamps come from the
audio timeline. Confusing them drifts the transcript by the amount of silence
removed.

## The segmenter seam

`FinalsOnlySegmenter` today: one `Unit` per final result. Simple and correct.

The seam exists for **LocalAgreement-2**, which commits a clause as soon as two
consecutive interim hypotheses agree on it, rather than waiting for the engine
to declare a sentence final. That is worth roughly a second per utterance.

Which is why `DirectionPipeline.handle()` passes **every** result to the
segmenter, interims included, even though today's implementation discards them.
Filtering interims out before the seam would leave no future segmenter able to
see the input its algorithm needs — the seam would be decorative.

## Playout and the lag cap

Playout writes 20 ms chunks to one long-lived `pw-cat --playback`. There is no
`sleep` anywhere in the loop: `pw-cat` blocking when its buffer is full *is* the
clock. A sleep-paced loop was measured drifting −0.69%, which starves the sink.

The stdin pipe is shrunk to **16 KiB** with `F_SETPIPE_SZ`. The default 64 KiB
holds 1.3 s of audio, and because playout writes silence continuously between
utterances, that buffer sits *ahead of every real utterance*. Shrinking it took
about **960 ms off every translation** — the largest single latency win in the
project.

The **lag cap** drops queued utterances once the backlog exceeds 12 s. This is
what you hit pointing sidetap at a continuous monologue: speaking 4 s of
translation takes 4 s, during which another 4 s of source arrives, so the
backlog only grows. Dropping bounds the delay; the alternative is drifting
minutes behind. Every dropped utterance is written to the transcript marked
`dropped`, because audio lost without a marker reads back as silence.
