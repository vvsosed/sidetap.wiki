# sidetap

Real-time two-way voice interpretation for any Linux desktop call.

sidetap taps the audio of a messenger you are already using — Zoom, Viber,
a browser tab — translates what the other party says into your language and
speaks it into your headphones, and translates what *you* say into theirs and
feeds it back as a virtual microphone. Neither side installs anything. The
messenger never knows sidetap exists.

```mermaid
flowchart TD
  Them(["Remote party speaks ru-RU"])
  You(["You speak en-US"])
  Phones["Your headphones"]

  subgraph INDIR["IN, what they say"]
    App["Messenger stream"]
    Cap["capture node, pw-record"]
    Duck["duck node, sidetap_duck"]
    AsrIn["ASR ru-RU"]
    MtIn["translate ru to en"]
    TtsIn["TTS en voice"]
    App -->|"tap, additive"| Cap
    App -->|"route, replaces the link to your speakers"| Duck
    Cap --> AsrIn --> MtIn --> TtsIn
  end

  subgraph OUTDIR["OUT, what you say"]
    Mic["Your microphone"]
    AsrOut["ASR en-US"]
    MtOut["translate en to ru"]
    TtsOut["TTS ru voice"]
    VirtMic["sidetap_tts_sink, then sidetap_virtmic"]
    Mic --> AsrOut --> MtOut --> TtsOut --> VirtMic
  end

  Them --> App
  TtsIn --> Phones
  Duck -->|"silenced while the translation speaks"| Phones
  You --> Mic
  VirtMic -->|"selected as your microphone"| App
  App --> Them
```

**The tap and the duck are two separate links off the same app ports, not a
chain.** Recognition must not listen through the duck: closing it would make
sidetap deaf to the sentence it is in the middle of hearing, and it would go
deaf precisely while someone is speaking. See [Audio Graph](Audio-Graph).

## What makes this hard

Nothing here is a new algorithm. The difficulty is entirely in the plumbing
and the failure modes:

- **Taking audio from an app that is not trying to give it to you.** sidetap
  rewires the PipeWire graph underneath a running application, and has to put
  it back — including after a `kill -9`.
- **Half-duplex by nature, and only partly escapable.** A cascaded
  ASR → MT → TTS pipeline cannot translate a sentence before it has one. For
  ordinary turn-taking that is simply the cost — about 2 s — because Chirp
  emits no interim results at all for short utterances, so there is nothing to
  commit early from. For a monologue it was far worse: 34.8 s of continuous
  speech produced one final after a **29.3 s** silence. sidetap now commits a
  stable prefix part-way through, which fixes the second case and leaves the
  first untouched.
- **Failing safe.** Every fail-safe answers one question: *if this breaks
  mid-call, does the user still hear the person they are talking to?*

## Pages

| Page | What it covers |
|---|---|
| [[Operating]] | Setup, the dashboard, the hotkeys, and what to do when it misbehaves |
| [[Architecture]] | Ports and adapters, the module map, why threads and not asyncio |
| [Audio Graph](Audio-Graph) | PipeWire routing, the duck, the virtual mic, the journal |
| [[Pipeline]] | ASR → MT → TTS, segmentation, stream rotation, playout |
| [Failure Modes](Failure-Modes) | Every fail-safe and the failure it exists for |
| [Latency and Cost](Latency-and-Cost) | Measured numbers, and where the time and money go |
| [[Testing]] | How a suite with no audio hardware tests an audio application |

## Status

Working end to end. 555 tests, ~5 s, no hardware or credentials required.

**Run against three live calls**, against lecture audio played through a
browser. Duplicated speech went **15% to 5% to 0%** as two defects were found
and fixed; against a `--no-early-commit` control on the same material, the
median silence between hearing translated speech fell from **7.0 s to 5.5 s**,
p90 from **32.5 s to 10.2 s**, and gaps over 20 s from **seven to one**.

**The outbound direction is still essentially untested** — one transcript row
in each of those sessions, because the calls were listening rather than
speaking. "Does the remote party hear something intelligible" remains
unverified. Two further faults are known and accepted rather than fixed; see
[Failure Modes](Failure-Modes). The rest of what a real call can show and a
fake cannot is in `docs/manual-smoke.md` in the repository.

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
