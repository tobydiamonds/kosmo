## Why

The `add-kosmo-bohm` change commits to a 400 × 200 mm panel carrying 42 pots, 3 rotary switches, 16 step buttons and 24 indicators, driving a loadable-engine DSP runtime. That is a large, largely irreversible hardware commitment, and nothing in the project currently lets us try the interaction design or hear an engine before PCBs are ordered.

A Windows simulator closes that gap. It presents the proposed Kosmo panel on screen and runs **real Ohmforce `.oiff` packs** through the DSP primitives recovered in the teardown (`docs/teardown/primitives.md`), so two separate risks can be retired before any money is spent:

1. **Is the unfolded panel actually better to use?** 42 dedicated controls instead of an encoder and a menu tree is a hypothesis, not a fact. It is cheap to test on screen and expensive to test in aluminium.
2. **Does the DSP runtime design hold up?** The three-arena model, 16-sample blocks, 3-float control records and the primitive set can all be exercised against real packs on a PC.

It also becomes the authoring environment for our own engines: the `add-kosmo-bohm` toolchain needs a host-side reference implementation and an offline renderer (its tasks 4.6 and 4.8), and this simulator is the natural home for both.

## What Changes

- New project `kosmo-bohm-sim/` built on the same stack as `kosmo-web-ui`: React 19, Vite 6, Zustand, an Express backend for file access, and audio through Web Audio with the DSP in an `AudioWorklet`.
- **Loads unmodified Ohmforce `.oiff` packs** from a local directory, parses the container, node graph, parameter descriptors, macro bindings, memory-init records and icon, and reports what it found.
- **Runs the graph** over the three-arena memory model with 16-sample blocks, using the primitives decompiled so far: the seven scalar kernels, the quadratic-Bézier spline, the clamped table lookup, the block mixer and the TPT state-variable filter.
- **Primitive coverage is surfaced, not hidden.** Measured coverage is 58.5% to 66.8% of call sites depending on the pack. Nodes whose primitive is unimplemented pass their input through unchanged and are counted and listed in the UI, per-node and per-engine, so no output is ever silently presented as faithful.
- **Presents the unfolded Kosmo panel** from `add-kosmo-bohm` — the zone layout, 42 pots, 3 rotary selectors, 16 step buttons, 128 × 64 display area and jack strip — at true relative proportions, so the layout can be judged for reach and grouping.
- **Implements the session model**: 32 programs of 1–16 steps, Studio / Song / Jam run modes, Latch / Relative / Override knob recall, snapshot capture and randomisation, matching the `kosmo-bohm/sequencer` requirements so behaviour validated here transfers to firmware.
- **External I/O**: Web MIDI input mapped exactly as the hardware spec defines (note, velocity, pitch, CC, clock, program change), on-screen trigger and clock, audio output device selection, and offline WAV render of the current state.
- **Does not simulate Bohm's own control surface.** The three Bohm sections are reproduced *functionally* — voice, Groove taps, Performer ducking and FX — but the FUNCTION encoder and its menu tree are deliberately absent, because the point is to test the replacement.

## Capabilities

### New Capabilities
- `bohm-sim/pack-loading`: reading and validating `.oiff` packs — container traversal, graph decode, parameter and macro descriptors, wavetable and sample extraction, and reporting of unsupported or malformed content.
- `bohm-sim/audio-engine`: the graph interpreter and primitive set running in real time, the three-arena memory model, block and control rates, unimplemented-primitive fallback and coverage reporting, and offline rendering.
- `bohm-sim/panel-ui`: the on-screen unfolded Kosmo panel — control inventory and layout fidelity, parameter quantisation to each pack's declared step counts, assignable controls, display and indicator behaviour.
- `bohm-sim/session`: programs, steps, run modes, knob recall semantics, snapshots, randomisation, and persistence and transfer of sessions.
- `bohm-sim/external-io`: Web MIDI input mapping, simulated gate inputs, audio device selection and output, and file import and export.

### Modified Capabilities
<!-- None. add-kosmo-bohm is still an unapplied change; this proposal references its requirements rather than altering them. -->

## Impact

- **New project directory** `kosmo-bohm-sim/`, independent of `kosmo-web-ui` but sharing its conventions and stack so the two are maintainable by the same hands.
- **Dependencies**: React 19, Vite 6, Zustand 5, Express 4 (matching `kosmo-web-ui`'s versions). No audio library — Web Audio and `AudioWorklet` are sufficient and avoid a dependency that would have to be replaced in firmware anyway.
- **Reuses the teardown tools.** The Node parsers in `docs/teardown/` for the container, node grammar, parameter descriptors, biquad coefficient layout and wavetable frame format are the starting point for the loader rather than being rewritten.
- **Relationship to `add-kosmo-bohm`**: this change validates that one and shares no code with it, since the firmware is C++ on libDaisy. Where behaviour must agree, the specs here cite the corresponding `kosmo-bohm/*` requirement so the two cannot drift silently.
- **Source material is local only.** Ohmforce `.oiff` packs and `Bohm.bin` are read from a path the user supplies. No Ohmforce content is committed to this repository or redistributed; the simulator ships no packs.
- **Assumption recorded**: the simulator targets Windows via the browser rather than a packaged desktop application. Native file dialogs and lower audio latency were judged not worth the extra toolchain for a development tool.
- **Contradiction to surface** (per `CLAUDE.md` rule 3): `CLAUDE.md` — Project Overview states "No further modules are planned in the near future." Both this change and `add-kosmo-bohm` are new modules. That section needs the human's decision, and is deliberately left unedited here.
- **Documentation**: a functional doc at `docs/bohm-simulator.md` and an entry in the `docs/README.md` module index, per `CLAUDE.md` rules 1 and 6.
