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

Add `--no-tui` for plain logging. In TUI mode logs go to
`~/.local/state/sidetap/sidetap.log`, because Textual owns the terminal and
anything written to stderr is painted over as it is written.

## The dashboard

Two panes, one per direction. Each shows the interim transcript as it forms,
the committed source text, the translation, and a status line:

```
asr ●  mt ●  tts ●   lag 0.4s   dropped 0/0   asr 676 mt 350 tts 204
```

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

**Bypass** does three things at once: opens the duck so you hear their own
voice, links your real microphone straight into the virtual mic so they hear
yours untranslated, and suppresses both playouts so no translation talks over
the conversation you just stepped out of. Recognition keeps running, so the
transcript stays continuous and toggling back restarts nothing.

**Mute out** is one-directional and is not bypass: your real microphone is *not*
linked through, so the other party hears nothing from you at all.

Both discard their queued audio on entry. A backlog built while muted describes
a conversation that has already moved on; played later it arrives as a voice
recapping the last minute.

**Drop backlog** cannot cut the current sentence short. About 441 ms of audio is
already inside `pw-cat` and will finish playing — measured. It prevents the next
sentence, not this one.

## When it goes wrong

| Symptom | Likely cause |
|---|---|
| You hear the original *and* the translation together | The duck is not engaging — check for `wpctl` warnings in the log |
| The other party hears nothing | The virtual mic is not selected, or was reset by a messenger restart |
| Translation arrives, then stops | Check the log for a fatal recognition error; one direction can die while the other lives |
| Everything green, nothing happening | `NO AUDIO ARRIVING` on a pane; the app's stream restarted and was not re-tapped |
| Call audio gone after a crash | `uv run sidetap doctor --repair` |

## Transcripts

JSONL written and flushed per finalised utterance — an unclean exit keeps
everything — and Markdown rendered at close. Both land in `--out`, default
`transcripts/`. Every row carries the per-stage latency breakdown, and anything
the lag cap discarded is marked `dropped` rather than silently missing.
