## Why

Ohmforce's Bohm is a three-module Eurorack kick platform whose sound engines are **data, not firmware**: each "core model" is a file on the SD card holding a complete pre-compiled DSP graph, its own parameter descriptors, and its own display icon. A reverse-engineering study of firmware build `2026.0311.1445` and the nine shipped packs established the container format, the node grammar, the parameter model, the memory budget, and the math of the busiest DSP primitives (see `docs/teardown/` for the full log).

That architecture is worth rebuilding, but Bohm's *interaction* design is shaped by a constraint we do not have. It drives 25 control destinations, 32 programs of 16 steps, and 18–29 stepped menu parameters per model through **one encoder and a 128×64 OLED**. We have a 400 mm × 200 mm Kosmo panel — roughly 2.4× Bohm's usable area — so most of what Bohm hides in menus can become physical controls.

## What Changes

- New Kosmo-format instrument built on an **Electrosmith Daisy Seed** (STM32H750, 64 MB SDRAM, 8 MB QSPI, onboard codec). SDRAM size is the binding constraint: the largest studied pack reserves 29.1 MiB.
- **Loadable engine packs** read from microSD. A new container format (`KPAK`) carrying the graph, memory-init records, macro bindings, stepped parameter descriptors with display labels, and a 128×64 icon.
- **Graph interpreter** running a node list over three memory arenas with offsets resolved at load. 16-sample blocks at 48 kHz, two signal widths (16-float audio, 3-float control carrying value plus slope).
- **Primitive library** seeded from the decompiled set: `affn`, `affp`, `affe`, `afpw`, `psde`, `pcst`, a quadratic-Bézier spline, `vrcn` table lookup, `mixr` block add, and a TPT state-variable filter. These cover ~52% of call sites in the studied packs.
- **The menu is unfolded onto the panel.** Roughly 39 pots, 3 rotary switches, 28 buttons and 24 LEDs replace encoder menu-diving: a dedicated 3-band EQ strip, a ducking section, a Groove taps section, and **16 illuminated step buttons** for the sequencer.
- **BREAKING vs. Bohm:** no CV inputs. All 25 of Bohm's CV/attenuverter channels are removed because the target rack has no CV capability.
- **MIDI input replaces CV** as the modulation path. Note-on triggers the voice and supplies velocity; note number sets pitch; note-off releases the gate; CC modulates any parameter; MIDI clock drives taps and sequencer; program change selects models. This is strictly more capable than the 12 CV inputs it replaces.
- **5 V gate I/O** for the existing drum sequencer: `TRIG IN`, `CLOCK IN`, plus `CLOCK OUT` and `TAPS OUT`.
- **Master chain moves into firmware.** Bohm compiles its ducker, 3-band EQ, panner and performance section into *every* pack, so a master-section fix means re-releasing the whole library. We keep the engine in the pack and the master chain in firmware.
- **Typed operand descriptors in the pack.** Bohm's node operand layouts are implicit in its firmware, which makes a pack unreadable without it. Ours are self-describing so host tools can validate a pack independently.
- **Host-side pack compiler** turning a patch description into a `KPAK`, with a reference implementation of every primitive so patches can be auditioned on a PC before touching hardware.

## Capabilities

### New Capabilities
- `kosmo-bohm/pack-format`: the `KPAK` container — graph encoding, node grammar, memory-init records, macro bindings, stepped parameter descriptors with labels, icon, version gating, and the host-side compiler contract.
- `kosmo-bohm/dsp-runtime`: graph interpreter, three-arena memory model, block and control-rate processing, the primitive set and its semantics, and the firmware-owned master chain.
- `kosmo-bohm/control-surface`: panel layout and the unfolded control mapping, analog multiplexer and shift-register scanning, parameter quantisation to each parameter's own step count, display behaviour, and LED feedback.
- `kosmo-bohm/sequencer`: 32 programs of 1–16 steps, step snapshots, the three run modes (Studio / Song / Jam), knob recall semantics (Latch / Relative / Override), snapshots and randomisation.
- `kosmo-bohm/midi-control`: MIDI input mapping — note on/off to trigger, velocity and pitch, CC to parameter modulation, clock/start/stop sync, program change to model and program selection.
- `kosmo-bohm/hardware-io`: Daisy Seed carrier, audio in/out at Kosmo levels, 5 V gate input conditioning and output drive, microSD wiring, panel electronics, and power from the Eurorack bus.

### Modified Capabilities
<!-- None. This is a greenfield project; no existing specs. -->

## Impact

- **New repository content**: firmware (C++ on libDaisy), host-side pack compiler and primitive reference implementation, hardware design (schematic, two PCBs, panel artwork).
- **Hardware dependencies**: Daisy Seed; 3× 16-channel analog multiplexer; 4× parallel-in shift register; 4× serial-out shift register; 128×64 SPI OLED; MIDI input optocoupler; quad op-amps for audio and gate conditioning; 5 V regulator from the +12 V rail.
- **Software dependencies**: libDaisy, DaisySP (reference only — primitives are our own), `arm-none-eabi-gcc` 12.2 (already present), Node.js for the compiler toolchain.
- **Assumptions recorded**: all three Bohm sections (voice, Groove, Performer) are folded into one 400 mm panel; 6.35 mm jacks per Kosmo convention; ±12 V from the Eurorack bus; sample rate exactly 48 000 Hz rather than Bohm's 48 014 Hz, since bit-exact parity with Bohm is not a goal.
- **Explicitly out of scope**: cloning Bohm's sounds. No Ohmforce pack, sample, wavetable or firmware content is redistributed; `KPAK` shares no magic numbers or tag values with Bohm's format. The teardown informs architecture only.
