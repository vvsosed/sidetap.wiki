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

Note the two clocks diverging: 240 s of wall clock is only ~72 s of audio
actually sent, because the gate dropped the rest. Rotation is driven by wall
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

## Playout and the lag cap

Playout writes 20 ms chunks to one long-lived `pw-cat --playback`. There is no
`sleep` anywhere in the loop: `pw-cat` blocking when its buffer is full *is* the
clock. A sleep-paced loop was measured drifting −0.69%, which starves the sink.

The stdin pipe is shrunk to **16 KiB** with `F_SETPIPE_SZ`, which took about
960 ms off every translation — see [[Latency and Cost|Latency-and-Cost]].

The **lag cap** drops queued utterances once the backlog exceeds 12 s, which
bounds how far behind the conversation you can drift. Every dropped utterance is
written to the transcript marked `dropped`, because audio lost without a marker
reads back as silence. What provokes it, and why it is a property of the design
rather than a bug, is in [[Latency and Cost|Latency-and-Cost]].
