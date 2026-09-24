# The audio graph

This is where most of sidetap's difficulty lives. Everything else is a
pipeline; this part rewires a running system underneath applications that have
no idea it is happening, and has to put it back.

```mermaid
flowchart LR
  subgraph BEFORE["Before &mdash; WirePlumber's default"]
    direction TB
    A1["Zoom stream"] --> S1["alsa_output<br/>your speakers"]
  end

  subgraph AFTER["After &mdash; additive tap, plus replacement routing"]
    direction TB
    A2["Zoom stream"]
    R2["pw-record<br/>capture node"]
    D2["sidetap_duck<br/>pw-loopback"]
    P2["pw-cat playback<br/>the translation"]
    S2["alsa_output<br/>your speakers"]
    A2 -.->|"unlinked by routing"| S2
    A2 -->|"tap.py, additive"| R2
    A2 -->|"routing.py, replacement"| D2
    D2 --> S2
    P2 --> S2
  end

  S1 ~~~ A2
```

The dashed edge is the link routing **removes**: WirePlumber autoconnected the
app to your speakers, and sidetap takes that away so everything the app plays
arrives at a node it controls the volume of.

## Full-replacement routing

sidetap assumes **WirePlumber** is the session manager — it is the default on
current PipeWire systems, and the autoconnect behaviour described here is
WirePlumber's.

When Zoom starts playing audio, WirePlumber autoconnects its stream to your
speakers. sidetap **removes that link** and connects the stream to a loopback
node called `sidetap_duck` instead, whose playback side goes to the speakers.

Everything the app plays now arrives at a node sidetap controls the volume of.
That is what makes it possible to silence the original while the translation
speaks — you hear the translation *instead of* the original, not on top of it.

## Two links off the same ports, not a chain

Routing is only half of it. `tap.py` separately makes an **additive** link from
the same app output ports into a `pw-record` capture node — the audio that
recognition actually listens to.

So the app's output ports fan out to two places at once: the duck, which you
hear, and the capture node, which sidetap hears. It is easy to draw this as a
chain (app → duck → recognition) and that would be a broken design: ducking sets
the duck node's volume to zero, so if recognition listened through it, **closing
the duck would make sidetap deaf to the sentence it is in the middle of
hearing** — and it would go deaf precisely when someone is speaking.

The two mechanisms also differ in how they treat failure. A failed link in
`tap.py` is deliberately not recorded, so the next poll retries it. `routing.py`
does the same, and for the same reason: a stream marked as routed after a failed
link is connected to nothing, permanently, with the watcher believing it is
done.

## The duck

`wpctl set-volume <id> 0.0` while a translation plays, `1.0` once there is
nothing left to speak — with two bounded exceptions where it stays at `0.0`
although nothing is playing, covered in [Failure Modes](Failure-Modes).

> **`object.id`, not `object.serial`.** sidetap identifies nodes by
> `object.serial` everywhere else, because PipeWire recycles ids and a
> restarted stream can inherit its dead predecessor's within one poll. But
> `wpctl` resolves against the **id**. Passing a serial silently does nothing:
> the duck never engages, the original plays under every translation, and no
> error appears anywhere.

The duck node does not exist yet when `engage()` returns — `pw-loopback` takes
a moment to register with the graph, and `engage()` deliberately does not
re-read the graph to look for it, because a racing read could journal links to
ports that do not exist. So `DuckControl` resolves the node id **on each
transition** rather than once at construction. Reading it once meant the duck
was never built at all.

## The virtual microphone

A permanent config file at `~/.config/pipewire/pipewire.conf.d/90-sidetap-mic.conf`,
not something created at runtime. It presents two nodes:

| Node | Class | Purpose |
|---|---|---|
| `sidetap_tts_sink` | Audio/Sink | sidetap writes synthesised speech here |
| `sidetap_virtmic` | Audio/Source | your messenger lists this as a microphone |

It is permanent for a specific reason: **a runtime-created device gets a new
identity every session**, so Zoom and Viber lose the saved selection and fall
back to your real microphone — silently, with the remote party hearing your
untranslated voice.

The two nodes carry deliberately different descriptions ("sidetap TTS input"
versus "sidetap Virtual Mic"), because when both read the same, users select
the sink — the one only sidetap writes into — as their microphone, and the
remote party hears nothing with no error anywhere.

## The journal

Every link made or broken is written to
`~/.local/state/sidetap/routing-journal.json` **before the graph is touched**.

That ordering is the whole point. A crash between "write the journal" and
"change the graph" leaves a journal entry describing a change that never
happened, and replaying it is a harmless no-op. The reverse ordering would
leave the graph modified with no record — your call audio routed into a node
that no longer has a process behind it, and nothing able to find it.

`sidetap doctor --repair` replays the journal. `Router.repair()` also runs at
every startup, so an unclean exit repairs itself on the next launch.

Three properties the journal has to hold, each learned the hard way:

- **Writes are atomic** — temp file plus `os.replace`. A torn write erases the
  record of mutations that are already live.
- **A failed `pw-link` is never recorded as success.** The stream is left out of
  the routed set so the next poll retries it. Recording it would mean an app
  connected to nothing, permanently, with the watcher believing it was done.
- **Appends are deduplicated.** A stream that keeps failing is retried every
  poll; re-recording its links each time grew the journal without bound.

## Restoring

`restore()` replays the journal in reverse — relink what was broken, unlink
what was made — and terminates the duck loopback **unconditionally**, even when
the journal is empty. Starting sidetap before the call and quitting before it
begins is an ordinary thing to do, and it produces exactly that empty journal;
an early return there orphaned a `pw-loopback` process that no later run could
find, after which the next launch created a *second* node with the same name.
