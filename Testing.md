# Testing

**555 tests, about 5 seconds, no audio hardware, no network, no credentials.**

That combination is the point. An audio application whose tests need a sound
card and a cloud account gets tested rarely, and the bugs that matter here are
not in the arithmetic — they are in orderings, failure paths and teardown.

## How

Every external dependency sits behind a `typing.Protocol` with a fake:

| Real | Fake | What the fake makes possible |
|---|---|---|
| `PwDumpGraphSource` | `FakeGraphSource` | Real `pw-dump` JSON fixtures, no PipeWire |
| `SubprocessLauncher` | `FakeLauncher` | Processes that can be made to die on cue |
| `PwLinkLinker` | `FakeLinker` | Assert exact links, or force `FAILED` |
| `WpctlVolumeControl` | `FakeVolumeControl` | Assert the duck actually engaged |
| `SystemClock` | `FakeClock` | Advance 15 minutes instantly |

`FakeClock` is why a test for a 240-second stream rotation, or a 15-second
no-audio alarm, runs in microseconds.

## What fakes cannot catch

This is the important half. A fake records whatever it is handed and never
blocks, so an entire class of bug ships green:

- **`object.serial` vs `object.id`.** A fake volume control records either
  happily. Only `wpctl` cares, and it fails silently.
- **A sink that has died.** A fake accepts writes forever; a real `pw-cat` that
  has exited turns a write loop into a spin.
- **The virtual mic falling back to speakers.** A fake target is just a number.

Everything in that class is covered by `docs/manual-smoke.md` instead, and the
checklist exists because the suite structurally cannot reach it.

## Tests must bite

A test that passes alongside a bug is worse than no test, because it advertises
coverage that is not there. Every regression test added for a real defect in
this project was verified by **reverting the fix and confirming the test goes
red** — several did not, first time, and had to be rewritten.

Two real examples:

- A test for the TUI's teardown race passed with the guard removed, because the
  "revert" put a `return` inside a `try` whose `finally` still ran.
- A test for a leaked temp file passed with the cleanup removed, because the
  string replacement that was supposed to remove it silently matched nothing.

Both were caught by checking rather than assuming.

## Tests must be hermetic

Two leaks of the developer's own machine into the suite were found during
development, both by a test failing on a machine where the application happened
to be installed:

- `Router`'s journal defaulted to a real path under `$HOME`, and the routing
  fixture produces a live link — so the suite wrote to the developer's machine
  on every run.
- `check_virtmic` read the real `~/.config`, so it passed or failed depending on
  whether sidetap was installed rather than on the code.

Both now take the path as a parameter. A test that reads anything under `$HOME`
is a test whose result depends on who ran it.

## Two fixtures that can catch a wrong assumption

Every other fixture in the suite was hand-written from the same assumptions the
code was written from, so it shares them and cannot catch one being wrong. Two
are real captures instead:

- `tests/fixtures/pw_dump_real.json` — a real `pw-dump`, scrubbed.
- `tests/fixtures/chirp_interims.json` — every result of three real streaming
  recognitions, committed because it costs a live API call to reproduce and it
  is the only evidence for whether a prefix is safe to commit. Replaying it
  pins a capitalisation change, a punctuation revision, and that a word the
  final inserted was never committed early.

Even that was not enough. The capture is **synthetic speech**, and real calls
later exposed two behaviours it never showed: a hypothesis revised wholesale
mid-utterance, and a final re-windowed to reach back past what had already been
spoken. Both duplicated speech a listener heard. Nothing offline found them —
`docs/manual-smoke.md` and a real call did.