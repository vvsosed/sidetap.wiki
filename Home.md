# sidetap

Real-time two-way voice interpretation for any Linux desktop call.

sidetap taps the audio of a messenger you are already using — Zoom, Viber,
a browser tab — translates what the other party says into your language and
speaks it into your headphones, and translates what *you* say into theirs and
feeds it back as a virtual microphone. Neither side installs anything. The
messenger never knows sidetap exists.

![signal flow](images/signal-flow.png)

## What makes this hard

Nothing here is a new algorithm. The difficulty is entirely in the plumbing
and the failure modes:

- **Taking audio from an app that is not trying to give it to you.** sidetap
  rewires the PipeWire graph underneath a running application, and has to put
  it back — including after a `kill -9`.
- **Half-duplex by nature.** A cascaded ASR → MT → TTS pipeline cannot start
  translating until a sentence ends. Every design choice trades against the
  ~2 s that costs.
- **Failing safe.** Every fail-safe answers one question: *if this breaks
  mid-call, does the user still hear the person they are talking to?*

## Pages

| Page | What it covers |
|---|---|
| [[Operating]] | Setup, the dashboard, the hotkeys, and what to do when it misbehaves |
| [[Architecture]] | Ports and adapters, the module map, why threads and not asyncio |
| [[Audio Graph|Audio-Graph]] | PipeWire routing, the duck, the virtual mic, the journal |
| [[Pipeline]] | ASR → MT → TTS, segmentation, stream rotation, playout |
| [[Failure Modes|Failure-Modes]] | Every fail-safe and the failure it exists for |
| [[Latency and Cost|Latency-and-Cost]] | Measured numbers, and where the time and money go |
| [[Testing]] | How a suite with no audio hardware tests an audio application |

## Status

Working end to end. 373 tests, ~3.8 s, no hardware or credentials required.

**Not yet run against a real call with a second human.** Everything below the
API boundary is verified; "does the remote party hear something intelligible"
is not. See `docs/manual-smoke.md` in the repository.

## Quick start

```bash
uv sync
uv run sidetap doctor --install
systemctl --user restart pipewire pipewire-pulse

export GOOGLE_CLOUD_PROJECT=your-project-id
uv run sidetap doctor --their-lang ru-RU --my-lang en-US

# start your call FIRST — an app has no PipeWire stream until it plays audio
uv run sidetap devices
uv run sidetap run --app zoom --their-lang ru-RU --my-lang en-US
```

Then select **"sidetap Virtual Mic"** as the microphone in your messenger.
