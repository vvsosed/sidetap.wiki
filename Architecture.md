# Architecture

## Ports and adapters

Every piece of the outside world — PipeWire, subprocesses, three Google APIs,
the clock — sits behind a `typing.Protocol`. There are 14 of them, each with
one real implementation and one fake.

![ports and adapters](images/ports-adapters.png)

This is not architecture for its own sake. It is what makes the test suite run
in **3.8 seconds with no audio hardware, no network and no credentials**, which
in turn is what makes it runnable on every change. An audio application whose
tests need a sound card gets tested rarely.

`adapters.py` is the only module in the package that starts a subprocess.
Keeping that in one place is the whole reason everything else is testable.

## Module map

| Module | Responsibility |
|---|---|
| `graph.py` | Parse `pw-dump` into an immutable `PwGraph`. No I/O. |
| `adapters.py` | The only module that spawns processes. All real ports. |
| `capture.py` | Recorders, the dropping queues, the two tracks. |
| `tap.py` | Additive tap: a copy of an app's audio, app keeps its own output. |
| `routing.py` | Full-replacement routing, the duck, the journal, repair. |
| `vad.py` | `SilenceGate` over webrtcvad. |
| `asr.py` | Streaming recognition, keepalive, rotation, error classification. |
| `rotation.py` | `AudioTimeline` and `StreamClock` — two different clocks. |
| `segment.py` | The `Segmenter` seam. `FinalsOnlySegmenter` today. |
| `translate.py` | Cloud Translation with a sticky fallback to NMT. |
| `tts.py` | Chirp 3 HD synthesis. |
| `pipeline.py` | One direction wired end to end. Instantiated twice. |
| `playout.py` | The duck, the lag cap, writing to `pw-cat`. |
| `metrics.py` | One lock-guarded snapshot for the UI. |
| `transcript.py` | Append-only JSONL, Markdown at close. |
| `run.py` | The composition root: builds everything, owns shutdown. |
| `cli.py` | Argument parsing and error presentation. |
| `tui.py` | Textual dashboard. Polls; is never called into. |

## Threads, not asyncio

![threads and queues](images/threads.png)

The Google SDKs hand back **synchronous generators**, and `StreamingRecognize`
blocks. Wrapping that in an event loop would add a layer and buy nothing.
Eight threads, bounded queues, and one lock around `Metrics` is the whole
concurrency model.

Two rules hold it together:

1. **The TUI polls; nothing calls into the TUI.** A pipeline thread touching a
   Textual widget would corrupt the display or deadlock it.
2. **Queues drop rather than block.** Blocking a capture queue would stall
   `pw-record` itself. Every drop is counted and surfaced — audio lost silently
   reads back as nobody having spoken.

## Two clocks, deliberately

`StreamClock` measures wall-clock time, and decides when to rotate a
recognition stream. `AudioTimeline` measures **audio actually sent**, which is
not the same thing, because the silence gate drops most of it.

Google numbers its results from the start of the audio it received. Timestamping
a transcript with wall-clock time would drift by exactly the amount of silence
the gate removed — minutes, over a long call. The two types are distinct so that
substituting one for the other is a type error rather than a subtly wrong
transcript.
