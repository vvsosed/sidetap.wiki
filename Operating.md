# Operating sidetap during a call

## Setup, once

```bash
uv run sidetap doctor --install
systemctl --user restart pipewire pipewire-pulse
```

The first command writes `~/.config/pipewire/pipewire.conf.d/90-sidetap-mic.conf`.
It never overwrites an existing file. The second is what actually loads it —
`--install` deliberately does not restart your audio stack for you, because
doing that as a side effect of writing a config file would kill a live call.

Then select **"sidetap Virtual Mic"** as the microphone in your messenger, and
restart the messenger once to confirm the selection sticks. If it does not, the
permanent config did not load, and the failure is silent: the remote party
simply hears your untranslated voice.

## Checking before you dial

```bash
uv run sidetap doctor --their-lang ru-RU --my-lang en-US
```

| Check | What it actually proves |
|---|---|
| `pipewire` | Version is at least 0.3.60 |
| the seven CLI tools | `pw-dump`, `pw-record`, `pw-link`, `pw-cat`, `pw-loopback`, `pw-cli`, `wpctl` are on PATH |
| `virtual mic` | Both virtual-mic nodes exist **in the live graph**, not merely that the config file is written |
| `linking` | `pw-link` can reach a running session — not just that the binary exists |
| `silence gate` | `webrtcvad` imports. Failing this roughly 20×'s your bill |
| `credentials` | Application Default Credentials resolve, and a project is named |
| `asr <model>/<lang>` | One real streaming call per language |

That last row is the reason to pass the language flags. Reaching the API proves
nothing about whether the model serves your language: a withdrawn model, or a
model that accepts `en-US` and rejects `ru-RU` in the same region, both fail
only once audio is already flowing.

## Starting

**Start your call first.** An application has no PipeWire stream until it is
actually playing audio, so it cannot be found before then.

```bash
uv run sidetap devices     # find the app name while the call is live
uv run sidetap run --app zoom --their-lang ru-RU --my-lang en-US
```

Each run's log lands beside its own transcript — `<--out>/<session>.log`,
sharing a stem with the `.jsonl` and `.md`, falling back to
`~/.local/state/sidetap/sidetap.log` only if `--out` cannot be written to. The
path is printed before the TUI starts. `--no-tui` adds stderr on top of that
file rather than replacing it, because under the TUI Textual owns the terminal
and anything written to stderr is painted over as it is written.

### Committing early, and when to turn it off

By default sidetap does not wait for a sentence to end before translating it:
it commits a stable prefix once two consecutive interim hypotheses agree. That
only engages after roughly **11 s of continuous speech**, because Chirp emits
no interims below that, so ordinary turn-taking is unaffected either way. What
it fixes is the monologue, where a final can be half a minute away.

`--no-early-commit` waits for the final instead. Worth passing if you want to
hear the difference on your own material, or if a repeated clause is bothering
you more than a long silence would.

### Choosing the voices

`--voice-in-gender` and `--voice-out-gender` take `male` or `female` and pick
from the built-in table, which is the easy way in. `--voice-in`/`--voice-out`
still take a full Chirp 3 HD name for anything else. Naming a voice *and*
asking for a gender in the same direction is rejected at parse time rather than
one quietly winning — an ignored flag is the failure the table exists to
prevent, and with the TUI up a warning would be painted over.

The defaults are deliberately not uniform: English defaults male and every
other language defaults female, so an `en-US ↔ ru-RU` call has two
distinguishable voices without either flag.

A language outside the table fails fast rather than guessing, because an
invalid voice name is a fatal `InvalidArgument` at the first utterance — the
worst moment to discover it. If you are adding one, note that **`ru-RU` is the
only locale of 53 with fewer than 30 Chirp 3 HD voices**; it has eight, so the
published catalogue overstates what is available for the language most of these
examples use.

## The dashboard

Two panes, one per direction. Each shows the interim transcript as it forms,
the committed source text, the translation, and a status line:

```
asr ●  mt ●  tts ●   lag 0.4s   dropped 0/0   1230ms (asr 676 / mt 350 / tts 204)
```

The interim line is emptier than it looks. Chirp emits no interim results for
short utterances, so through ordinary turn-taking that line stays blank and the
pane only fills once the sentence is final. It is during a long stretch of
speech that it earns its place.

The `tts` figure is the wait until playout **accepted** the first chunk, not
how long the whole sentence took to synthesise — playout starts speaking before
synthesis finishes, so it reads around 200 ms whatever the sentence's length.
Full synthesis time goes to the `.jsonl` transcript as `tts_total_ms` and is
not shown here. A transcript recorded before that change is not comparable on
this field. See [[Latency and Cost|Latency-and-Cost]].

