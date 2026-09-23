# Latency and cost

All figures measured on a real machine against the live APIs, not estimated.

## Where the time goes

A cascaded pipeline cannot translate a sentence before it has one, so latency
is dominated by waiting for the speaker to stop. For short turn-taking that is
irreducible here — Chirp emits no interim results to commit early from. For a
monologue it is not; see below.

Measured over 17 spoken utterances across two sessions, English into Russian:

| Stage | Median | Min | Max |
|---|---|---|---|
| Recognition (final, after speech ends) | 676 ms | 523 ms | 1179 ms |
| Translation | 350 ms | 197 ms | 620 ms |
| Synthesis | 872 ms | 368 ms | 3272 ms |
| **Total, end to end** | **1928 ms** | 1144 ms | 4837 ms |

Those synthesis figures are what a **whole** utterance cost to synthesise.
Playout no longer waits for that — see below — so the synthesis term the
listener actually experiences is now about 200 ms, and the end-to-end median
is closer to 1.2 s. The table is kept as measured because it is what the
per-stage work costs; what changed is how much of it happens before you hear
anything.

### Where the time was won

| Change | Saving |
|---|---|
| Streaming synthesis into playout | **270 ms short, 840 ms medium, 2070 ms long** |
| Shrinking the `pw-cat` stdin pipe to 16 KiB | **~960 ms per utterance** |
| Warming the TTS connection during setup | ~280 ms, first utterance only |

The pipe was the largest single win in the project. The default 64 KiB pipe
holds 1.3 s of audio, and since playout writes silence continuously between
utterances, that buffer sat *ahead of every real utterance*.

### Streaming synthesis, the largest win

Chirp 3 HD streams: the first chunk is always 200 ms of audio and arrives in
182–337 ms warm, every later chunk is 240 ms arriving about 30 ms apart, and
production runs 4.7–7.1× faster than playback. The pipeline exploits that —
`_speak` appends each chunk to a playout utterance as it arrives rather than
joining the generator first.

Measured through the real pipeline:

| Utterance | Heard at | Previously | Saved |
|---|---|---|---|
| short, 2.2 s | 200 ms | 470 ms | **270 ms** |
| medium, 6.9 s | 200 ms | 1040 ms | **840 ms** |
| long, 16.6 s | 200 ms | 2270 ms | **2070 ms** |

The shape of that result matters more than its size: **every sentence now
starts at about 200 ms regardless of length.** Before, the wait grew with the
sentence, so the longest ones — carrying the most — arrived latest.

An earlier version of this page said fixing this meant accepting an estimated
backlog instead of a known one. It did not. Chunks arrive several times faster
than they play, so counting only bytes that have actually arrived understates
the backlog by a fraction of one utterance and self-corrects within about a
second. The lag cap stayed measured.

### Where the time is still lost

Recognition finality, for anything short. Chirp declares a result final about
a second after the speaker stops, and below roughly 11 s of continuous speech
it emits no interims at all, so there is nothing to commit early from and the
floor stays ASR plus MT.

For continuous speech that floor was far worse than a second, and is now gone.
A 34.8 s monologue produced one final at 7.4 s and then **nothing for 29.3 s**.
`LocalAgreementSegmenter` turns that into a commit roughly every 5 s — see
[[Pipeline]]. Measured across three live calls against a `--no-early-commit`
control on the same material:

| Silence between hearing translated speech | control | early commit |
|---|---|---|
| median | 7.0 s | **5.5 s** |
| p90 | 32.5 s | **10.2 s** |
| gaps over 20 s | 7 | **1** |

Committing early is **not** a backlog fix. It moves when a translation starts,
not how fast it plays; backlog grows at `(output duration / input duration) - 1`
per second and `--speaking-rate-in` is still the only lever that makes it
drain.

`--mt-model general/nmt` is also worth about **195 ms** against the default
translation LLM (Experiment 3), at some cost to idiom — the gain shows up on
idiom rather than plain sentences.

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

(Those figures are from before a fix to the warning itself, which measured the
backlog *after* removing the utterance it was reporting on and so understated
it. The drops were real; the numbers were low.)

Half the inbound utterances were dropped, and the cap was doing exactly its job:
without it the delay grows without bound. Simultaneous interpretation of unbroken
speech is not something a cascaded pipeline can do.

Against a conversation with natural pauses, the same build dropped **nothing**
across 17 utterances — the backlog drains in the gaps.
