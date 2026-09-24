# Architecture

## Ports and adapters

Every piece of the outside world — PipeWire, subprocesses, three Google APIs,
the clock — sits behind a `typing.Protocol`. There are **14**, each with a real
implementation and, where a test needs one, a fake.

| Protocol | Real | Fake |
|---|---|---|
| `GraphSource` | `PwDumpGraphSource` | `FakeGraphSource` |
| `ProcessLauncher` | `SubprocessLauncher` | `FakeLauncher` |
| `ManagedProcess` | `PopenProcess` | `FakeProcess` |
| `WritableProcess` | `PopenWriter` | `FakeWritableProcess` |
| `Linker` | `PwLinkLinker` | `FakeLinker` |
| `Unlinker` | `PwLinkLinker` | `FakeLinker` |
| `VolumeControl` | `WpctlVolumeControl` | `FakeVolumeControl` |
| `LoopbackFactory` | `PwLoopbackFactory` | `FakeLoopbackFactory` |
| `AudioSink` | `PwCatSink` | `FakeAudioSink` |
| `Clock` | `SystemClock` | `FakeClock` |
| `Recognizer` | `GoogleRecognizer` (Chirp 2) | `FakeRecognizer` |
| `Translator` | `GoogleTranslator` | `FakeTranslator` |
| `Synthesizer` | `ChirpSynthesizer` (Chirp 3 HD) | `FakeSynthesizer` |
| `Segmenter` | `LocalAgreementSegmenter`, or `FinalsOnlySegmenter` | — (both are already pure) |

`Linker` and `Unlinker` are separate protocols served by one class, so a caller
can declare that it only ever links, or only ever unlinks.

This is not architecture for its own sake. It is what makes the test suite run
in **about 5 seconds with no audio hardware, no network and no credentials**, which
in turn is what makes it runnable on every change. An audio application whose
tests need a sound card gets tested rarely.

Every subprocess on the audio path starts in `adapters.py`, behind a port.
`recorder.py` and `doctor.py` are the two deliberate exceptions — neither is on
the audio path, and both are reached only from a command the user ran.

## Module map

| Module | Responsibility |
|---|---|
| `graph.py` | Parse `pw-dump` into an immutable `PwGraph`. No I/O. |
| `adapters.py` | All real ports. Every subprocess on the audio path starts here. |
| `capture.py` | Recorders, the dropping queues, the two tracks. |
| `tap.py` | Additive tap: a copy of an app's audio, app keeps its own output. |
| `routing.py` | Full-replacement routing, the duck, the journal, repair. |
| `vad.py` | `SilenceGate` over webrtcvad. |
| `asr.py` | Streaming recognition, keepalive, rotation, error classification. |
| `rotation.py` | `AudioTimeline` and `StreamClock` — two different clocks. |
| `segment.py` | The `Segmenter` seam. Commits early by default; `--no-early-commit` waits for a final. |
| `translate.py` | Cloud Translation with a sticky fallback to NMT. |
| `tts.py` | Chirp 3 HD synthesis. |
| `pipeline.py` | One direction wired end to end. Instantiated twice. |
| `playout.py` | The duck, the lag cap, growable utterances, writing to `pw-cat`. |
| `metrics.py` | One lock-guarded snapshot for the UI. |
| `transcript.py` | Append-only JSONL, Markdown at close. |
| `run.py` | The composition root: builds everything, owns shutdown. |
| `cli.py` | Argument parsing and error presentation. |
| `tui.py` | Textual dashboard. Polls; is never called into. |
| `ports.py` | The 14 Protocols. Imports only `graph` and `types`. |
| `types.py` | Shared dataclasses and the audio constants. |
| `recorder.py` | The `pw-record` process lifecycle. |
| `doctor.py` | Environment and API checks; installs the virtual-mic config. |
| `cost.py` | Rates and the running spend estimate. |

## Threads, not asyncio

```mermaid
flowchart LR
  subgraph CAP["PipeWireCapture.start &mdash; 3 threads"]
    direction LR
    PUMP["pump-mic<br/>pump-remote"]
    TAP["app-tap<br/>re-links a restarted stream, every 2 s"]
  end

  Q1[["DroppingQueue &times;2<br/>400 blocks, about 40 s"]]

  subgraph SESS["Session.start &mdash; 8 threads"]
    direction LR
    ASR["asr-in / asr-out"]
    Q2[["results Queue &times;2"]]
    MT["mt-in / mt-out"]
    Q3[["playout deque &times;2<br/>lag cap 20 s"]]
    PLAY["playout-in / playout-out"]
    WATCH["routing-watch, 2 s<br/>capture-health, 1 s"]
    ASR --> Q2 --> MT --> Q3 --> PLAY
  end

  MET(["Metrics<br/>one lock"])
  MAIN["Main thread<br/>Textual TUI, 10 Hz"]

  PUMP --> Q1 --> ASR
  ASR -.-> MET
  MT -.-> MET
  PLAY -.-> MET
  WATCH -.-> MET
  MET -.->|"polled, never pushed"| MAIN
```

The Google SDKs hand back **synchronous generators**, and `StreamingRecognize`
blocks. Wrapping that in an event loop would add a layer and buy nothing.
**Eleven background threads** in a real run — eight from `Session.start()`
plus three from `PipeWireCapture.start()` (two pumps and the app-tap watcher) —
with bounded queues and one lock around `Metrics`. That is the whole
concurrency model.

Two rules hold it together:

1. **The TUI polls; nothing calls into the TUI.** A pipeline thread touching a
   Textual widget would corrupt the display or deadlock it.
2. **Queues drop rather than block.** Blocking a capture queue would stall
   `pw-record` itself. Every drop is counted and surfaced — audio lost silently
   reads back as nobody having spoken.

Shutdown joins the two groups separately, on **one shared deadline each** —
3 s for `Session`'s eight (`run.py`), 2 s for capture's three (`capture.py`).
Restoring the audio graph matters more than a tidy exit, so the deadline is on
the group rather than per thread.

## Two clocks, deliberately

`StreamClock` measures wall-clock time, and decides when to rotate a
recognition stream. `AudioTimeline` measures **audio actually sent**, which is
not the same thing, because the silence gate drops most of it.

Google numbers its results from the start of the audio it received. Timestamping
a transcript with wall-clock time would drift by exactly the amount of silence
the gate removed — minutes, over a long call. The two types are distinct so that
substituting one for the other is a type error rather than a subtly wrong
transcript.
