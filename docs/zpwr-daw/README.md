```
███████╗██████╗ ██╗    ██╗██████╗       ██████╗  █████╗ ██╗    ██╗
╚══███╔╝██╔══██╗██║    ██║██╔══██╗      ██╔══██╗██╔══██╗██║    ██║
  ███╔╝ ██████╔╝██║ █╗ ██║██████╔╝█████╗██║  ██║███████║██║ █╗ ██║
 ███╔╝  ██╔═══╝ ██║███╗██║██╔══██╗╚════╝██║  ██║██╔══██║██║███╗██║
███████╗██║     ╚███╔███╔╝██║  ██║      ██████╔╝██║  ██║╚███╔███╔╝
╚══════╝╚═╝      ╚══╝╚══╝ ╚═╝  ╚═╝      ╚═════╝ ╚═╝  ╚═╝ ╚══╝╚══╝ 
```

![C++](https://img.shields.io/badge/C%2B%2B-20-05d9e8?style=flat-square)
![JavaScript](https://img.shields.io/badge/JavaScript-grid%20engine-ff2a6d?style=flat-square)
![Rust](https://img.shields.io/badge/Rust-bindings-39ff14?style=flat-square)
![Role](https://img.shields.io/badge/role-DAW%20arranger%20engine-d300c5?style=flat-square)
![Video](https://img.shields.io/badge/also-full%20video%20editor-ff2a6d?style=flat-square)
![C ABI](https://img.shields.io/badge/C%20ABI-FFI-05d9e8?style=flat-square)
![Export](https://img.shields.io/badge/export-Type--0%20MIDI-ff2a6d?style=flat-square)
![MenkeTechnologies](https://img.shields.io/badge/MenkeTechnologies-audio%20stack-d300c5?style=flat-square)

### `[ONE GRID ENGINE, N DOMAINS, TWO TRANSPORT BRIDGES]`

> *"One renderer + one interaction model + one value model, bound to a domain."*

### [`Read the Docs`](https://menketechnologies.github.io/MenkeTechnologiesMeta/zpwr-daw) &middot; [`Engineering Report`](https://menketechnologies.github.io/MenkeTechnologiesMeta/zpwr-daw/report) &middot; [`DAW Features Port Report`](https://menketechnologies.github.io/MenkeTechnologiesMeta/zpwr-daw/daw_features_port_report) &middot; [`Premiere Port Report`](https://menketechnologies.github.io/MenkeTechnologiesMeta/zpwr-daw/premiere_port_report)

A standalone **DAW arranger engine** that is **also a full video editor** — a
generalized canvas grid (notes / arranger / automation / triggers / autolanes /
launcher / highway domains, the arranger timeline now carrying **video** clips too),
a pure C++ `ClipEngine` with a swung audio-thread step clock, a C ABI for Rust hosts, and
byte-identical C++/JS MIDI export. Shared across the MenkeTechnologies audio stack.
Created by MenkeTechnologies. See the
[Block Reference](docs/reference.html) ([PDF](docs/reference.pdf)),
the [Engineering Report](docs/report.html), the
[DAW Arranger Port Report](docs/arranger_port_report.html), the
[DAW Features Port Report](docs/daw_features_port_report.html) and the
[Adobe Premiere Pro Port Report](docs/premiere_port_report.html).

# zpwr-daw

A full DAW arranger engine — extracted as a standalone library (formerly
`zpwr-clip-engine`). It started as a per-layer piano-roll pattern sequencer and
grew into a two-view DAW: an **Arrangement** timeline (tracks, clips, sections,
tempo/meter maps, markers, breakpoint automation) and a **Session** clip launcher
(scenes, follow actions), plus MIDI/JSON export and an in-progress JUCE audio-clip
layer. Playback runs on a native audio-thread step clock when the host wires it
(minimise-proof) and falls back to a JS timer otherwise.

Host-agnostic: the engine emits events (notes / CC / audio / bool triggers) and
exposes clip data via `model.serialize()`; **each host binds what an event does** —
MIDI in the synth plugins, trades in traderview, translations in ztranslator,
stryke transforms in Audio-Haxor — and it also runs standalone. See
[`docs/EMBEDDING.md`](docs/EMBEDDING.md) for the seams, and the live coverage
audit in [`docs/arranger_port_report.html`](docs/arranger_port_report.html).

## Video editing

A `video` clip is just another thing the grid arranger carries. Because the
timeline already moves notes and audio along one shared clock, dropping a **video
track type** onto it turned the DAW into a non-linear video editor on the same
canvas — and we then built out the whole Adobe Premiere Pro surface against it
until every row of the Premiere audit is covered. The live, citation-backed audit is
[`docs/premiere_port_report.html`](docs/premiere_port_report.html): every feature
names the exact `file:line` in `libs/zpwr-clip-engine/webui` where it lives.

- **edit on the timeline** — video tracks, blade/razor, ripple/insert/overwrite,
  slip/roll/slide/rate-stretch trims, three- and four-point editing from a source
  monitor, JKL shuttle, SMPTE drop-frame timecode, markers, sync/track lock, A/V
  link, multicam.
- **preview** — a program monitor that seeks the playhead frame each tick, pops
  out into a draggable player, with filmstrip thumbnails, safe-margin guides,
  master + per-track VU meters and playback-resolution frame-skip.
- **composite & grade** — Motion/Opacity/Crop/Flip with keyframes + easing, blend
  modes, ellipse/rect/pen masks (keyframable), luma/track-matte/chroma keying,
  adjustment layers, and a Lumetri-style color stack.
- **finish** — titles & Essential Graphics, transitions, optical-flow time
  interpolation, and an FCP-XML / Media Encoder export path.

Every **PORTED** row is a real citation, not a self-assigned score; the two
**PARTIAL** rows are shipped-with-a-limitation rather than missing (native
sample-accurate audio DSP wants a compiled plugin; Productions multi-user wants a
shared-storage sync transport — both are modelled in the webui today). The same
clip+automation timeline that emits MIDI and audio now emits a cut.

## Modular DAW-feature library

The DAW capabilities the arranger and Premiere reports don't cover ship as
pure, deterministic, host-agnostic ES modules under `libs/zpwr-clip-engine/webui`,
aggregated by the [`daw-features.js`](libs/zpwr-clip-engine/webui/daw-features.js)
barrel. Each function is unit-tested (`grid/tests/*.test.mjs`, run with
`node --test`); because these are pure data/math with no audible, native, or
hardware component, the test **is** the verification. A host binds them to its own
UI, audio, MIDI-out, or file I/O.

- **mixing console & routing** — VCA/DCA fader groups, selectable pan laws,
  mid-side width, polarity + mono-sum compatibility, pre/post-fader sends, PFL/AFL
  cue-bus modes, orderable/bypassable insert chains, sidechain key routing.
- **MIDI note tools** — partial quantize (strength/swing/ends), humanize (injected
  RNG), scale-lock, strum, chordify, ratchet.
- **automation math** — RDP thinning, LFO-to-envelope bake, curve segment shapes,
  and the read/write/touch/latch/trim mode-merge.
- **tempo/meter math** — musical-position ↔ seconds integration, beat-mapping from
  taps, metronome subdivisions/accents, non-linear tempo ramps.
- **arrangement** — named switchable arrangement alternatives + A/B structural diff.
- **interchange** — SMF import (`.mid` → notes) and Type-1 multitrack export.
- **notation data-model** — enharmonic pitch spelling, key signatures, duration
  decomposition, rests, beaming, transposing instruments, MusicXML serialize.
- **MIDI mapping** — learn/bind table, value-transform math, relative-encoder
  decode, toggle/momentary, macro fan-out, soft-takeover.

Live, citation-backed audit:
[`docs/daw_features_port_report.html`](docs/daw_features_port_report.html) — every
row names its `module:line` and the test that pins it. Live capture, physical
controller I/O, and the audible render stay host-side and are noted per row.

## Modular stereo audio engine (the fully modular DAW)

**The modular claim (INVENTIONS.md #65):** not a fixed channel-strip mixer with a
modular *device* bolted on, but a DAW whose entire signal path is a user-patchable
graph — **every track auto-owns a layer**, each layer is a stereo patch graph
hosting oscillators / FX / plugins, and master / aux / global-mod buses are
themselves patch graphs. Because all of these are the same `zpwr-patch-core` graph,
**every param is a mod-matrix target**: the same block/cable/mod-route model that
routes signal also routes modulation, and the synth panel + mod matrix are
generated from that one patch (not a hand-authored strip). "None found" is owned as
a claim, not proven — see the meta repo's `INVENTIONS.md`.

Every track auto-owns a **layer** (its note/MIDI graph) **and** a **stereo audio
graph** — `zpc::StereoGraph` (`PatchEngineT<StereoSample>`), where **one cable
carries an L/R pair**. It's a separate graph alongside the note-stream MIDI graph
and the mono float graph, shared across all four products (`libs/zpwr-patch-core`):

- **mono FX run in stereo for free** — `wrapMonoAsStereo` runs any of the
  mono blocks once per channel with independent L/R state (no hand-written stereo
  block set). `registerStereoModules` wraps every mono block **except** Oscillators
  (excluded) and the **Plugin** host (already stereo → `registerStereoPluginBlock`,
  a native stereo node, never dual-mono-wrapped).
- **per-track render** — `processBlock` feeds each layer's note output to that
  track's instrument Plugin node, runs the stereo graph for the block, and sums it
  into the master with the layer's **gain · pan (equal-power) · width (mid/side)**.
- **track device chain** — each track hosts an ordered list of VST3/AU plugins (`TrackDevices.h`): instrument devices render from the track's MIDI and sum into the track, effect devices process its stereo audio in place, all before width/gain/pan. Chains persist in the session (`devices` per track). The PATCH tab shows the TRACK CHAIN ribbon (`MIDI IN → MIDI FX → INSTRUMENT → AUDIO FX → INSERTS → OUT`, `webui/devices/track-devices.js`): click an instrument/FX stage to switch graphs, pick an instrument or insert from a scanned-plugin menu, open its editor window, bypass, remove, drag to reorder. Native functions: `loadTrackInstrument`, `dawTrackInstrument`, `dawOpenInstrument`, `dawRemoveInstrument`, `dawDevices`, `dawAddDevice`, `dawRemoveDevice`, `dawMoveDevice`, `dawBypassDevice`, `dawOpenDevice`, `dawDevicePart`, `dawSetDeviceRack`. The ribbon follows the active track via patch-core's `window.zpcNav` / `zpc-layerbar` event. `automation.js` from zgui-core is embedded as `zgui-automation.js` to avoid a basename collision with the clip-engine module. A meter after each device shows its output peak (`dawDeviceMeters`).
- **mod → mix** — the global mod control patch (LFOs/envs/MIDI/soft-keys) and each
  layer's own mod routes modulate Master + per-layer Vol/Pan/Width (the GLOBAL MOD
  / LAYER MOD patch-panel tabs).
- **cue + DJ crossfader** — a 2nd stereo **Cue** output for headphone/preview, plus
  an automatable **Crossfade** param: tracks pick an A/B group (`LayerProps.xfade`),
  the main mix crossfades A↔B (equal-power), and **cued** tracks sum to the Cue bus
  at full level independent of the crossfader.

Status: the engine path (graph, wrapper, stereo Plugin host, per-track render, mod,
cue/crossfade) is **compile/link-verified**, and the **in-app editor already exists** —
a 2nd `WebEditor` (namespaced `trk`, bound to the per-track `audioEngine`) drives the
same modular patch panel against a track's stereo graph: `selectTrkGraph(track)` →
`trksetActiveLayer` then `trkaddBlock`/`trksetBlockType`/`trksetBlockParam`/`trkaddCable`
load any of the blocks into that track's `StereoGraph` and wire them. Each track's
**whole** stereo graph (instrument node + FX blocks + cables + mod routes) now
round-trips through save/reload — `tracksToJson`/`restoreTracksFromJson` serialize the
full `PatchDef` per track (`patchToJson`), not just the hosted plugin. It still sums
silence until a track's graph hosts an instrument/source, and the one remaining step is
**not new code** but a **JUCE build + a human listening** to confirm audible output —
autonomous ticks compile-verify the path (they can't hear it).

## Built-in device library (Ableton-style)

Like Ableton Live ships its own devices, zpwr-daw ships a **built-in library of
instruments/effects that are curated graphs of our own zpc DSP blocks** — no
third-party plugins (`ZpwrSynth`/`ZpwrFx`/… are external, not the stdlib). A
**device** is exactly the `factoryPatch` pattern (a `PatchDef` of blocks + real
factory params), authored as data in
[`libs/zpwr-clip-engine/webui/devices/devices.js`](libs/zpwr-clip-engine/webui/devices/devices.js):
the roster covers devices across the DAW's **three track types**:

- **Instruments** (MIDI-in / stereo-out) — mono-block synth voices. A pitched
  source block reads the played note: Mallet (Modal), Wind (Blown), Strings (Bowed),
  Vocal (FOF), Pluck (Low-Pass Gate), Pulsar, Terrain, Scanned, Analog, Drift,
  Operator, Electric, Meld, Wavetable, and a two-block source→filter voice. A drum
  voice fires on each note-on instead: Drum Sampler (plays a loaded sample slot)
  and the DS drum synths (Kick, Snare, Clap, HH, Tom, Cymbal, FM, Clang). Drum Synth
  (`webui/devices/drum-synth.js`, INST menu) is one drum block picked by type and model,
  with velocity and MPE Slide (CC 74) moving its volume and color, played at its Tune or,
  for the blocks that follow the note, chromatically. Impulse
  layers eight one-shot sample slots in parallel, each behind a `KeyGate` so it
  sounds only on its key (the white keys C3 to C4). A voice played from the note
  ends in an amp envelope (an `ADSR` on the Gate into a `RingMod` multiply, after the
  device's blocks), so its notes stop at the note-off; the voice reaches both output
  channels. The user opens the device and edits its DSP blocks.
- **Audio FX** (per-track stereo graph) — EQ Eight, Compressor, Reverb, Delay/Echo,
  Auto Filter (Filter swept by an LFO), Saturator, Chorus, Phaser, Flanger, Doubler, Redux,
  Gate, Limiter, Vocoder… Echo and Phaser-Flanger open a panel with all their controls
  (INST menu, "Echo / Phaser-Flanger…"): Echo's synced lines, ping pong and mid/side, gate,
  ducking, noise, wobble and reverb placement, its Input down to -inf; Phaser-Flanger's LFO
  section with the waveform drawn for both channels, Duty Cycle, Phase or Spin, a second LFO
  and an envelope follower. Adding a device keeps the plugins the track already hosts.
- **MIDI FX** (note engine) — Arpeggiator, Chord, Euclidean, Velocity, Random,
  Strum, Ratchet, Humanize…

Each device's default params are named presets from
`zpwr-patch-core/BlockPresets.h` or the block's own defaults, so `deviceToPatch()` emits the exact
`patchToJson` v4 shape the engine loads. Every device is a real, loadable
block-graph, headless-verified (wiring, params, mod routes, JSON round-trip) by
[`grid/tests/devices.test.mjs`](libs/zpwr-clip-engine/webui/grid/tests/devices.test.mjs);
the citation-backed roster is [`docs/device_library_report.html`](docs/device_library_report.html)
(regenerate with `node scripts/gen-device-report.mjs`). Loaded devices get an
editable face from the existing auto-generated patch panel; bespoke zgui-core
device panels and a drag-in browser are the next layer.

```sh
node --test libs/zpwr-clip-engine/webui/grid/tests/devices.test.mjs
```

## Note-stream generative MIDI engine (`include/zpc/midi/`)

The generative side is a second `zpwr-patch-core` host whose cable signal is a
**note-event stream**, not audio. `NoteStream = std::vector<NoteEvent>` (sorted by
sample offset) is the signal type; every generator/transform is a
`zpc::ModuleInfoT<NoteStream>` node, so the same graph core that runs the audio FX
runs the MIDI FX — dynamic blocks, summed cables, the mod matrix, topo eval,
lock-free edits, JSON, and the shared WebEditor come for free
(`include/zpc/midi/MidiModules.h`). `registerMidiModules(reg, dict)` installs the
module bodies (ported verbatim from the former hand-rolled `MidiPatchGraph`);
`defaultMidiPatch()` wires the showcase **Chord → Arp** patch;
`convertLegacyMidiPatch()` upgrades the pre-zpc JSON schema. The note-stream signal
policy is `SignalTraits<NoteStream>`: a cable's stream folds into the slot sum with
note-on velocities scaled by the cable gain (gain ≤ 0 mutes note-ons; note-offs
always pass so nothing hangs).

`NoteEvent` carries `On / Off / CC / Bend / Pressure` plus a `detune` field
(microtuning in semitones → per-channel pitch-bend on output), so the modules
process CC, pitch-bend and channel-pressure in-stream, not just note on/off
(`include/zpc/midi/MidiTypes.h`). `MidiHostCtx` gives every module the per-block
`Transport` snapshot, a deterministic xorshift RNG seed, and the shared
`ChordDictionary` / `ChordEngine`; `MidiNoteState` (one per node) holds each
generator's private DSP state.

The generators:

- **Euclidean** (`Euclidean.h`) — Bjorklund's algorithm distributes `pulses` hits
  as evenly as possible over `steps` slots (with a `rotate` offset), the
  maximally-even rhythm primitive. `E(3,8)` → `x..x..x.` (tresillo), `E(5,8)` →
  `x.xx.xx.` (cinquillo). Also available as the arp's per-step gate overlay.
- **Arpeggiator** (`Arpeggiator.h`) — a stateful note-traversal engine over the
  held pool. Modes: Up / Down / Up-Down / Down-Up / Converge / Diverge / As-Played
  / Random / Chord. Each of up to `kMaxSteps` (16) columns is an `ArpStep` with its
  own enable, velocity, gate (>1 overlaps), transpose, **ratchet** (1..8 sub-hits),
  probability and tie. `ArpParams` adds musical `Division` (straight/dotted/triplet),
  1..4 octave span + octave mode, swing, latch, the Euclidean gate overlay, and
  timing/velocity humanize. `processStep(step, params, rng)` returns `Hit`s carrying
  a step-relative sub-offset and gate length; the clock lives in the host.
- **ChordEngine** (`ChordEngine.h`) — stateless voicing: one input note → a sorted,
  de-duplicated chord with inversion (0..4), sub-octave doubling (0..2), spread
  (0..2), transpose, per-voice strum delay (ms), an optional per-key chord map
  (Chromatic / Circle-of-Fifths / Lowest-Note layout), and an optional scale lock.
  Chord types come from `ChordDictionary` (triads, sixths, sevenths, extended
  9/11/13, suspended, added-tone, altered/jazz, quartal/cluster — count queried at
  runtime via `size()`, never hardcoded).
- **Scale** (`Scale.h`) — a mode catalog (major/minor family, church modes,
  pentatonic/blues, whole-tone/diminished/augmented, Hungarian/Japanese/Egyptian/
  Spanish) plus a `quantize()` that snaps arbitrary notes onto the nearest in-scale
  pitch, driving the arp's scale-locked harmony.
- **Cellular-automata note generators** — three pure `std::uint64_t` cores on an
  8×8 toroidal grid (cell = bit `y*8+x`), each shared between the MIDI module and
  its headless smoke test: **Game of Life** (`GameOfLife.h`, B3/S23), **Brian's
  Brain** (`BrianBrain.h`, ready/firing/dying three-state), and **Langton's Ant**
  (`Langton.h`, turn-flip-move). A read column advances one step per clock, and set
  cells in that column emit notes — non-repeating evolving patterns past a fixed
  step grid. `MidiNoteState` also carries Turing shift-register, Polymeter,
  Counterpoint, Bassline, and Scoop/Fall pitch-bend-sweep state for the rest of the
  module pack.

The JUCE bridge is separate (`include/zpc/midi/NoteGraphHost.h`, host-only):
`midiToNoteEvents()` parses a `juce::MidiBuffer` into the stream,
`emitNoteStreamToMidi()` renders a stream back to MIDI (microtuning → per-channel
bend), and `runNoteGraphLayers()` drives every non-muted/solo-respecting layer for
one audio block. `zpwr-midi-fx` sinks the output to MIDI; `zpwr-synth` feeds the
same stream straight into its voices — one translation, no per-host drift.

```sh
cmake --build build --target MidiModulesTest
./build/MidiModulesTest_artefacts/*/MidiModulesTest
```

## Ships three ways

One codebase, three distributions: a **standalone app**, a **VST3 plugin**, and
**embedded inside any GUI app** (audio or not — traderview → trades, ztranslator →
translations, Audio-Haxor → stryke on clips). This is the embeddable-arranger claim
(INVENTIONS.md #64): a *complete* two-view arranger (Arrangement + Session, clips,
breakpoint automation, tempo/meter maps) that runs standalone, as a VST3 inside
another DAW, **and** mounts in an arbitrary host off the same clip/automation
timeline. Honest caveats from the ledger: "None found" is owned, not proven; the
audio render path is written but **unverified pending a JUCE build**; and the
**non-audio** embeds (traderview → trades, ztranslator → translations) are
**aspirational design intent** — those app repos don't yet mount the clip engine.

The closest prior art isn't a clean match: NI **Maschine** is a groovebox tied to
their hardware workflow (by NI's own words, *"never a full DAW"*); **Komplete
Kontrol** is a plugin host, not a DAW; **Tracktion Engine** is a compile-time
library, not a loadable plugin. So a **general-purpose** full DAW arranger that
runs as a plugin *and* embeds in arbitrary GUI apps — including **non-audio** ones
(trades / translations / code off the same clip+automation timeline) — has no
clean dup found. Owned as a claim, *none-found* not proven — see the meta repo's
`INVENTIONS.md`.

It carries these pieces:

| Piece | Path | Role |
| --- | --- | --- |
| Generalized grid engine | `libs/zpwr-clip-engine/webui/grid/` | One canvas renderer + one interaction model + a value model, bound to a `domain`. The FL-Studio-style clip / timeline / arranger grid, host-agnostic. |
| Live look (CLIP tab) | `libs/zpwr-clip-engine/webui/clip/clip.css`, `libs/zpwr-clip-engine/webui/grid/session-view.js`, `libs/zpwr-clip-engine/webui/grid/grid-core.js` | The CLIP tab looks like Live 12 and keeps FL Studio's mouse. Colours come from Live's own theme file (`Default Dark Neutral Medium.ask`), new clips take Live's sixteen clip colours, and a clip draws as a title bar in its colour over its notes or waveform. The toolbar becomes one Control Bar in the order of the manual's sections (3.1), with Arrangement Record, Automation Arm, Re-Enable Automation, Capture MIDI and Session Record, the other commands folding behind its ⋯ button. **Arrangement:** the track headers sit right of the lanes (6.15) with the Track Activator, Solo and Arm buttons; a track's height follows its split line (6.9); the Overview strip on top shows every clip and outlines the visible part (drag to scroll and zoom, double-click for all; 6.1); the bottom strip is the minutes-seconds-milliseconds time ruler (6.1). **Session** (7.1-7.5): tracks as columns under their title bars, scenes as rows, the Main column on the right with each scene's launch button (coloured, with its tempo and signature, when the scene has its own) and Stop All Clips, a Track Status row of Clip Stop buttons with each playing clip's pie or progress bar, and under it each track's mixer strip (send knobs per return track, pan, volume with a post-fader level meter, crossfade A / B, Audio From (audio tracks: an input pair or Resampling) or MIDI From (MIDI tracks: all channels or one; the host's track monitor gives each track's note graph the MIDI In stream kept to its channel, `dawSetMidiFrom`) and Audio To (output to Main or a group, return or audio track), Monitor In / Auto / Off, Track Activator, Solo, Arm); the Main strip has the master fader and stereo meters. A scene's context menu renames it, sets its tempo and signature, and gives it one of Live's clip colours. The docked browser uses Live's UI font and sentence-case labels. Right-clicking a Session track title opens its track menu. Group tracks fold in the Session (their members' columns hidden, the fold saved with the Set), and a group's slots launch and stop the clips of the tracks in it (18.3). The Session takes Live's keys: Enter launches the selected slot, Cmd+Enter stops its track, the arrows select, 0 deactivates (42.15). **Automation Mode** (A): each Arrangement track draws its automation envelope over its clips, a chooser under the track name picks the parameter, and breakpoints are added, moved and deleted there with the mouse (21.2, 25.5.2). The browser docks on the left (Cmd+Option+5 shows or hides it), and the Control Bar adds the Global Quantization chooser and a Back to Arrangement button that lights while Session clips hold Arrangement tracks. Tracks show their colour on their headers and title bars. **Clip editor:** Live's MIDI Note Editor look (piano keys, shaded black-key rows, notes in `MidiNoteMaxVelocity` red fading with velocity) and the Velocity Editor lane under it, painted FL's way; the piano ruler marks the clip's scale, and Highlight Scales (K) tints its rows; each clip keeps its own Scale Mode, root and scale (Live 12 manual 8.2.4), set from the Control Bar's Scale button and choosers and read from a Live Set's clips (`clip-scale.js`). Opening a clip splits the Detail View under the Arrangement or Session (6.9); the Info View explains what the mouse is over. The clip panels left of the editor (8.1) hold the clip's name and colour, its Notes and Pitch and Time controls, its own Loop (Start marker, Position, Length) and its Launch settings (mode, quantization, Legato, Velocity, Follow Actions); an empty slot on an armed track has a Clip Record button. A clip's own loop is what Session and Arrangement play: from the Start marker to the loop end, then the loop. The Draw / Paint / Cut / Mute / Select tools, right-drag erase, Alt-drag copy and the keys work as before. Which theme colour serves which role, the sizes and the drag rates are this port's. Over each Session mixer strip the Device Slots list the track's hosted plug-ins (`dawDeviceSlots`, `TrackDevices::slotsJson`): the light turns one on or off, its name opens it, + adds one, right-click moves, replaces or removes it. The + here and the markers in the TRACK CHAIN ribbon open a contextual browser (`grid/device-browser.js`, `dawPluginList`) holding only the devices that fit the track. |
| Grid domains | `libs/zpwr-clip-engine/webui/grid/domains/` | Eight bindings: `notes.js` (pitch lanes × step cells, value = note length → the CLIP piano-roll), `arranger.js` (tracks × bars, cells = clip ids → the DAW arrangement; double-click a clip drills into its notes), `automation.js` (macro lanes × 8-bar blocks, value 0..1 → the ALS section-overrides timeline), `triggers.js` (action lanes × time slots, value = bool → the LOGIC view: verified ztranslator rule programs scheduled on the arranger bars, gated on static analysis), `autolanes.js` (MPE/CC lanes → Pitch Bend / CC74 / Channel Pressure as their real MIDI messages), `launcher.js` (scene grid → the Session clip launcher), `highway.js` (keys / pads / drums lanes × steps → the read-only play-along note highway over the same ClipSeq pattern; it renders verdicts and never grades). `requests.js` (request lanes × millisecond ticks → a network run on the arrangement grid: each send is a region, with latency, status class and retry backoff as breakpoint lanes on the same axis).|
| Transport bridges | `libs/zpwr-clip-engine/webui/grid/transport/` | `juce-bridge.js` (`nf` → JUCE `WebBrowserComponent` native fns) and `tauri-bridge.js` (`nf` → Tauri `invoke`). The frontend never knows which host it runs in. |
| Slot sequencer | `libs/zpwr-clip-engine/webui/grid/sequencer.js` | A JS step clock that walks the time axis and fires every set cell per slot (swing-aware). Drives the triggers domain and is the JS-fallback clock for any host without a native engine. |
| Verified logic clips | `libs/zpwr-clip-engine/webui/grid/domains/triggers.js`, `libs/ztranslator-core/src/verify.rs` | Rule programs scheduled as clips on the arranger timeline. A cell carries `{ source, rules }`; the host verifies it live through `zt_invoke("ztr_verify_source", { text, label })` -> `verify::analyze_program` and refuses to arm any clip whose analysis reports a `Severity::Error` finding — dead code, contradiction, tautology, division by zero, infinite loop, broken goto. Warnings and infos do not block. Programs fire as `ClipEvent::Logic` on the same swung step boundary as notes. |
| Session Proof (whole-session verification gate) | `libs/zpwr-clip-engine/webui/clip/session-proof.js`, `libs/zpwr-patch-core/webui/zpc-patch-audit.js` | Lifts the per-clip arm gate to the whole session: one static pass composing every scheduled logic clip's `verify.rs` analysis with the three patch-graph analyzers — Mod Reach (`zpc-mod-reach.js`), Sum Map (`zpc-sum-map.js`) and Patch Audit (`zpc-patch-audit.js`) — into one graded findings report, and refuses to export/render (`clipExportMidi`, `exportProject`) a session with a provable `Severity::Error`. Errors block, warnings/infos allow — `sessionIsRenderable(analysis)` is the session-scope sibling of `program_is_armable`. The Error set is deliberately narrow (a provably-wrong logic program or a summing bus that provably clips) so an over-conservative gate never blocks a valid render. Reachable from the ⌘K palette ("Session Proof") and fired automatically as the export gate. |
| Command palette & automation vocabulary | `libs/zpwr-patch-core/webui/zpc-command-palette.js` | The ⌘K palette over every visible tab and enabled header action (the toolbar `⌘K` button is the reliable trigger inside a plugin host that eats the keystroke). The same list is published on the shared bus via `ZGui.palette.setCommands()`, so each row is also addressable **by id** from a saved `ZGui.userCommands` chain — the ids fill the chain editor's action dropdown and the `zgui:user-command` router resolves them. Ids come from structure, never from a translated label: `tab.<data-pane>` for a tab (`tab.produce`, `tab.ztranslate`, `tab.pdf` are the DAW-only ones), `action.<element-id>` for a header button, and literals for the analyzers (`audit.patch`, `audit.mod-reach`, `audit.sum-map`, `audit.euclid-orbit`, `audit.session-proof`, `terminal.toggle`). The DAW-only tabs reveal themselves after their module boots, so the vocabulary is republished on init, on every open, and right before the router resolves an id. |
| Clip editor command bus | `libs/zpwr-clip-engine/webui/clip/editor-commands.js`, `libs/zpwr-clip-engine/webui/clip/clip-command-palette.js` | The clip editor's own catalog — every registered feature as a `tool` command, plus the video / audio / MIDI / transform / automation / measure / project-tool clip effects — published so each command is addressable **by id**, not only clickable. `publishCommandBus()` registers it wherever the host has somewhere to put it — as typed verbs on `ZGui.automation` where that bus is loaded (zgui-core `automation.js`, now bundled — see **GUI Automation Bus** below; the clip catalog reaches the bus through the vocabulary mirror rather than this call, because a classic script injected after the clip module graph has evaluated arrives too late for it) and as rows in the zpc command vocabulary (`window.zpcRegisterCommands` → `ZGui.palette.setCommands()` → the `zgui:user-command` router), at editor init rather than on first ⌘K, so a saved chain resolves the ids even if the palette is never opened. A verb id is `clip.<surface>.<catalog id>` — structural, never derived from a translated label, and surface-qualified because the bare catalog id is not unique (a scalar feature is both a video effect and a tool). Each verb declares a reversibility class: `tool` / `measure` / `project-tool` only compute, so they are `pure`; a media command with a host `onRun` writes an effect onto the clip with no inverse, so it declares `irreversible` and a transaction refuses it rather than stranding a chain half-undone at abort. Rows are tagged `bulk`, which keeps a four-figure catalog out of the zpc overlay's row list while leaving every id routable — the editor ships its own filtered palette for browsing them, reachable from the zpc palette as one row. Totals are never written down: `commandCount()` / `paletteStats()` derive them from the live catalog. |
| Plugin block picker | `libs/zpwr-patch-core/webui/index.html`, `app/src/PluginEditor.cpp` | A `Plugin` block in the track's audio graph hosts a real VST3 / AU. The card's **⭳ PLUGIN** button calls the `trkloadPluginIntoNode` native function, which opens the host's plugin picker and loads the chosen plugin into that node's `PluginNodeState`. The button renders only where the host wired `EditorConfig::loadPluginIntoNode` — the DAW's audio graph does, the note-stream graph does not. |
| Native-fn coverage gate | `test/webeditor-native-fn-coverage.test.js` | `zpc::WebEditor` registers 157 native functions and never removes one (a registered name is an ABI an out-of-tree host may depend on), so a name nobody calls is indistinguishable from a wiring bug. This test parses the `pfx("name")` registrations out of `WebEditor.h`, parses the frontend bundle list out of `app/CMakeLists.txt`, and asserts every registered name is either called by a bundled file or carries a self-naming `no frontend caller (<name>):` note within 30 lines of its own registration. 9 names are on the explained list — see the table in `libs/zpwr-patch-core/README.md` for each one's reason and consumer. Reachability is decided by the quoted-string-literal test ``/['"`][A-Za-z0-9_]*name['"`]/``, because a caller writes the name verbatim or composes it onto the graph's `uiPrefix` (`"trkgetPatch"`); the looser "is it mentioned" test reports eight, hiding `morphSet` behind an unrelated JS local of the same name in `index.html`. |
| Pure C++ engine | `include/zpc/ClipEngine.h` | JUCE-free pattern model + swung step clock + event queue. Timing/length semantics ported verbatim from the clip.js fallback sequencer. `ClipEvent::Logic` (additive over `NoteOn`/`NoteOff`) schedules verified logic clips via `setLogicClips` on the same timebase. |
| MIDI File export | `include/zpc/MidiFile.h`, `libs/zpwr-clip-engine/webui/grid/export/midi.js` | Renders a pattern to a Type-0 Standard MIDI File — import the sequencer into any compatible DAW (Ableton, FL, Logic, Reaper). Byte-identical C++ and JS exporters. |
| Ableton `.als` import | `libs/zpwr-clip-engine/webui/grid/als-import.js` | Reads an Ableton Live Set (gzip XML) into a project — tracks, returns and master with native routing (groups, pre/post sends), faders, MIDI clips with loops unrolled, audio clips that play (samples resolved beside the set, warps rendered at the set tempo, loops, transpose, gain, fades), tempo and meter changes, the Session view, locators. Float-time notes (fractional grid-step + exact beat length). Dependency-free XML parser; element paths checked against Live 10.0, 11.0 and 12.0 sets. |
| Opening Live Sets from the system | `app/src/StandaloneApp.cpp`, `app/resources/DocumentTypes.plist`, `app/src/PluginProcessor.cpp` (`openDocument`), `app/src/PluginEditor.cpp` (`dawTakePendingOpen`) | The standalone app declares the `.als` document type, so a Live Set double-clicked in Finder (with ZpwrDaw chosen in Open With), dropped on the Dock icon, or passed on the command line (`open -a ZpwrDaw Song.als`) opens in it. The type is registered at `LSHandlerRank` Alternate, so Live stays the default app for its Sets. `StandaloneApp.cpp` is JUCE's standalone application (`JUCE_USE_CUSTOM_PLUGIN_STANDALONE_APP`) plus the files the system hands it: each goes to the processor's open queue, the editor announces it (`open-document`), and the page takes it (`dawTakePendingOpen`) and opens it as the OPEN button does. A Set handed over at launch waits until the page has loaded. `dawOpenProject` answers with the Set's path and a URL (`/project-text/<n>`, served once by the editor's resource provider) instead of the text: an inflated Set runs to tens of megabytes. JUCE 8.0.13's event bridge escaped every native reply with one whole-string copy per backslash or quote, quadratic in its size, so the build runs `app/cmake/juce-emit-event-escape.cmake` on JUCE (CMake `PATCH_COMMAND` when JUCE is fetched), which escapes in one pass with the same output. |
| Session clip launcher (per-track) | `libs/zpwr-clip-engine/webui/grid/ableton-launcher.js` | Live-style per-track clip slots as a pure state machine: each track plays one clip and launches it independently of the scene, on a global or per-clip launch quantization (None, bars, note values, triplets). Trigger / Gate / Toggle / Repeat launch modes, per-clip Legato, track stop buttons, scene launch that respects removed slot stop buttons, and Follow Actions A/B (chance weights, linked or unlinked follow time, multiplier, groups split by empty slots, jump). `advance(state, grid, beat, rng)` returns exact-beat start/stop events with the clip play offset; randomness is an injected rng. It drives Session view playback through `session-player.js`: each track plays its own slot on the transport, slots have launch / stop buttons, and TOOLS sets global and per-clip launch settings. |
| Arrangement audio clips | `include/zpc/AudioClip.h`, `include/zpc/ClipAudio.h`, `app/src/PluginEditor.cpp` | One `AudioClipPlayer` for the arrangement: samples decode by path on a worker pool (`clipAudioLoadPath`, first existing candidate wins), Ableton-warped clips render once per tempo (`clipAudioRender` — each warp segment by the clip's Warp Mode: Tones as WSOLA, Texture as grain overlap-add with Fluctuation, Complex as a phase vocoder, Complex Pro as a phase vocoder with formant preservation, Re-Pitch as a resample, Beats as unstretched slices at detected transients or a Preserve beat grid with each gap per Transient Loop Mode (Off silent, Forward, Back-and-Forth) and Transient Envelope; transpose on top. An imported Set's per-clip settings arrive as `clipAudioRender`'s 9th argument (`zpc::dsp::WarpParams`): Tones / Texture Grain Size as milliseconds, Fluctuation and Formants as percentages, and the Complex Pro Envelope / 16 as the formant smoothing in bins (Live's 128 gives 8) — these units are this port's, Live does not publish them), and every voice carries its track so `processBlock` renders it into that track's signal ahead of its graph, devices and fader. Transport start and loop wraps enter audio already under way part-way through. |
| Track routing | `app/src/PluginProcessor.cpp` (`setRouting`), `libs/zpwr-clip-engine/webui/clip/clip-seq.js` (`routingSpec`) | Groups, return tracks and the master are ordinary tracks that sum their inputs: each track's post-fader output goes to its group, else the master track when the project has one, else the main out; sends feed other tracks pre- (after the devices) or post-fader. Tracks render sources-first (topological order; a link that would close a cycle is dropped), and a bus stays audible under solo. A track's graph reads its signal (instrument voice + clips + bus input) as `Src_In` when the patch uses it, so built-in effects process the track. MIDI To (Live 12 manual 17.5.2.4, 17.5.2.6; `libs/zpwr-clip-engine/webui/grid/midi-route.js`, `app/src/TrackEvent.h`): a MIDI track can play another instrument track on a channel 1-16, set from its Audio To menu, so several tracks feed one multi-timbral plug-in's parts; its notes, pitch bend, CCs and pressure reach that track's instrument on the channel (`dawTrackNote`, and `dawTrackPitchBend` / `dawTrackCC` / `dawTrackPressure` with a channel), directly rather than through the target's MIDI effects. Its first choice, Track In, feeds the target track's input instead: the notes pass the source's MIDI effects, then the target's (`midiFxPath`), and play its instrument on channel 1. |
| Mixer and device automation | `app/src/PluginEditor.cpp` (`dawAutomateTrack`, `dawSetChainParam`, `dawSetBlockParam`, `dawSetSendAmount`), `app/src/PluginProcessor.cpp` (the fader ramp, `setSendAmount`), `libs/zpwr-patch-core/webui/index.html` (`zpc-mixer-move`), `libs/zpwr-clip-engine/webui/grid/ableton-automation.js` | The automation view's **Track Volume** and **Track Pan** lanes are Live's mixer automation. While the Arrangement plays they set the track's fader (linear gain, up to Live's +6 dB) and pan, and the processor ramps each change across the next block so stepped values do not click. A Live Set's track and return-track Volume / Pan envelopes import as these lanes, and the lanes save with the project. A Set's plugin-parameter envelopes play through `dawSetChainParam` (the plugin on its graph node, the parameter by the id JUCE reports), and converted Live devices' parameter envelopes through `dawSetBlockParam`. Covered so far: Auto Filter, Reverb, Delay, Saturator and EQ Eight's main parameters. With TOOLS › Automation Arm on, moving a track's Volume or Pan in the MIXER tab while the Arrangement plays records it into its lane: the MIXER page announces each strip move as a `zpc-mixer-move` window event. A hosted plugin's parameters record the same way while its window is open: `zpc::ParamGestureWatch` passes on the moves made inside a change gesture (a knob grabbed in the plugin's editor; the host's own automation playback is not one) as `param-move` events, into the instrument's plugin-parameter lanes or an INSERTS plugin's lanes by slot and parameter index (`dawSetDeviceParam` plays those). Moving an automated control without recording overrides its lane until TOOLS › Re-Enable Automation. A Set's send envelopes import as send lanes, which set each send's amount in place (`dawSetSendAmount`) without re-planning the routing; send amounts step per lane value, unramped. |
| Mixer meters | `libs/zpwr-patch-core/include/zpc/MixerMeters.h` | Post-fader peak per track, master peak and momentary loudness (BS.1770 K-weighting, ~400 ms), read by the MIXER tab (`getMixerMeters`) and the `mixer.meters` bus verb. |
| Master volume | `app/src/PluginProcessor.h` (`setMasterGainDb`), `app/src/PluginEditor.cpp` (`setMasterProp`, `getMixer`) | The mixer page's master fader and Push 2's master encoder set the master out in dB (-24..+24, as zpwr-synth's Master Out): the main output is scaled by it ahead of the master meter, ramped across each block, and the setting is saved with the session. |
| Track order | `app/src/PluginProcessor.cpp` (`reorderTracks`, `copyTrackDevices`), `libs/zpwr-clip-engine/webui/grid/track-order.js` | The host keeps tracks by index. When tracks are inserted, deleted, moved or undone, the page sends where each one was (`dawReorderTracks`) and its graphs, built-in voice, sampler, devices, racks, sidechain keys, fader and MIDI map move with it. Duplicating a track copies its devices (`dawCopyTrackDevices`). Undoing a track's deletion brings back its clips and settings but not its hosted devices. |
| Multiband Rack / Mid-Side Rack | `app/src/RackSplit.h`, `app/src/TrackDevices.h` (`setPart`, `setRack`), `webui/devices/track-devices.js` | The rack picker on an INSERTS chip puts that device on the Low, Mid or High band, or on the Mid or Side; neighbouring devices in the same kind of rack share it, in series on the same part and in parallel across parts. A Multiband Rack has two crossovers and a slope: 24 dB (Linkwitz-Riley, flat when summed, with the crossovers' phase shift) or 6 dB (the bands sum to the input exactly). Parts with different plugin latency are lined up (up to 1 s), bypassed devices included. A device moved into the middle of a rack leaves two racks with the same settings. Saved with the session. Not done: a linear-phase crossover, and a level, mute or solo per part. |
| Delay compensation | `include/zpc/DelayComp.h`, `app/src/TrackDevices.h` (`latencySamples`), `app/src/PluginProcessor.cpp` | On by default, as Live's Options › Delay Compensation (TOOLS › Delay Compensation, `dawDelayCompensation`, saved with the session). each block a track's chain latency is its hosted plugins' reported latency plus each External Audio Effect's or External Instrument's Hardware Latency (a Multiband or Mid-Side Rack counts as its latest part); every track's output after its devices is delayed by how much less latency it has than the slowest track, so all tracks line up before their sends and faders. With groups and return tracks, their chains count too (`zpc::planCompensation`): a bus's inputs line up at its latest feeder, the main out waits for the latest path, and a track whose feeds need different delays (a dry path to the main out and a send to a slow return) gets a hold shared by every feed plus an extra delay on each feed that needs more (its first 12 sends). A bus's own sources (its clips, instrument, monitored input) wait for its inputs before they meet them. Delays hold up to 1 s and are made off the audio thread when first needed. TOOLS › Reduced Latency When Monitoring (offered while compensation is on, off by default here, saved with the session) drops every compensation delay of an input-monitored track (an audio input pair, or a MIDI track hearing MIDI In), so it plays with the least latency while the other tracks, returns included, stay compensated. A track's Track Delay (track menu, ms or samples; `dawSetTrackDelay`) rides on the same plan: planned as if its chain were that much faster (`zpc::effectiveLatency`), a delayed track lands that late and a pre-delayed one that early against the rest. It applies only while compensation is on, and the menu item is greyed out with it off. |
| Freeze / Bounce to Audio | `app/src/TrackBounce.h`, `libs/zpwr-clip-engine/webui/grid/ableton-bounce.js`, `libs/zpwr-clip-engine/webui/clip/clip-seq.js` (`bounceTrack`) | The track menu's **Bounce to new track**, **Freeze**, **Unfreeze** and **Flatten**. The page plays the track's arranged region (plus one bar of tail) while the host records that track after its devices and before its fader, sends and pan into a 32-bit float WAV (`dawBounceStart` / `dawBounceStop`, over `zpc::WavRecorder`). The WAV comes back as an unwarped audio part on a new audio track below the source, so it saves and reloads like an imported Live clip. Freeze also silences the source track (its `frozen` field names the audio track); Unfreeze deletes the audio track, Flatten deletes the source. The capture runs in real time, because the page's clock plays the notes, and is armed in the same turn that starts playback, so it begins within one audio block of the region's first step. |
| MIDI Monitor | `app/src/MidiLog.h`, `app/src/PluginEditor.cpp`, `libs/zpwr-clip-engine/webui/grid/ableton-m4l.js` | TOOLS › MIDI Monitor shows the channel messages the host receives (hardware MIDI In and the page keyboards) as they arrive, with the chord the held notes make (`formatMidiMessage`, `chordName`). The host logs them lock-free on the audio thread (`MidiLog`) and the page drains the log (`dawMidiLog`). |
| Tuning System | `app/src/Tuning.h`, `app/src/PluginProcessor.cpp`, `app/src/PluginEditor.cpp`, `libs/zpwr-clip-engine/webui/grid/ableton-tuning.js` | TOOLS › Tuning System loads a `.scl` / `.ascl` file (Scala with Ableton's `@ABL` directives: reference pitch, note names, note range). The page computes every MIDI note's frequency (`asclFreq`) and sends its offset in cents from 12-TET (the convention of `zpc/Scala.h` and zpwr-synth); the host's sampler voices (Simpler, Sampler, Drum Rack pads, slices) move each note and the zone's root by their offsets (`TuningTable`), so a root still plays its sample as recorded. The built-in synth and hosted plug-ins keep equal temperament. The tuning saves with the project; Tuning System › off goes back. |
| CC Control and MIDI targets | `app/src/TrackEvent.h`, `app/src/PluginProcessor.cpp`, `app/src/PluginEditor.cpp`, `libs/zpwr-clip-engine/webui/grid/track-modulators.js`, `libs/zpwr-clip-engine/webui/grid/rack-panel.js` | A track's Modulators… take CC Control (mod wheel, pitch bend, pressure, Custom A and custom CCs, sent when they change), and modulators and Rack macros can target MIDI to the track's instrument: `cc:<n>`, `bend`, `pressure`. The page sends them with `dawTrackCC`, `dawTrackPitchBend` and `dawTrackPressure`; the host queues them with the track's notes (`TrackEvent`) and the track's instrument hears them on MIDI channel 1 the next block. The built-in sampler takes pitch bend but not CCs or pressure. |
| MIDI sync output | `app/src/MidiSyncOut.h`, `app/src/PluginEditor.cpp` (`dawMidiSync`), `libs/zpwr-clip-engine/webui/grid/midisync.js` | TOOLS › MIDI Sync… picks a MIDI output port and sends it MIDI Clock with Song Position (Start, or Song Position and Continue mid-song; Stop) and / or MIDI Timecode (full frame, then quarter frames) as the transport plays. The page's step clock times them, so they arrive within a few milliseconds, not sample-accurate. The host passes only sync messages. |
| External Sync (MIDI Clock / Timecode in) | `app/src/ExternalSync.h` (`MidiClockIn`, `MidiTimecodeIn`), `app/src/PluginEditor.cpp` (`dawExtSync`), `libs/zpwr-clip-engine/webui/grid/ext-sync.js` | The toolbar's **EXT** switch (TOOLS › External Sync) follows an external sequencer's MIDI Clock arriving on the MIDI input (Live 12 manual 37.3.2). The host times every clock tick, Start, Continue, Stop and Song Position Pointer by wall time as it arrives: the tempo is the tick rate (24 a beat) averaged over the last beat, a pointer counts 16ths, and Start plays from 0 and Continue from the pointer, each from the first tick after it. The page sets the tempo field from it, starts the transport at the host's position (wrapped into the loop when Loop is on) on a start or a jump, stops with it, and keeps its step clock on the host's beat with Link's correction. A dot on EXT shows usable clock arriving; EXT and FOLLOW switch each other off, as Live's External Sync and Tempo Follower are mutually exclusive. With TOOLS › External Sync Type: MIDI Timecode, EXT follows timecode instead: the host assembles the quarter frames (the code two frames old at its last piece, less a quarter frame, then a quarter frame at a time), takes Full Frame locates, reads the rate from the stream unless TOOLS › Timecode Rate… forces one, and counts starts and jumps; the page maps the time less the Timecode Offset (the Arrangement's start) through the tempo map to a step and starts, moves and phase-locks the transport there, the tempo staying the Set's ("Tempo changes cannot be tracked"). TOOLS › Sync Delay… holds the followed position back by up to ±100 ms (Live 37.3.3; the range is this port's). |
| MPE Control | `app/src/MpeControl.h`, `app/src/PluginEditor.cpp` (`dawMpeControl`), `libs/zpwr-clip-engine/webui/grid/ableton-m4l.js` | TOOLS › MPE Control… applies Live's MPE Control to the MIDI the host receives, before the tracks hear it, per MPE member channel: Press (curve, Default, Swap to Slide, Press to AT on the master channel), Slide (curve, Default, Abs / Rel / Ons, Slide to Mod) and NotePB (Pitch Range divides the bend, NotePB to PB on the master channel). Live puts it on a track; this port applies one to the input. |
| Rack zones and Chain Select | `app/src/RackRouting.h`, `app/src/PluginEditor.cpp` (`dawSetTrackChain`, `dawChainSelector`), `libs/zpwr-clip-engine/webui/grid/als-devices.js` (`chainToPatch`) | An imported Set's racks keep their branch zones: a plugin inside an Instrument, Drum or MIDI Effect Rack branch hears only the notes that branch's Key, Velocity and Chain Select zones let through (fades scale the velocity; a Drum Rack pad's plugin hears its receiving note, shifted to its sending note). A rack whose Chain Select zones leave values out gets a gate per branch, set from the rack's Chain Selector: an Audio Effect Rack branch outside its zone gets no input, and a branch's output is silenced outside a fading zone, otherwise left to ring out. The Chain Selector's envelope imports as an automation lane, and the selector is a macro, modulator and clip envelope target. The routing is saved with the session and dropped once the track's graph is edited into a different node count. Samplers in a rack branch play into the track signal, so these zones do not reach them (reported at import). The track menu's Rack Round Robin sends each note to one of an Instrument or MIDI Effect Rack's chains, the next each time (`RoundRobin.h`), with a Reset Interval. |
| Drum Rack return chains | `include/zpc/AudioClip.h` (`processTracks`), `app/src/PluginProcessor.cpp` (`setTrackSampler`), `libs/zpwr-clip-engine/webui/grid/als-devices.js` (`chainToPatch`) | An imported Drum Rack's return chains play: each runs its devices on its pads' sends and joins the rack's output at its volume. A plugin pad sends by graph cable; a sampler pad's voices also render into the track's send bus (return k on channels 2k / 2k + 1, at the pad's send level), which the track graph reads as its return inputs. Sends tap the pad after its volume (this port's). Up to six returns per track and 32 sending tracks. |
| Sidechain Key | `app/src/PluginProcessor.cpp` (`setSidechainTrack`), `app/src/PluginEditor.cpp` (`dawSidechainSource`) | The Sidechain global mod is keyed by the audio input, or by a chosen track's level (its previous block's post-fader peak, one block late): map Sidechain to a track's gain in the patch editor to duck it, as Live's sidechain compression does. TOOLS › Sidechain Key picks the track; saved with the Set. |
| Plug-in sidechain input | `app/src/TrackDevices.h` (`setSidechain`), `app/src/PluginProcessor.cpp` (`setDeviceSidechain`, `setRouting`), `libs/zpwr-patch-core/include/zpc/PluginHost.h` (`PluginInsert`), `webui/devices/track-devices.js` | A hosted plugin with a sidechain input (a second input bus) shows a sidechain picker on its INSERTS chip: the chosen track's post-fader audio feeds that input as a stereo key, in the same block — the key track renders first. A key that would close a routing cycle arrives a block late. Saved with the Set (`sidechain` per device). The tap point (post-fader) is this port's. |
| MIDI Map (MIDI Learn) | `libs/zpwr-patch-core/include/zpc/MidiParamLearn.h`, `app/src/PluginProcessor.cpp`, `app/src/PluginEditor.cpp` | The patch editor's **MIDI Learn** (right-click a knob) now works in zpwr-daw, on the note graph's and the audio graph's knobs alike: the next controller to arrive binds to the knob with its range and skew, and from then on each new value sets that parameter, independent of host automation (the knob can still be moved in between). The knob's menu then picks the MIDI mode, as Live's MIDI Map does: Absolute, or a relative encoder (two's complement, signed bit, binary offset: each value a step from the parameter's current value); an Absolute binding can take over by Pickup, moving the parameter only once the control reaches its value (`midiParamMode`). Right-click › Clear MIDI removes it; the bindings and their modes save with the session. |
| Resampling | `app/src/InputCapture.h` (`tapResample`), `app/src/PluginProcessor.cpp`, `libs/zpwr-clip-engine/webui/clip/clip-seq.js` | An audio track set to **Input: Resampling** records the Main output (after the master fader) into its takes instead of the interface input, and the track's own output is left out of the mix while the take runs, as Live suppresses it. The take's clock and bar mark work as for any input take. |
| Export Audio/Video | `app/src/ExportRender.h`, `app/src/PluginEditor.cpp` (`dawExportStart`, `dawExportQuiet`, `dawExportFinish`), `libs/zpwr-clip-engine/webui/grid/ableton-export.js`, `libs/zpwr-clip-engine/webui/grid/export-dialog.js` | TOOLS › **Export Audio/Video** (⌘⇧R in the Arrangement), as Live's dialog. **Rendered Track:** Main (after the master fader), All Individual Tracks (each track after its fader, plus the Main), or one track. **Range:** Render Start and Length in bars; the default is the whole Set, or the loop brace (standing for a time selection). **Options:** Render as Loop, Convert to Mono, Normalize, Sample Rate, File Type (WAV, AIFF, FLAC) and Bit Depth (16, 24, 32), with No Dither, Rectangular or Triangular dither below 32 bits. **Recording:** the page plays the range in real time while the host streams each output to a 32-bit float WAV on its own writer thread (`zpc::WavRecorder`), so a long render of many tracks does not sit in memory. **Rendering:** each capture is read back and finished in order: the Render as Loop tail (recorded after the range until the capture has carried no sound above -90 dBFS for 2 s, at most 30 s) is added onto the start, mono is the average of the channels, the sample rate is converted with JUCE's windowed-sinc resampler, the peak is normalized to 0 dBFS, then dither. The files are written where the user chooses. The silence floor, the 2 s hold, the 30 s cap, the mono average and the resampler are this port's; Live finds the tail in a first pass and resamples with SoX. Live's Encode MP3 writes a CBR 320 kbps MP3 (Live 12 manual 5.1.3.3) on its own or beside the PCM file (Encode PCM), through the LAME encoder (`lame`, found in the usual install folders, on the PATH or at $LAME; `exportrender::encodeMp3`); without it the page says so and writes the PCM file. POW-r dither, the analysis file and video are not offered. |
| Live input recording | `app/src/InputCapture.h`, `libs/zpwr-clip-engine/webui/grid/ableton-input.js`, `libs/zpwr-clip-engine/webui/clip/clip-seq.js` (`recordInput`) | The track menu's **Record audio input** (audio tracks) / **Record MIDI input** (other tracks) and **Stop recording**. Playback starts from the play-start bar with the take armed in the same turn; the take ends when the transport stops. An audio take writes the interface's stereo input to a 32-bit float WAV and lands on the track as an unwarped audio clip; a MIDI take queues every incoming channel message (hardware MIDI in and the PERFORM keyboard) with its sample offset and lands as a MIDI clip of the notes as played, unquantized (`dawInputStart` / `dawInputStop`). The take is armed before any count-in, so the first step of its start bar marks the host (`dawInputMark`); the take reports that mark with the audio device's input and output latency, and the clip starts at the mark plus the output latency, plus the input latency for audio (MIDI is played by ear and arrives at once), so a take lines up with the bar as the player heard it. A take recorded where a clip already starts on that bar becomes another take of it, and the track menu chooses which take plays there; **Comp takes…** opens take lanes under the clip editor (`libs/zpwr-clip-engine/webui/grid/comp-lanes.js`), one lane per take: drag across a take, snapped to a grid, or click it to switch the region under the pointer, and Apply adds the comp as a new take. Input monitoring: an audio track's menu has **Arm recording**, **Monitor** (Auto / In / Off) and **Input** (an interface pair); the page resolves Live's rule (Auto while armed and not playing clips, In always and silencing the track's clips) and the host mixes the pair into the track before its graph and devices (`include/zpc/TrackMonitor.h`, `dawSetMonitor`). MIDI tracks have the same Arm and Monitor: a track's layer hears incoming MIDI on In, never on Off, and on Auto when armed or selected (Live auto-arms the selected MIDI track), through patch-core's gated `runNoteGraphLayers` (`dawSetMidiMonitor`). Otherwise the input bus is never mixed into the output; an audio take unmutes the standalone's input, which JUCE mutes by default against feedback. |
| External Audio Effect / External Instrument | `app/src/ExternalDevice.h`, `app/src/ExternalMidiPorts.h`, `app/src/TrackDevices.h` (`addExternal`), `webui/devices/track-devices.js` | **+ EXT FX** / **+ EXT INST** in the PATCH tab's INSERTS put outboard hardware in the track's device chain; the chip opens its controls inline. The effect sends the track out of an interface output pair at Gain To, takes the hardware's return from an input pair at Gain From (Invert flips its phase), and Dry/Wet mixes the return with the dry signal delayed by the Hardware Latency (ms or samples) so the two line up. The instrument sends the track's MIDI, re-channelled, to the port its MIDI To chooser names (a physical MIDI output port, saved by identifier, or the standalone's own MIDI output) and sums the synth's return into the track at Gain. A physical port opens the first time a device names it; the audio thread queues the messages without locks and a sender thread sends them within about a millisecond of their block, so they are timed to the block, not the sample (this port's timing; the standalone's own MIDI output stays sample-timed). Both report their Hardware Latency to delay compensation, so the rest of the Set waits for the hardware's return; the Hardware Latency controls are disabled while compensation is off. Peak indicators hold the loudest send and return until clicked. The standalone's main buses default to 8 in / 8 out so the audio settings offer the interface's extra channels; 1/2 carry the master and every pair is available to sends and returns. Plugin builds stay stereo. |
| Spectrum / Tuner | `app/src/AnalyzerDevice.h`, `app/src/TrackDevices.h` (`addAnalyzer`), `webui/devices/track-devices.js` (`analyzerControls`), `libs/zpwr-clip-engine/webui/grid/ableton-analysis.js` | **+ SPECTRUM** / **+ TUNER** in the PATCH tab's INSERTS put a measurement device in the track's device chain; the signal passes through unchanged and the chip opens the display inline. The device keeps the latest 32768 samples per channel at its place in the chain; the page reads a block of them at the refresh rate and analyses it. Spectrum: Block (1024 to 16384 samples), Channel (L, R, L+R), Refresh, Avg (blocks averaged in power), Graph as line or bins, Max (the accumulated maximum, reset by clicking the display or when the song restarts), Scale X linear, logarithmic or semitone, Range or Auto (in Range, dragging the dB legend on the display's left scrolls the amplitude vertically and zooms it horizontally; the rates are this port's), and a frequency / note / level readout under the pointer. The ⤢ button or a double-click moves the display into a large panel over the page (Live's main window) and back. Tuner: YIN pitch detection, Classic View with Target or Strobe mode and the tune-up / tune-down arrows, Histogram View of the last 10 seconds (drag up / down to scroll the pitches, left / right to zoom, and Auto to follow the incoming pitch; a drag turns Auto off. The directions are this port's, the manual gives none), Hertz or Cents, Reference 410 to 480 Hz, and sharps, flats or both spellings. The settings are saved with the Set. |
| Ableton Link | `app/src/LinkSession.h`, `libs/zpwr-clip-engine/webui/grid/ableton-link.js`, `libs/zpwr-clip-engine/webui/clip/clip-seq.js` (`setLink`, `linkPollOnce`) | **LINK** in the CLIP toolbar (also TOOLS › Link) joins the network Link session through Ableton's Link library, which ztranslator-core already links (rusty_link's `abl_link` C API). Joining alone seeds the session with the clip tempo; joining peers adopts theirs. While on, the page polls the session every 50 ms: the tempo field follows the session, the button shows the peer count, tempo edits and tap tempo broadcast, Start/Stop Sync shares play and stop, a start with peers waits for the next bar of the session, and the step clock slews each beat toward the session's bar phase. The clock is the page's step timer, not sample-accurate, and the native clip clock is bypassed. The Arrangement's tempo automation still plays while linked, each change sent to the session as this participant's tempo, until a peer changes the session tempo, which overrides it (Live 12 manual 37.1.2) until TOOLS › Re-Enable Automation; the count-in does not run with LINK on, as Live's recording count-in cannot be used with Link. TOOLS › Link Settings chooses what is shared besides the tempo (nothing, Start and Stop, or also the Arrangement position) and **Follow Only**, which takes the session's changes and sends none. The Arrangement position is the session's phase in a quantum longer than any song (`setSong`), moved by whole bars so peers that only follow the bar are not disturbed; it works between copies of this app set to it, and is not known to match Live 13's own Arrangement sync. |
| Tempo Follower | `app/src/AnalyzerDevice.h` (`SignalTap`), `app/src/PluginProcessor.h` (`setTempoFollower`), `libs/zpwr-clip-engine/webui/grid/tempo-follower.js`, `libs/zpwr-clip-engine/webui/clip/clip-seq.js` (`setFollow`) | **≋ FOLLOW** in the CLIP toolbar (also TOOLS › Tempo Follower) follows the tempo of the audio on an interface input pair, chosen in TOOLS › Tempo Follower input…. While it is on, the processor streams that pair into a ring and the page reads what arrived every 100 ms, builds an onset envelope, and once a second slews the tempo field toward the tempo the envelope implies; with LINK on the followed tempo goes to the Link session. The tempo field holds whole BPM, so the followed tempo is rounded. There is no External Sync to exclude (the daw does not receive MIDI clock). |
| Push 2 / Push 1 | `app/src/PushPort.h`, `include/zpc/PushMidi.h`, `libs/zpwr-clip-engine/webui/grid/push-session.js`, `libs/zpwr-clip-engine/webui/grid/ableton-push.js`, `libs/zpwr-clip-engine/webui/clip/clip-seq.js` (`setPush`) | TOOLS › **Push** opens the Push 2 Live port, or else Push 1's User port (`dawPushOpen` reports which); Live must not be holding it, since only one application can open a port. Session mode: pads launch the 8×8 window of clip slots (an empty slot's pad stops its track), scene buttons launch scenes, arrows / Page / Octave move the window, Stop Clip held with a pad or a button below the display stops that track, Shift + Stop Clip stops all, Play starts and stops the transport. Pads show stopped, queued (blinking) and playing (pulsing) clips; only changed LEDs are sent (`dawPushSend`, each message checked by `zpc::push::messageOk`), and Push input reaches the page as `push-midi` events. No MIDI clock is sent, so LED animations run at Push's own 120 bpm. The **Note** button plays the selected track from the 64 pads in key (Octave shifts it). In Note mode the touch strip bends the selected track's pitch (`dawTrackPitchBend`, sent to its instrument as a pitch-wheel message). **Mix** sets track volumes from the eight encoders; **Device** steps the selected track's device parameters, eight per bank, through `dawDeviceParams` / `dawSetDeviceParam` (a hosted plugin's parameters, set as its own editor would). The display is driven over its USB bulk endpoint (`app/src/PushDisplay.h`): libusb is loaded at run time, the page draws the track names and playing clips (or the Note mode key and octave) and sends each changed frame through `dawPushDisplay`, and the host repeats the last frame so the display does not blank. Without libusb the display stays dark and everything else works. Push 1 is matched by its macOS port name, "Ableton Push User Port", and switched to User mode on connect; its pads and buttons take Live's Push 1 colour indices (`push1Led`) and its four 68-character display lines are written by sysex (`push1DisplayLines`). Not yet tried against hardware. |
| Packs | `app/src/Packs.h`, `libs/zpwr-clip-engine/webui/clip/clip-seq.js` (`openPacksMenu`) | INST menu › **Packs…** installs a `.zpack`, saves every user track preset into a new one (name, creator), and lists or uninstalls installed packs. A `.zpack` is a zip holding `pack.json`, `TrackPresets/*.ztrk` and `Samples/*`: a preset that carries Simpler / Sampler zones has their sample files stored once each under `Samples/` (same-named files get " 2", " 3"), its paths rewritten to them, and loading the installed preset points the zones at the pack's copies. Installing unpacks only those entries, by legal file names, into `Packs/<name>/` beside the user's `TrackPresets/` and replaces an older install of the same pack. Installed presets list in the INST menu as `<pack>/<preset>` and load like the user's own; they are removed with the pack, not one by one. Packs carry track presets and their samples, not Sets. |
| Content browser | `app/src/LibraryBrowser.h`, `app/src/PluginEditor.cpp` (`browseQuery`, `browseAudition`), `libs/zpwr-clip-engine/webui/grid/browser-drawer.js` | The docked browser's backend. Places: the User Library (the app data folder's `ZpwrDaw`), the Current Project's folder (set when a project is opened or collected, `browseSetProject`), Music, Documents, Desktop, Live's Core Library (from the newest Live in /Applications) and Packs (`~/Music/Ableton/Factory Packs`; Live lists both under Places › Packs), scanned in the background (`browseRescan` repeats it). A new scan replaces a running one without waiting for it: the older walk stops at its next entry and its result is dropped, and the scan's thread holds only a shared inbox, so a folder that blocks in the kernel (an unreachable mount) can no longer freeze the app or its quit (hidden folders, app bundles and `node_modules` are skipped, up to 8 levels and 200000 items) into audio, MIDI, presets (Live Clips, grooves, Max devices and tunings among them) and projects (`.zdp` and Live Sets, `.als`). Each item also gets the Library labels Live 12's browser sorts it under (Sounds, Drums, Instruments, Audio Effects, MIDI Effects, Modulators, Max for Live, Plug-Ins, Clips, Samples, Grooves, Templates, Tunings), read from its kind, format and the folders on its path as Live's Core Library and User Library lay them out; a sample counts as Drums when its path names a drum (this port's rule) or when Live's tags say so. Inside a Live Pack or the Core Library each item also carries Live's own tags, read from the folder's `Ableton Folder Info` XMP file (`Group|Tag|Subtag`: Character, Drums, Sounds, Type, Devices, Genres, ...); a Sounds tag makes a preset a Sound, a Drums tag a Drums item, Devices|Modulator a Modulator. The scanned plug-ins list beside the files with their makers. The drawer's tabs, search (plain or regex), format and place facets and paging run over that index (`browseQuery` / `browseFacets`). Clicking an audio row auditions it: the file decodes off the audio thread and plays once into the main out (`browseAudition` / `browseAuditionStop`). Double-click: a project opens as the current Set (`dawOpenProject` with its path), a plug-in goes on the selected track's chain (`dawAddDevice`), a track preset loads onto the selected track, a sample becomes the selected instrument track's Simpler or an audio clip ready to place. Dragging a row onto the Arrangement or the Session does the same on the track under the pointer: a sample on an audio track is placed at the bar or slot where it fell, and a dropped Set merges its tracks in. Collections are Live's seven renamable colour labels (number keys 1-7 toggle the selected row's, 0 resets; kept in the page's storage). User tags: a right-click on a row adds or removes its tags, and the Tags section lists the items carrying every selected tag (kept in the page's storage too). The Filters section lists Live's tags by group with their counts (`tag_groups`); the selected ones narrow the list to items carrying all of them (`tags`). Files added, removed or renamed in the places show up by themselves: each scan notes the folders it walked and their modification times, and while the drawer is open the page asks every 3 s (`browseChanged`); a folder that moved or went starts a background rescan, and the drawer queries again once it is in (`LibraryBrowser::checkForChanges`). A file rewritten in place under the same name waits for the next rescan. |
| Collect All and Save | `app/src/CollectAll.h`, `libs/zpwr-clip-engine/webui/grid/ableton-browser.js` (`collectAllPlan`, `applyCollectRemap`), `libs/zpwr-clip-engine/webui/clip/clip-seq.js` (`collectAllAndSave`) | TOOLS › **Collect All and Save** asks where to save the `.zdp`; that file's folder is the project folder. A dialog then asks which locations to collect from, as Live's does, with each one's file count (all checked to start): Packs (every installed Live's Core Library and `~/Music/Ableton/Factory Packs`), the User Library (Live's and this app's), other Projects (a folder holding Live's `Ableton Project Info` or a `.zdp`) and elsewhere (`dawFileLocations`, `collect::locationOf`); files from an unchecked location stay referenced in place. Every chosen audio clip sample and Simpler / Sampler zone sample outside it is copied to `Samples/Imported/` (name clashes get " 2", " 3", …) and the saved project points at the copies, each part and zone keeping its original paths behind the copy as fallbacks. A `Samples/Imported` file of the same name holding a different sample blocks the save until the plan is made around it; a copy already identical is reused. Missing sources are reported and keep their old references. The host writes only the path the user chose and only copies into its `Samples/`. |
| Set backups | `app/src/SetBackup.h`, `app/src/PluginEditor.cpp` (`dawSaveProject`), `app/src/CollectAll.h` | Saving a project over an existing `.zdp` (the page's project save, or Collect All and Save) first copies the version on disk into the project folder's `Backup` folder as `<Set name> [YYYY-MM-DD HHMMSS].zdp`, as Live keeps its Backup folder; the ten newest backups of that Set stay and older ones go to the trash. A first save makes none. The Current Project place lists the Backup folder's Sets with the rest of the project. The timestamp's layout is this port's. |
| Undo History | `libs/zpwr-clip-engine/webui/grid/ableton-undo.js`, `libs/zpwr-clip-engine/webui/grid/undo-history.js` | TOOLS › **Undo History** (⌘⌥Z), as Live's: every step since the Set was opened, newest first, each named by what changed (Add track "Bass", Edit notes in "Riff", Change tempo to 128, ...). Clicking a step, or the arrow keys and Enter, restores the Set to it; the later steps are greyed out and can be reapplied. Opening a Set is the first step and cannot be undone; the history keeps 80 steps and is not saved with the Set. |
| Merging Sets | `libs/zpwr-clip-engine/webui/grid/ableton-merge.js` | **Import Tracks** in the browser drawer's right-click strip on a project (`.zdp` or Live Set) adds that Set's tracks, not its return tracks or master, after the current ones as one undoable step. Their clips, notes, Arrangement and Session placements, groups, devices (a Live Set's chains loaded as on opening), sampler zones and automation come with them; track and clip ids are made fresh, and the current Set keeps its tempo, locators and scenes. Live does this by dragging the Set from its browser. **Import Clips**, beside it, lists that Set's Session View clips by track and scene (Live offers them by unfolding the Set's tracks in its browser); the ticked ones go onto the selected track's next empty slots from the selected scene down, as one undoable step. That placement is this port's, as there is no drag and drop. TOOLS › **Export Selected Session Clips as Set…** saves the selected Session slots as a new Set (their tracks, clips and the tempo). |
| Locating missing files | `app/src/FileSearch.h`, `app/src/PluginEditor.cpp` (`dawFindFiles`), `libs/zpwr-clip-engine/webui/grid/ableton-files.js`, `libs/zpwr-clip-engine/webui/grid/file-manager.js` | TOOLS › **Manage Files: Missing Files…** lists the samples that did not load. Its Automatic Search (Go) looks through a chosen folder, the project folder and the libraries (this app's and Live's User Library, Factory Packs, Core Library) by file name, on a worker thread, as Live's File Manager does. One candidate repairs the reference, several offer a choice, none stays missing; **Locate…** picks the file by hand, or a sample dragged from the browser drawer onto a line takes its place (Live 12 manual 5.6.1; the dialog leaves the page usable for that). Apply moves the references as Collect All does and reloads the audio. **Manage Files: Unused Files…** lists the sample files in the current Project folder that none of its Sets (backups included) references, by folder, and moves the checked ones to the trash; **Manage Files: Unused Files in the User Library…** does the same for the User Library, where the samples its track presets play (an installed pack's relative to the pack) and its Sets count as used (`dawUserLibrary`, `packs::presetSampleRefs`). |
| Grooves, …Time commands, scenes | `libs/zpwr-clip-engine/webui/grid/ableton-groovepool.js`, `ableton-timeops.js`, `ableton-sessionops.js` (same folder) | **Groove Pool…**: a MIDI clip plays through the groove it names, with the pool's Base / Quantize / Timing / Random / Velocity and the Global Amount. A Live Set's Groove Pool and clip grooves import; Commit and Extract Groove work on the open clip. **Cut / Paste / Duplicate Time** act on every track over the loop brace, splitting clips at its edges and moving locators and automation with the time. In the Session: **Scene Tempo / Signature** (the tempo applies when the scene launches), **Insert Scene**, **Capture and Insert Scene**, **Nudge Backward / Forward**, and **Arrangement Record (Session)**, which writes the launched clips into the Arrangement at their song positions. |
| Linked-Track Editing | `libs/zpwr-clip-engine/webui/grid/linked-tracks.js`, `libs/zpwr-clip-engine/webui/clip/clip-seq.js` (`chooseLinkedTracks`, `mirrorGesture`) | A track header's **Link Tracks…** links it with tracks picked from a list (Add to its instance is Live's Ctrl / Cmd form); a Group Track's menu links its members; **Unlink Track** takes one out. Linked tracks show ⛓ before their names, and the links are saved with the project. Moving, resizing and slice-tool splitting a clip repeat on the linked tracks' clips that start on the same bar with the same length; Add Edit, Consolidate, audio crossfades and Arm follow the link (Live 12 manual 6.14). Selecting time across linked tracks and take-lane commands are not ported. |
| Multi-Clip Editing | `libs/zpwr-clip-engine/webui/grid/multi-clip.js`, `libs/zpwr-clip-engine/webui/clip/clip-seq.js` (`openedTogether`, `drawMultiClip`, `multiClipClick`) | Double-clicking a MIDI clip while other MIDI clips are selected (up to eight in the Session; up to eight tracks in the Arrangement) opens the MIDI Note Editor in Live's Focus Mode: the other clips' notes in gray, a loop bar per clip above the notes, and a click on a gray note or loop bar switches the clip being edited (Live 12 manual 10.8). N turns Focus Mode off: every selected clip's notes are then edited together, each in its clip's colour, from the first clip to the end of the last, and written back to their clips. Loop bars select with Ctrl / Cmd and Shift, a Session bar's markers drag the clip's loop, and Ctrl / Cmd+D duplicates the selected loops. |
| Template Sets | `app/src/PluginEditor.cpp` (`dawSaveTemplate`, `dawDefaultSet`), `libs/zpwr-clip-engine/webui/grid/ableton-templates.js` | TOOLS › **Save Live Set As Template…** writes the project to the User Library's `Templates/<name>.zdp`; **Save Live Set As Default Set** writes `Defaults/Default Set.zdp`; **New Live Set** opens the default Set, or an empty one with two MIDI and two audio tracks (this port's choice). A Set opened from a Templates or Defaults folder loads untitled, as Live loads a template as Untitled.als. |
| Simpler / Sampler | `libs/zpwr-clip-engine/webui/grid/ableton-sampler.js`, `libs/zpwr-clip-engine/webui/grid/sampler-view.js`, `libs/zpwr-clip-engine/webui/clip/clip-seq.js` (`openSimpler`, `openSamplerMenu`, `openSamplerView`), `app/src/PluginProcessor.cpp` (`setTrackSampler`) | INST › **Simpler…** loads one sample across the keyboard (root C3); INST › **Sampler…** lists the track's zones, adds samples one key each, and replaces or removes a zone. A device view under the clip editor shows the sample's waveform with the zone's Start, End and Loop markers to drag, and its key and velocity ranges, root, transpose, gain (dB), Vel→Vol, attack / release, One-Shot and Loop. The host decodes the samples and plays the zones from the track's notes. The zones are saved on the track in the project (and an imported Set's Simpler / Sampler zones with it). INST › **Simpler (Slicing)…** slices a sample by Transient, Beat or Region onto keys from C1; Mono and Thru playback use a choke group the host honours (a new slice fades the last over 5 ms), and the clip load info's `sr` places slices in the sample's own frames. In the device view each slice's marker drags against its neighbours, a double-click on the waveform adds a slice and one on a slice marker removes it (Manual slicing), re-keyed from C1. The device view's Filter (Lowpass, Highpass, Bandpass, Notch, Morph; 12 or 24 dB; a TPT state-variable filter per voice, `include/zpc/AudioClip.h` `SamplerToneState`) and LFO (six shapes, one per voice, to pitch, cutoff, volume and pan; Hz or synced to the song tempo at 1/64 to 8 bars a cycle, Attack, Offset and Retrig, which restarts it with each note, else it runs free on the player's clock) play in the host voices. The amp envelope has Decay and Sustain after the Attack, and the filter has its own ADSR envelope (Amount in semitones, ±72). The Morph type sweeps low-pass, band-pass, high-pass, notch and back to low-pass across its position, a quarter each, crossfaded between neighbours (the spacing is this port's). Sampler zones have Sample Select ranges (0-127): a zone sounds only while the device's Sample Selector lies in its range, checked at note-on, so a playing note keeps its sample. Each range can fade its zone in and out over its first and last keys, velocities or selector values (zone fades, volume at note-on: `ZoneFade.h`; a Set's `CrossfadeMin` / `CrossfadeMax`). Pitch bend bends a track's sounding and new notes by up to the device's Pitch Bend Range (0-24 semitones, 5 to start as Live's factory presets save it; imported from a Set). Simpler has Warp (the device view's Warp switch, Warp as… beats, ÷2 / ×2; a Set's Simpler warp markers import): a warped zone plays at the song tempo whichever key plays it, in grains at the key's pitch whose starts follow the tempo the page sends (`dawSetSongTempo`) through the warp markers (`include/zpc/AudioClip.h` `nextGrainStart`); every warp mode plays as those grains, and a held loop repeats in beats. Sampler's MIDI tab is in the device view's MIDI section: Key, Velocity, Aftertouch, Modulation Wheel, Foot Controller (CC 4) and Pitch Bend each route to two destinations (Volume, Pan, Pitch, Filter Freq, Sample Start, Loop Length) by an amount of -100..100; Key and Velocity apply at the note-on, the controllers move sounding voices (`include/zpc/AudioClip.h` `SamplerMod`, `controllerRT`). The manual lists neither the destinations nor the scales, so both are this port's, and a Set's MIDI tab routes are reported, not converted; Release Velocity is not a source. The Modulation tab is in the MOD section: LFO 2 and LFO 3 (shape, Hz or synced, Attack, Offset, Retrig) and the Aux envelope (ADSR), each routed by A and B to Volume, Pan, Pitch or Filter Freq at the MIDI tab's scales (`SamplerModLfo`, `SamplerAuxEnv`); the manual names none of its destinations. LFOs 2 and 3 have the Phase and Spin stereo modes (the right channel's cycle offset by 0-360 degrees, or run up to 50% faster; per-channel volume, pan and filter cutoff in the voice, pitch from the left), and the Aux envelope the Loop, Beat, Sync and Trigger loop modes with Time and Repeat (`SamplerToneState` keeps each voice's envelope cycle). An imported Set's Simpler / Sampler sample select ranges and Selector, filter (type including Morph and its position, slope, cutoff, resonance, envelope) and amp decay / sustain are read; the LFO is listed in the import report, not converted. Round Robin (`app/src/RoundRobin.h`) plays one of the zones a note reaches, the next each time: Forward, Backward, Other or Random, with a Reset Interval; a Live Set's setting imports. |
| Live Devices | `libs/zpwr-clip-engine/webui/devices/devices.js` (`appendDevicePatch`), `libs/zpwr-clip-engine/webui/clip/clip-seq.js` (`openLiveDevices`), `app/src/PluginEditor.cpp` (`dawSetTrackInstrument`) | INST › **Live Devices…** lists the built-in device library's entries that fit the selected track. An instrument becomes the track's built-in voice, which plays the track's notes, pitch bend (2 semitones unless an imported Live synth sets its range), mod wheel and pressure, with its transpose and Poly / Mono / Legato voice mode (`app/src/InstrumentMidi.h`); an audio effect is added after the track's stereo graph and a MIDI effect after its note graph, fed by the graph's output, as Live adds a device at the end of a chain. The browser drawer lists the same devices under the Instruments, Audio Effects and MIDI Effects Library labels; a double-click adds one the same way. Each device is a graph of this port's blocks with a factory preset, not Live's DSP. |
| Stem Separation / Convert to MIDI | `include/zpc/StemSplit.h`, `app/src/PluginEditor.cpp` (`dawSeparateStems`, `clipSamplesResource`), `libs/zpwr-clip-engine/webui/grid/ableton-stems.js`, `libs/zpwr-clip-engine/webui/grid/stems-dialog.js`, `libs/zpwr-clip-engine/webui/grid/ableton-convert.js` | An audio track's menu has **Separate Stems to New Audio Tracks**. Its dialog chooses which of Vocals, Drums, Bass and Others to make and whether to Merge to Single Track (two or three stems only, as in Live). The host writes those stems' WAVs, or one WAV of their sum (`mixStems`). One stem goes on a single track, merged stems on one track in the source track's colour, otherwise each stem on its own audio track in a new group below, placed where the clip sits; the source instances are muted. **Separate Stems for Time Selection** takes the arrangement's loop brace as the selection (the arrangement selects whole clips, not time), splits the clip at its edges and separates only that part. The browser drawer's right-click strip on an audio file has Separate Stems as well: the file's stems land at the playhead on new tracks. The split is signal processing, not Live's neural model: a harmonic / percussive split by median filtering, the low harmonic share as Bass, the centred harmonic voice band as Vocals, the rest as Others, so the stems always sum to the mix; dense mixes separate far less cleanly. **Convert Melody / Harmony / Drums to New MIDI Track** reads the clip's sample from the host (mono, 22050 Hz), detects the notes and puts them in a MIDI clip on a new track, timed at the project tempo from the sample's start. |
| Out-of-process plugin scan | `libs/zpwr-patch-core/include/zpc/PluginScanWorker.h`, `app/src/PluginScannerMain.cpp` | The startup plugin scan probes each VST3 in the `ZpwrPluginScanner` worker shipped in every bundle's `Contents/MacOS`; a plugin that crashes it or hangs past 60 s is blacklisted while the DAW keeps running. Audio Units are listed from the component registry without being opened. `ZpwrPluginScanner --probe VST3 <file>` diagnoses one plugin. |
| C ABI (FFI) | `include/zpc/capi/clip_engine.h`, `src/capi/clip_engine.cpp` | `extern "C"` surface over `ClipEngine` so Rust hosts drive the same engine the JUCE plugins drive. |
| Rust bindings | `bindings/rust/` | `zpwr-clip-engine-sys` (raw decls, compiles the C ABI via `cc`) + `zpwr-clip-engine` (safe wrapper). |
| Note-stream module pack | `include/zpc/midi/`, `src/midi/` | Chord / Arp / Scale / Euclidean / Game-of-Life / Brian-Brain / Langton + the chord & scale engines, all as `ModuleInfoT<NoteStream>` modules. The MIDI counterpart to the header-only audio pack. |
| Native sequencer glue | `include/zpc/ClipSeq.h` | The `clipSeq*` host contract (`ClipSeqHooks`) + a templated helper that registers the matching native functions on a JUCE `WebBrowserComponent` options builder. |
| CLIP web UI (legacy) | `libs/zpwr-clip-engine/webui/clip/` | The original DOM piano-roll as an ES module (`clip.js` exporting `initClip`). Stays live until consumers cut over to the grid engine (notes domain). |

## GUI Automation Bus (drive the DAW from a stryke script)

The DAW is scriptable **semantically** — by named, typed verbs, not by pixel or keystroke
synthesis. It hosts the same [GUI Automation Bus](https://github.com/MenkeTechnologies/MenkeTechnologiesMeta/blob/main/docs/GUI_AUTOMATION_BUS.md)
the rest of the suite exposes, so one script drives the DAW and the other apps together:

```stryke
use App
val $daw = App::open("zpwr-daw")           # dials $TMPDIR/zgui/zpwr-daw.sock

val %report = %{ $daw->call("project.import", %{ text => $als, path => $file }) }   # an Ableton Live Set: samples resolve beside $file
$daw->call("transport.play", %{ bar => 64 })      # play from bar 64
val %levels = %{ $daw->call("mixer.meters") }      # dB per track, master peak + LUFS
$daw->call("track.add", %{ type => "audio" })
$daw->call("clip.video.gaussblur")                  # any clip-editor command, by id
val %verdict = %{ $daw->call("session.proof") }     # the whole-session verification gate
val %lean = %{ $daw->call("session.optimize", %{ project => $zdp }) }   # strip what renders nothing
val %why = %{ $daw->call("session.bisect", %{ a => $yesterday, b => $zdp }) }   # which edits were audible
$daw->on("transportChanged", fn ($t) { p "playing: ${ $t->{playing} }" })
```

| Piece | Path | Role |
| --- | --- | --- |
| Socket host | `app/src/DawBus.h` | The C++ port of the Rust `zgui-bridge` transport: one Unix socket per running app at `$XDG_RUNTIME_DIR/zgui/<app>.sock` (Linux) or `$TMPDIR/zgui/<app>.sock` (macOS), mode 0600, never a network listener. Same newline-delimited JSON frames (`call` / `get` / `verbs` / `sub` → `reply` / `event`), same request/reply correlation, so a client cannot tell a JUCE host from a Tauri one. JUCE-free by construction — POSIX sockets and `<thread>` only — which is what lets the whole protocol be exercised headlessly by `tests/daw_bus_test.cpp` instead of only by launching a plugin host. A connection thread blocks on the webview's answer with a bounded timeout, so a torn-down editor returns an error rather than stranding the client. |
| Editor wiring | `app/src/PluginEditor.cpp` | Opens the endpoint when the editor exists (the surface it dispatches into *is* the WebView), closes it first on teardown. A request is marshalled to the message thread and run through `WebBrowserComponent::evaluateJavascript`; the eval's synchronous return says only whether the dispatcher was installed — the value itself comes back asynchronously through the `zguiBusReply` native function, because a verb may be `async`. Binding can legitimately fail (a second plugin instance, a second editor), and that is not an error worth showing anyone: the DAW is fully usable without automation. |
| Webview surface | `webui/bus/daw-bus.js` | The DAW's typed verbs / state / events, plus the JUCE `invoke` adapter. Nothing is reimplemented: the registry (`ZGui.automation`) and the dispatch shim (`ZGui.automationHost`) are the **shared zgui-core modules the Tauri apps use**, and the shim already took an injected `invoke`, so a JUCE host is a parameter rather than a fork. The two classic scripts are injected by basename from here rather than `<script src>`'d, because the shell `index.html` is shared with zpwr-synth / zpwr-fx / zpwr-midi-fx, which have no bus. |
| Vocabulary mirror | `webui/bus/daw-bus.js` | Wraps `ZGui.palette.setCommands()` — the one call through which the whole app publishes its vocabulary — so **every ⌘K row is also a bus verb**, the clip editor's bulk catalog included. A wrapper rather than a snapshot, so a republish (a tab revealing itself, the catalog growing) lands on the bus too. This is how the clip catalog reaches `ZGui.automation` despite `publishCommandBus()` having already run: its verbs close over editor-private wiring, so re-calling it would register verbs bound to an empty context — worse than none. |

**Reversibility is declared, not guessed.** Every verb carries a `rev` class so a stryke
transaction can refuse or compensate instead of stranding a chain half-applied at abort:
`pure` (computes only), `inverse:<verb>` (undone by naming the compensating verb — e.g.
`transport.play` declares `inverse:transport.stop`), or `irreversible` (writes with no
declared undo). This extends the clip engine's own `pure`/`irreversible` vocabulary
(`clip/clip-command-palette.js` `commandRev`) with the `inverse` case.

**Degrading is explicit.** No native reply channel in a build means the surface registers
*nothing* rather than advertising verbs nobody can reach; Windows has no ported transport
(the Rust host reaches it through a named pipe, which has no C++ standard-library
equivalent) and says so rather than pretending.

Covered by `tests/daw_bus_test.cpp` (real socket, real frames — framing, correlation,
subscription fan-out and pruning, the timeout path, and the endpoint-address convention
the Rust client independently resolves) and `test/daw-bus.test.js` (the surface, the
`invoke` mapping, and the vocabulary mirror, driven against the real shared
`automation.js` / `automation-host.js`).

## Session optimizer (a compiler pass over the arrangement)

`webui/audit/session-optimizer.js` treats a saved project as a **program** and runs the two
classic compiler passes over it — **dead-code elimination** and **common-subexpression
elimination** — then hands back the smallest project that is *proved* to render what the
input rendered. Every other analyzer in this stack is a read-only linter that grades a
session (PATCH AUDIT, MOD REACH, SUM MAP, NOTE SAFETY, VIDEO PROOF, composed by SESSION
PROOF); this is the first one that **transforms** the project, which is why it carries a
proof instead of a verdict.

**The equivalence relation is named, and the optimizer is checked against it.**
`flattenSession(project)` is the semantics: a DOM-free port of the flattener the editor
actually plays (`buildEvents` / `emitInst`, `clip-seq.js`), canonicalised to the audible
render — every note event, every audio voice trigger whose gain is non-zero, every video
placement as a bar span. Two projects are render-equivalent iff those canonical forms are
identical, and `optimizeSession` re-proves that on its own output before returning it: if a
rule is wrong, it hands back the input untouched rather than a project it cannot prove.
A placement's contribution is likewise decided by running that same emitter against that
placement alone — **the reason codes explain a verdict, they never produce one**, so an
audit answer and the render cannot drift apart.

| Verb | Question it answers |
| --- | --- |
| `session.audit` | Which placements, clips and lanes contribute to the render, and why the rest do not (`instance-muted`, `empty-pattern`, `clip-missing`, `audio-gain-zero`, `unplaced-clip`, `no-live-placement`). |
| `session.optimize` | The smallest render-equivalent project, plus every removal and clip merge it made, plus the proof. |
| `session.impact` | What deleting a track / placement / clip would actually change — the exact events lost and the step span they occupied. The inverse of the audit: not "is it dead" but "how much of the mix is this responsible for". |
| `session.equivalent` | Do two projects render identically? (Digest first, then event-by-event with the first difference named.) |

All four are pure functions of a project document, so — like `project.verifyProof` — they
take the project as an argument and need no mounted editor: a script can audit or strip a
`.zdp` the DAW has never opened.

**Where it refuses is the interesting part.** An over-eager pass here silently changes a
mix, so each one is guarded and each guard is pinned by a test that fails if the guard is
removed:

- a dead placement that **defines a clip's bar length** is retained, because the clip's
  length is the max over its placements and a slipped note wraps modulo that length —
  dropping it would move notes on the placements that survive;
- clips with identical patterns are merged **only** when bar length, link group and
  per-clip MIDI effects match too; audio and video clips are never merged, because their
  payload (path, fades, grade, keyframes) is not modelled here;
- a **video** placement is never stripped, muted or not: the picture render is host-side.

**It also reports two semantics that surprise everyone rather than acting on them.** Track
volume 0 does *not* silence MIDI — `emitInst` floors the scaled velocity at 1, so a vol-0
track still plays every note at velocity 1, while a vol-0 *audio* clip is genuinely silent;
that asymmetry ships as a `vol-zero-midi-still-audible` warning. And mute/solo are live
state, not project state: only the per-placement `muted` flag survives a save.

**Prior art, and what is not claimed.** "Find things the project does not use" is old and
shipped everywhere: Reaper's `File > Clean current project directory` lists media files not
referenced by the project, Ableton's File Manager lists **Unused Files** in a Live Set, Pro
Tools' `Select > Unused` + `Clear` empties the clip list of clips not on the timeline. All
three are *asset* cleanup — files or list entries nothing points at — and this module's
`unplaced-clip` reason is exactly that case, labelled as such. Nothing here claims DCE, CSE,
program slicing or graph reachability as inventions either; they are decades old in
compilers. What is not prior art is the combination: contribution analysis of elements that
**are** on the timeline, a named audible-render equivalence relation, a transformation
checked against it, and an impact slice — over an arrangement, a block graph and clip
content that are queryable data rather than an opaque session file.

Pinned by `test/session-optimizer.test.js` — the port is asserted against hand-computed
event lists rather than against itself, each refusal has its own test, and the last one
closes the loop through the clip engine's own SMF encoder, so "renders the same" is checked
as **bytes**. The bus surface is covered in `test/daw-bus.test.js`.

## Session bisect (which of your edits changed what you hear)

`webui/audit/session-bisect.js` points the same relation at a **change**. Give it two saved
projects — yesterday's file and today's, or two adjacent undo snapshots — and it decomposes
the difference into atomic, independently-applicable edits and answers, per edit, whether
the render moved:

| Verb | Question it answers |
| --- | --- |
| `session.diff` | What changed in the render: the exact events added and removed, per channel, each with the bar it lands in **under its own side's grid** (a meter or division change moves the grid, so reporting both sides against one would lie). |
| `session.editScript` | The atomic edits between two projects, one per document location (`transport:divIdx`, `markers@8`, `track:t1:vol`, `clip:c1:gain`, `pattern:c1`, `cell:t1@4`). |
| `session.bisect` | Every edit with its class, the render diff, and the minimal set of edits that reproduces the change. |
| `session.history` | The same over a whole version series — the editor's undo stack is exactly that, up to 80 serialized projects — so "which of the last 80 states actually changed the mix?" is one call. |

**Three classes, and the third is the point.** An edit is `audible` when a probe fires,
`render-neutral` when the render is provably identical with and without it, and
`unmodelled` when it touches a field the flattener never reads. An audio clip's `path` is
the whole sound and none of the relation; a track's `eq`, the transport `bpm` and video
grading are the same. Those are reported as unmodelled with a note saying where the effect
actually lives — **never as neutral**, because a silence is not a proof. The modelled
surface is declared as a manifest with a citation per entry, and the test walks it and
constructs a project pair that moves the digest through each field, so an entry nothing can
falsify would fail the suite.

**Two probes, because one is not enough.** *Solo* applies just this edit; *necessary*
applies everything except it. A new clip pattern and the placement that plays it are each
silent alone and load-bearing together — the solo probe on its own would call both
harmless. An edit declared outside the modelled surface that a probe fires on anyway is
reported as a `manifestViolation`: a bug in the analyzer, not a verdict.

**Prior art, and what is not claimed.** Undo history is universal and is not this: the
Ableton Live 12 manual describes it as "lists all the actions taken since opening a Set and
lets you revert or reapply them up to a specific point", and notes that "the Undo History is
not saved with a Set once it is closed and is refreshed each time the Set is opened" — a
list of action *labels* within one session, with no comparison of two Sets and no statement
about which actions were audible. Reducing a change set to a 1-minimal subset by asking an
oracle is **delta debugging** — `ddmin`, "Reduce `inp` to a 1-minimal failing subset",
attributed to Zeller et al, 2002 (DOI 10.1109/32.988498) — and is not claimed here; the
greedy pass in `minimalCause` reaches the same 1-minimality property without ddmin's
partition schedule. Checking a transformation by comparing denotations is translation
validation, also decades old. And proving two mixes identical by cancelling one against the
other is the engineer's **null test**, which needs two finished renders; this needs none,
runs on the document, and attributes the difference to individual edits.

Pinned by `test/session-bisect.test.js`: hand-computed renders, the refusal cases (an audio
`path` change must never come back neutral), the manifest walk, and 1-minimality re-checked
by removing each kept edit rather than trusting the return value.

## Arranger & clip-engine internals

The transport core is `zpc::ClipEngine` (`include/zpc/ClipEngine.h`) — JUCE-free, a
single header the C ABI compiles. It holds the pattern (`[{s,l,n,len,v}]`) and the
transport, and advances a **swung step clock** whose timing is ported verbatim from
the `clip.js` fallback sequencer so native and JS playback match to the sample:

- **step duration** = `60 / bpm / perBeat` seconds (the grid note division);
- **swing** delays the off-beat half of the swing timebase and shortens the return
  so the cycle length stays constant (`stepDur(i)` = the gap *after* step `i`);
- **note length** is held in steps — a note at step `s` length `L` fires its
  note-off at the top of step `s+L`, matching the editor's held-note countdown.

`advance(seconds)` accumulates dt and fires every step boundary it crosses (with a
runaway-dt guard), queuing `ClipEvent` note-on/off records; a host without an audio
callback pulls them with `pollEvents(out, max)` (the Tauri timer path), while a JUCE
host sequences inside `processBlock`. `renderMidi(repeats)` reuses the pattern +
transport to emit a Type-0 SMF. `setPatternJson()` is a tolerant scanner for the
fixed clip shape (any key order, integer or float); a fractional `.als`-import start
rounds to the nearest step here (the native clock has no sub-step slot — the JS
clock plays it exactly from the `bl` beat-length field).

**Native host contract.** `zpc::ClipSeqHooks` (`include/zpc/ClipSeq.h`) is four
`std::function`s — `pattern` / `transport` / `play` / `step` — and
`registerClipSeqFns()` appends the matching `clipSeq*` native functions onto a JUCE
`WebBrowserComponent` options builder (templated so the header needs only
`juce_core`). `hooks.wired()` drives the page's `hasClipSeq`; a null `play` means no
native sequencer and the page falls back to its JS clock. The audio-thread clock is
immune to the timer throttling browsers impose on minimised/hidden windows — the
"minimise-proof" playback the intro names.

**Audio-clip layer** (`include/zpc/AudioClip.h`, `ClipAudio.h`) — the audio half:
`zpc::AudioClipPlayer` decodes files into clips and streams them as voices inside
`processBlock`, with per-trigger gain, linear + equal-power fades, `rate` repitch
(linear-interp resample), pitch-preserving **WSOLA** time-stretch (cached per
`(handle, ratio)`), ProTools **slip**, and Ableton **warp markers**. `trigger()`
runs on the message thread (any WSOLA pre-render happens there); `process()` runs on
the audio thread; the handoff is a lock-free `juce::AbstractFifo`, and the clip
vector is grow-only so a sounding voice's `shared_ptr` never frees on the audio
thread. The DSP math underneath is factored into JUCE-free primitives
(`include/zpc/AudioDsp.h`): `slipStartSample`, equal-power `crossfadeGains`
(cos/sin), the invertible piecewise-linear `WarpMap` (arrangement ↔ source time),
`wsolaStretch`, `textureStretch`, the `phaseVocoder` (with formant preservation) behind the Warp Modes, and the `CompLane` take-selection model. **Honest status:** those
primitives are headless-verified (`tests/audio_dsp_test.cpp`,
`tests/audio_clip_render_test.cpp` — real WAV decode → trigger → process with
Goertzel/timing assertions), but *subjective audible quality* stays a **GAP** until
the synth's `processBlock` is built and a human hears it. Takes are
recorded from the interface input (see Live input recording above); warp **capture**
(auto-warping a recording) stays a gap.

## Dependencies

zpwr-daw is a **host of `zpwr-patch-core`**, not a peer library. The signal-agnostic
graph core (`ModuleRegistryT` / `RuntimeGraphT` / `SignalTraits` / `PatchEngineT`)
from [zpwr-patch-core](https://github.com/MenkeTechnologies/zpwr-patch-core) is
vendored as a submodule under `libs/zpwr-patch-core`, and this repo instantiates it
three ways over three signal types: `NoteStream` (the generative MIDI pack), a
mono `float` graph, and `StereoGraph` = `PatchEngineT<StereoSample>` (the per-track
audio). One core, three domains.

The composition below zpwr-daw:

- **`zpwr-patch-core`** — the graph engine + mod matrix + the shared WebEditor and
  patch-panel UI. It in turn vendors:
  - **`zdsp-core`** (`libs/zdsp-core` inside patch-core) — the mono DSP
    blocks + presets that the audio graph and the built-in device library load;
  - **`zgui-core`** (`webui/lib/zgui-core` inside patch-core) — the web UI toolkit
    the grid, patch panel and (planned) device panels render with.
- **`juce_core`** — the only dependency beyond the patch-core stack for the headless
  build; the audio-clip and native-sequencer glue additionally pull
  `juce_audio_basics` / `juce_audio_formats` / `juce_gui_extra` in a JUCE host.

The Rust/C-ABI path (`ClipEngine` + `MidiFile`) needs none of the above — it
compiles the JUCE-free `clip_engine.cpp` directly with `cc`.

```sh
git clone --recurse-submodules https://github.com/MenkeTechnologies/zpwr-daw.git
```

## Build (standalone test)

Point `ZPC_JUCE_DIR` at a JUCE checkout. Standalone builds compile the two graph-core
translation units from the submodule directly, so no separate `zpwr_patch_core` lib is
required; when embedded in a host that already defines `zpwr_patch_core`, this links that
target instead.

```sh
cmake -S . -B build -DZPC_JUCE_DIR=/path/to/JUCE
cmake --build build --target MidiModulesTest
./build/MidiModulesTest_artefacts/*/MidiModulesTest
```

### Reference docs & manual PDF

`docs/reference.html` is the full block reference, generated from the live module registry (the same catalog the UI shows) so it never drifts from the build. `docs/reference.pdf` is the same content paginated for print, built from that HTML.

```sh
# regenerate docs/reference.html from the registry
cmake --build build --target gen_reference
build/gen_reference_artefacts/<config>/gen_reference docs/reference.html
# rebuild docs/reference.pdf (needs pandoc + xelatex) — also refreshes the HTML
scripts/reference_pdf.sh
```

`scripts/reference_pdf.sh` builds the dark screen edition by default. `PRINT=1` builds the print edition instead — the same content re-themed to a white page with a grayscale ramp (KDP bills a `\pagecolor` page at the premium-colour rate) and a 0.9in margin, written to `docs/reference-print.tex` / `docs/reference-print.pdf`; the screen PDF is left untouched. `scripts/print_cover.sh` then wraps that interior in a KDP full-wrap paperback cover (back · spine · front as one 300 DPI sRGB JPEG). The spine width is measured from the interior's page count, so the cover must be rebuilt whenever the interior is:

```sh
PRINT=1 scripts/reference_pdf.sh   # → docs/reference-print.pdf (+ .tex)
scripts/print_cover.sh             # → docs/cover-print.jpg (needs ImageMagick 7 + poppler)
```

`print_cover.sh` reads `INTERIOR` / `OUT` / `EDITION` from the environment if you want to point it at a different interior or output path.

## Embedding in a host

CMake — add this repo as a submodule and link the alias. If the host already adds
`zpwr-patch-core`, add it **before** this so the core lib is reused rather than recompiled:

```cmake
add_subdirectory(libs/zpwr-patch-core)   # the host's own core submodule (optional)
add_subdirectory(libs/zpwr-clip-engine)
target_link_libraries(MyPlugin PRIVATE zpwr::clip_engine)
```

Native sequencer — wire the audio-thread clock and register the JS bridge:

```cpp
#include <zpc/ClipSeq.h>

zpc::ClipSeqHooks clip;
clip.pattern   = [this] (const juce::String& json) { /* parse + stage pattern */ };
clip.transport = [this] (int steps, double bpm, double perBeat, float swing,
                         int swingUnit, bool loop, bool perLayer, int target) { /* … */ };
clip.play      = [this] (bool on) { /* start / stop the processBlock step clock */ };
clip.step      = [this] { return currentStep; };

rootObject->setProperty ("hasClipSeq", clip.wired());        // advertise availability to the page
options = zpc::registerClipSeqFns (std::move (options), clip, pfx);
```

Web UI — load the styles and module, then wire it with the host's helpers:

```js
import { initClip } from "./clip/clip.js";
const clip = initClip({ el, nf, getCAT, getActiveLayer });
clip.buildClip();                       // (re)render the roll, e.g. on tab switch
// keyboard handlers call clip.clipManualKey(true|false); transport calls clip.clipStop()
```

Open `libs/zpwr-clip-engine/webui/clip/demo.html` in a browser to see the legacy roll render against stub host deps.

## Generalized grid engine (`libs/zpwr-clip-engine/webui/grid/`)

One renderer + one interaction model + one value model, bound to a `domain`.
The domain supplies everything that differs (lanes, time-axis cells, value type,
which gestures apply, serialize shape); the engine supplies everything shared
(render loop, hit-test, all gestures, popover bulk-edit, persistence). The merge
detail that matters: `value.type` selects the edit-drag axis — `'length'` →
horizontal right-edge note resize (notes), `'unit'` → vertical top-band value
height (automation), `'bool'` → click toggle (triggers).

```js
import { createGrid } from "./grid/index.js";
import { createNotesDomain } from "./grid/domains/notes.js";
import { createJuceBridge } from "./grid/transport/juce-bridge.js";

const { nf } = createJuceBridge({ prefix: uiPrefix });   // or createTauriBridge()
const grid = createGrid({
    canvas: document.getElementById("clip-grid"),
    domain: createNotesDomain({ getSteps, getPerBeat, layer: 0 }),
    store: localStorage,
    storageKey: "zfx_clip_notes_L0",
    onChange: (model) => nf("clipSeqPattern")(JSON.stringify(model.serialize())),
});
grid.setPlayhead(currentStep);   // drive the playhead column from the transport
```

Domains: `createNotesDomain` (piano-roll, serializes to the `[{s,l,n,len,v}]`
ClipSeq shape), `createAutomationDomain` (ALS lanes, serializes to the Rust
`{param:{bar:value}}` shape, resizable sections), `createTriggersDomain`
(cells carry a ztranslator `{ source, rules }` program, verified before it arms).

Pure-logic tests (model, domains, layout/hit math) run headless:

```sh
node --test libs/zpwr-clip-engine/webui/grid/tests/grid.test.mjs
```

## Projects & banks (BROWSE)

A **project** is the whole editable DAW state — every clip's piano-roll pattern,
the arrangement (tracks × bars of clip instances), sections, loops, markers, and
transport — serialized by `libs/zpwr-clip-engine/webui/grid/project.js`
(`serializeProject` / `deserializeProject`) and saved as a **`.zdp`** file. A
**bank** is a named collection of projects (`serializeBank` /
`deserializeBank`), saved as a **`.zpb`** file, so a live set or song folder
travels as one file. Banks hold already-serialized projects, so a bank
round-trips unchanged; entries whose payload isn't a valid project are dropped on
(de)serialization.

`.zdp` / `.zpb` are **gzip-compressed JSON** — JSON compresses ~5-10×, so the
files are deflated (same codec as the C++ preset store, `zpc::jsonfile`). The
WebView compresses via `CompressionStream('gzip')` (raw bytes if unavailable),
and reads auto-detect the gzip magic (`0x1f 0x8b`) so plain/legacy JSON still
loads.

**Importing an Ableton Live Set (`.als`).** The project loader also accepts
`.als` — `.als` is gzip XML, so the same reader decompresses it, sees the
`<Ableton>` root, and routes it through `libs/zpwr-clip-engine/webui/grid/als-import.js`
(`alsToProject`) instead of the JSON path. It brings in tracks, return tracks and
the master (as tracks, routed natively: groups, sends pre/post, master bus), each
strip's fader, device chains (VST3 / AU plugins with their Live settings, racks,
Simpler / Sampler / Impulse / Drum Rack pads as native sampler zones (Impulse's linked slots 7 and 8
choking each other, and each slot's Filter, Saturator, Pan, Stretch and velocity / random modulation
played by the host), Live's synth instruments as the track's built-in voice (the
device library's stand-in with its factory preset; Drift's, Wavetable's and Meld's amp envelope and filter, Analog's
oscillator 1 Shape, the transpose and pitch bend range each synth stores in semitones, and Wavetable's, Meld's and Drift's
Poly / Mono switch converted), the built-in effects
that have a converter), MIDI clips with loops unrolled (each
track's notes reach only that track's instruments), audio clips that play (samples
found beside the set, warped clips rendered at the set's tempo, loops, transpose,
gain, fades), tempo and meter changes, the Session view and locators. Clips that
share a bar on one track merge into one clip on that track (MIDI notes, or audio
parts each with its own sample), because the arranger places one clip per
whole-bar cell. Automation envelopes, clip envelopes and grooves are not converted
yet; the `importReport` bus state lists every device that was not. Open it with the CLIP toolbar's **⤒ OPEN** button (a native
chooser, so the set's samples resolve relative to it); the import report lists
any sample that was not found. Full rules: `libs/zpwr-clip-engine/README.md`.
Notes keep their exact time: a fractional start is encoded in the grid-step key
and the exact length in a `bl` (beats) field, so an imported groove is not
quantized to the 16th grid.

The `⛁ BANKS` button on the CLIP toolbar opens the browser
(`libs/zpwr-clip-engine/webui/clip/clip-bank.js`, `createBankBrowser`): a two-column overlay
(BANKS | PROJECTS) that lists banks and their projects, snapshots the open
project into a bank (`+ SAVE CURRENT`), loads a project on click, overwrites
(`⟳`) / renames (double-click) / deletes entries, and imports/exports banks
(`.zpb`) and single projects (`.zdp`). Banks persist in `localStorage`
(`zfx_clip_banks`) between sessions; file save/load uses the host's native
chooser inside JUCE and a browser download/upload otherwise. No host markup is
required — the modal is built on demand, so it works against the shared
patch-core shell unchanged.

```js
import { serializeBank, deserializeBank } from "./grid/project.js";
const bank = serializeBank({ name: 'Live Set', projects: [{ name: 'Opener', project }] });
const back = deserializeBank(JSON.parse(text));   // null if not a zpwr-clip-bank
```

```sh
node --test libs/zpwr-clip-engine/webui/grid/tests/bank.test.mjs
```

## C ABI + Rust bindings (for Rust hosts)

The pure C++ `ClipEngine` advances a swung step clock and queues note on/off
events; the C ABI (`include/zpc/capi/clip_engine.h`) exposes it to Rust so
Audio-Haxor / ztranslator drive the same engine the JUCE plugins drive. The
`-sys` crate compiles the JUCE-free `clip_engine.cpp` directly with `cc` — no
CMake or JUCE needed for the Rust path.

```rust
use zpwr_clip_engine::ClipEngine;
let mut e = ClipEngine::new();
e.set_pattern(r#"[{"s":0,"l":0,"n":60,"len":2,"v":100}]"#);
e.set_transport(4, 120.0, 4.0, 0.0, 1, /*loop*/ true, /*per_layer*/ false, /*target*/ 0);
e.play(true);
e.advance(0.125);                       // one step at 120 bpm / 1/16
for ev in e.poll_events() { /* route note on/off to the synth */ }
```

```sh
cargo test --manifest-path bindings/rust/zpwr-clip-engine/Cargo.toml
```

C/C++ consumers can instead link the CMake target `zpwr::clip_engine_capi`
(static) or build `-DZPC_BUILD_CAPI_SHARED=ON` for a shared library.

## Export to MIDI (import into a compatible DAW)

Any pattern renders to a Type-0 Standard MIDI File — the universal DAW
interchange format — so the sequencer's output drops straight into Ableton, FL,
Logic, Reaper, etc. One step = one grid cell; `perBeat` is steps-per-quarter
(the clip.js note division); layer → MIDI channel; `repeats` renders the pattern
back-to-back N times. The C++ (`include/zpc/MidiFile.h`) and JS
(`libs/zpwr-clip-engine/webui/grid/export/midi.js`) writers emit byte-identical files.

Rust / native:

```rust
let mut e = ClipEngine::new();
e.set_pattern(r#"[{"s":0,"l":0,"n":60,"len":2,"v":100}]"#);
e.set_transport(4, 120.0, 4.0, 0.0, 1, true, false, 0);
e.write_midi_file("clip.mid", /*repeats*/ 4)?;     // or e.render_midi(4) -> Vec<u8>
```

Web (grid frontend):

```js
import { patternToMidi, downloadMidi } from "./grid/export/midi.js";
downloadMidi(patternToMidi(grid.serialize(), { bpm, perBeat, steps, repeats: 4 }), "clip.mid");
```

C ABI: `zpc_clip_render_midi(engine, repeats, &data, &len)` (free with
`zpc_bytes_free`). The exporters are verified by round-trip parsing in the test
suites (`cargo test`, `node --test libs/zpwr-clip-engine/webui/grid/tests/midi.test.mjs`).

## Proof-carrying export

SESSION PROOF already composes four analyzers into one graded verdict and refuses to
export a session it can prove misbehaves. That verdict now travels **with the bytes**.

No interchange format carries a machine-checkable claim about the session it encodes —
not SMF, not `.als`, not AAF, OMF or FCP-XML. The receiving tool re-analyses from
scratch or, far more often, does not analyse at all. A **proof seal**
(`libs/zpwr-clip-engine/webui/grid/export/proof-seal.js`) is that claim:

- the graded verdict (renderable + error/warning/info counts + the findings),
- the analysis **input** the verdict came from, in containers with room for it, so the
  receiver re-runs the same pure functions and *confirms* the claim rather than trusting
  it,
- a digest that **binds** the claim to the exact content — a seal cannot be lifted onto a
  different export, and an edited file is detected as unsealed instead of silently
  inheriting a PASS.

Where it rides:

| Export | Carries | Receiver can |
|---|---|---|
| `clip.mid` (SMF) | `FF 06` marker (`ZPWR SESSION PROOF: PASS`, visible in any DAW's marker lane) + `FF 01` text with the seal | verify the claim belongs to these notes, and read the verdict |
| `project.zdp` | the same seal plus the analysis input | additionally **re-derive** the verdict from the carried session |

Verification is bounded by parse time — re-running pure functions over JSON plus one
linear digest pass:

```js
const { ok, reason, recomputed } = clip.verifyProjectProof(project);
```

There is no signature and no key: a seal proves the *integrity of the claim against the
content*, not authorship. Anyone can recompute it, which is the point. Covered by
`node --test libs/zpwr-clip-engine/webui/grid/tests/proofseal.test.mjs`, which tests every property in both
directions (a forged verdict, a lifted seal, an edited file and a deleted finding are
each rejected with their own reason).

## Interaction parity checklist (regression contract, HANDOFF §2)

The grid engine must preserve every gesture from the ALS timeline it was lifted
from. Verify against this list when touching `grid-interactions.js`:

- paint (left click-drag), cross-lane sweep
- erase (right click-drag), cross-lane sweep; native context menu suppressed
- value-by-height drag (unit) / right-edge length drag (notes)
- scroll fine-tune (±`value.step`)
- shift-click range-select within a lane
- cmd/ctrl-click ramp (anchor → clicked, linear, y = end value)
- multi-select + popover bulk-edit of the whole selection
- boundary-drag region resize with frozen pixel↔unit mapping + ghost preview (automation)
- DPR-correct canvas layout + ResizeObserver reflow; custom cursors
