# Latency and cost

All figures measured on a real machine against the live APIs, not estimated.

## Where the time goes

A cascaded pipeline cannot begin translating until a sentence ends, so latency
is dominated by waiting for the speaker to stop.

Measured over 17 spoken utterances across two sessions, English into Russian:

| Stage | Median | Min | Max |
|---|---|---|---|
| Recognition (final, after speech ends) | 676 ms | 523 ms | 1179 ms |
| Translation | 350 ms | 197 ms | 620 ms |
| Synthesis | 872 ms | 368 ms | 3272 ms |
| **Total, end to end** | **1928 ms** | 1144 ms | 4837 ms |

Target is under 2.5 s per direction, so the median fits comfortably. The tail
does not: synthesis of a long sentence reached 3.3 s on its own, and the worst
utterance took 4.8 s end to end. Synthesis is both the largest term and by far
the most variable, which is what makes the unexploited streaming below the
obvious next win.

### Where the time was won

| Change | Saving |
|---|---|
| Shrinking the `pw-cat` stdin pipe to 16 KiB | **~960 ms per utterance** |
| Warming the TTS connection during setup | ~280 ms, first utterance only |

The pipe was the largest single win in the project. The default 64 KiB pipe
holds 1.3 s of audio, and since playout writes silence continuously between
utterances, that buffer sat *ahead of every real utterance*.

### Where the time is still lost

Chirp 3 HD streams: 6.2 s of Russian arrives as 27 chunks, the first within
186–267 ms warm. **The pipeline does not exploit that.** It joins the whole
stream before queueing, because the lag cap needs an utterance's duration up
front to measure backlog in seconds. That costs the difference between
time-to-first-chunk and full synthesis wall time — roughly 400–850 ms.

Fixing it means accepting an estimated backlog instead of a known one. That
trade has not been made yet.

## Where the money goes

Speech-to-Text is billed on audio **sent**, which the silence gate keeps well
below wall clock. Translation and synthesis are billed per character, so they
scale with words actually spoken rather than call length.

| Call | STT per hour, both directions |
|---|---|
| Idle — nobody speaking | **~$0.10** |
| Ordinary conversation | **~$1.10** |
| Both parties talking continuously | **~$1.92** |

The middle row is not half the bottom row, and the reason matters: the gate
passes a 500 ms tail after every utterance so the engine can finalise, so
billed audio always runs above raw speech time. Fed a pattern that is 40%
speech, the gate passes 58% of wall clock.

The idle figure is roughly **20× lower** than the talking figure purely because
of the gate. That is why `doctor` treats a missing `webrtcvad` as a failure
rather than degrading quietly.

Rates live in `sidetap/cost.py` and should be reconfirmed against Google's
current pricing — they render dynamically on Google's pages and third-party
trackers disagree. The running total in the UI is labelled `est.` because it is
there to catch a runaway session, not to reconcile a bill.

## The limit you will hit first

sidetap is built for **conversation**, where people pause and the backlog
drains in the gaps. Pointed at a continuous monologue — a lecture video, a
podcast — the backlog can only grow: speaking 4 s of translation takes 4 s,
during which another 4 s of source arrives, plus pipeline latency on top.

Observed pointing sidetap at a lecture playing in Firefox — the log is the
whole story:

```
WARNING sidetap.playout: in playout 26.2s behind; dropped an utterance (1 total)
WARNING sidetap.playout: in playout 16.0s behind; dropped an utterance (2 total)
WARNING sidetap.playout: in playout  4.0s behind; dropped an utterance (3 total)
```

Half the inbound utterances were dropped, and the cap was doing exactly its job:
without it the delay grows without bound. Simultaneous interpretation of unbroken
speech is not something a cascaded pipeline can do.

Against a conversation with natural pauses, the same build dropped **nothing**
across 17 utterances — the backlog drains in the gaps.