Health markers are three distinct glyphs — `●` OK, `◐` retrying, `○` failed —
so they are readable without colour. `dropped` is `playout/capture`: utterances
the lag cap discarded, and audio blocks lost before recognition. The footer
carries the active translation model and the running cost estimate.

Two alarms can appear, and they mean opposite things:

| Alarm | Meaning |
|---|---|
| `NO AUDIO ARRIVING` | Nothing is reaching the capture queue — the tap is broken or the app is gone |
| `DEAD AIR` | You spoke and nothing came out the other end — translation, synthesis or the sink failed |

## Hotkeys

| Key | Action |
|---|---|
| `b` | **Bypass** — step out of interpretation entirely, both directions |
| `m` | **Mute out** — stop sending your translated voice; you still hear theirs |
| `f` | **Drop backlog** — discard queued translations when you have fallen behind |
| `q` | Quit, restoring the audio graph |

Every key is clickable as well as typeable. The two that hold a state —
`Bypass` and `Mute out` — **fill with a highlight colour while engaged**
(amber under the default theme), so "am I still muted?" is answered by looking
rather than by remembering.

The lit key reflects the *session's* state, read back through `Metrics`, not a
copy the dashboard keeps for itself — so it cannot drift from what the rest of
the program believes. It is **not** proof the change reached PipeWire: bypass
records its state before linking your microphone, deliberately, so that a
half-completed bypass still gets cleaned up. A bypass whose mic link failed
lights the key and says so in the log.

**Bypass** does three things at once: opens the duck so you hear their own
voice, links your real microphone straight into the virtual mic so they hear
yours untranslated, and suppresses both playouts so no translation talks over
the conversation you just stepped out of. Recognition keeps running, so the
transcript stays continuous and toggling back restarts nothing.

**Mute out** is one-directional and is not bypass: your real microphone is *not*
linked through, so the other party hears nothing from you at all.

**The two compose rather than overwrite each other.** Bypass already suppresses
your outbound playout as its third effect, so pressing `m` while bypassed
changes what you come back *to*, not what bypass is doing now — and leaving
bypass restores your mute instead of silently clearing it. `Mute out` stays lit
throughout, which is the point: a mute that survives a bypass is the state you
are most likely to forget you set.

Whenever a playout's suppression actually changes, in either direction, its
queue is thrown away. Nothing upstream knows a playout is suppressed, so
synthesis keeps filling the queue the whole time; the lag cap bounds that pile
at 20 s rather than preventing it. Without the flush on the way *out*, coming
back replays 20 s of a conversation that has already moved on — a voice
recapping the last minute.

"Actually changes" is load-bearing: pressing `m` while bypassed, or bypassing
while already muted, leaves the outbound playout suppressed either way and
flushes nothing. Re-asserting a state that already holds would chop whichever
sentence is playing for no reason.

**Drop backlog** clears everything queued and cuts the sentence in progress
short too. What you still hear afterwards is the audio already handed to
`pw-cat`, which is past this process's control and plays out regardless —
experiment 2 measured **+299 ms** of steady-state buffering at the 16 KiB pipe
the code actually uses. Expect a short tail; `f` prevents the *next* sentence,
not that tail.

(An earlier 441 ms figure, quoted here and in the README until it was
corrected, came from the same experiment but was timed from stop-writing to
`pw-cat` **exiting**, on the 64 KiB default pipe that experiment then
recommended replacing — and `f` never closes `pw-cat`. See the addendum to
experiment 2.)

## When it goes wrong

| Symptom | Likely cause |
|---|---|
| You hear the original *and* the translation together | The duck is not engaging — check for `wpctl` warnings in the log |
| The other party hears nothing | The virtual mic is not selected, or was reset by a messenger restart |
| Translation arrives, then stops | Check the log for a fatal recognition error; one direction can die while the other lives |
| Everything green, nothing happening | `NO AUDIO ARRIVING` on a pane; the app's stream restarted and was not re-tapped |
| A burst of the original inside one long sentence | The duck's hold hit its 2 s bound; expected roughly once a minute at `--speaking-rate-in 1.4`, and the bound is what stops a stall silencing the call |
| The same clause spoken twice during a monologue | A re-windowed hypothesis too short to anchor; grep the log for `already spoken` |
| Call audio gone after a crash | `uv run sidetap doctor --repair` |

## Transcripts

A session writes three files into `--out` (default `transcripts/`) under one
stem: the `.jsonl`, the `.md`, and its own `.log`. All three are printed at
exit.

JSONL is written and flushed per finalised utterance — an unclean exit keeps
everything — and the Markdown is rendered at close. Every row carries the
per-stage latency breakdown, and anything not spoken is marked rather than
silently missing.
