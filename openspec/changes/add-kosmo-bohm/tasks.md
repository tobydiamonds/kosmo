## 1. Project setup

- [ ] 1.1 Create repository structure: `firmware/`, `tools/` (host compiler and reference engine), `hardware/` (schematic, PCB, panel), `packs/` (patch sources), `docs/teardown/`
- [ ] 1.2 Copy the teardown artefacts into `docs/teardown/`: `primitives.md`, the container and node parsers, the biquad-layout and wavetable-frame findings
- [ ] 1.3 Record in `openspec/config.yaml` the project context: Kosmo format, Daisy Seed target, no CV, MIDI-driven
- [ ] 1.4 Set up Node workspace in `tools/` with a test runner

## 2. Pack format — host side

- [ ] 2.1 Define the `KPK1` container in a single schema file that both the compiler and the firmware loader are generated from or validated against
- [ ] 2.2 Implement the chunk writer: `VERS`, `MEMC`, `ICON`, `DESC`, `DATA`, `ZERO`, `MACR`, `PARM`, `STRS`, `GRPH`
- [ ] 2.3 Implement the chunk reader with length-based skipping of unknown tags
- [ ] 2.4 Implement the validator: arena bounds on every `DATA`/`ZERO` record, every buffer reference inside its arena, node payload length matching its descriptor, label count matching step count
- [ ] 2.5 Write round-trip tests: write a pack, read it back, assert structural equality
- [ ] 2.6 Write rejection tests, one per failure mode in the `pack-format` spec, asserting the specific error
- [ ] 2.7 Verify a pack containing an unimplemented primitive still parses fully and reports which primitives are unknown

## 3. Primitive library — reference implementation

- [ ] 3.1 Implement the seven scalar kernels from the `dsp-runtime` spec table, with unit tests including the stated numeric cases
- [ ] 3.2 Implement the quadratic-Bézier spline with segment-index caching; test continuity at shared breakpoints and that tension `0.5` is exactly linear
- [ ] 3.3 Implement the kernel loop wrapper (coefficient count derived from buffer length)
- [ ] 3.4 Implement the clamped table lookup; test the out-of-range result is `0.0`
- [ ] 3.5 Implement the block mixer over 16 samples
- [ ] 3.6 Implement the TPT state-variable filter; measure its −3 dB point against the requested frequency across 20 Hz–20 kHz and assert stability at the range extremes
- [ ] 3.7 Implement gain, crossfade, panner and smoother
- [ ] 3.8 Implement the wavetable reader on 1024-sample frames with intra-frame and inter-frame interpolation; test rejection of a non-multiple length
- [ ] 3.9 Implement the sample reader
- [ ] 3.10 Implement the control-signal representation (value plus slope) and the static-control fast path

## 4. Host engine and compiler

- [ ] 4.1 Implement the three-arena model and offset allocator
- [ ] 4.2 Implement the graph interpreter over a node list, executing in declared order
- [ ] 4.3 Implement the firmware-owned master chain (ducker, 3-band EQ, width, panner, level) as a reference module
- [ ] 4.4 Define the patch source format (a small declarative description of nodes, wires and parameters)
- [ ] 4.5 Implement the compiler: patch source → topological order → arena offset allocation → `KPK1` emission
- [ ] 4.6 Implement an offline renderer that loads a pack and writes a WAV, so a patch can be auditioned with no hardware
- [ ] 4.7 Author a first voice patch (wavetable oscillator, pitch and amp envelopes, filter, drive) and render it
- [ ] 4.8 Build the cross-check harness that will later compare host and firmware primitive output numerically on identical input

## 5. Hardware design

- [ ] 5.1 Produce the full Daisy Seed pin map on paper: 3 ADC, 4 mux address, SPI bus plus latches, OLED select lines, SDMMC, MIDI RX, 2 gate in, 2 gate out — confirm against the Seed pinout and the SD pin overlap before any layout
- [ ] 5.2 Schematic: analog section — 3 × 16-channel multiplexer, pot wiring, the three rotary-switch dividers with chosen resistor bands
- [ ] 5.3 Schematic: digital section — 4 × parallel-in and 4 × serial-out shift registers, OLED, microSD
- [ ] 5.4 Schematic: audio — output buffers to Kosmo level with DC blocking and short-circuit tolerance; stereo input with left normalled to right and pre-converter clipping
- [ ] 5.5 Schematic: gates — 5 V input divider, clamp and Schmitt buffer; 5 V output drive
- [ ] 5.6 Schematic: MIDI input optocoupler to UART RX
- [ ] 5.7 Schematic: power — reverse-protected ±12 V entry, 5 V buck for the Seed, analog rails for the op-amps
- [ ] 5.8 Mock the panel at 1:1 on card with real knobs and sit at it; adjust the zone layout before committing
- [ ] 5.9 Lay out the compute board (Seed, muxes, shift registers, SD, MIDI, power)
- [ ] 5.10 Lay out the panel board (pots, switches, buttons, LEDs, jacks) with ribbon to the compute board
- [ ] 5.11 Panel artwork at 400 × 200 mm with section labelling
- [ ] 5.12 Order the compute board and parts; bring it up standalone before the panel exists

## 6. Firmware foundation

- [ ] 6.1 libDaisy project building with `arm-none-eabi-gcc` 12.2; confirm it flashes and runs
- [ ] 6.2 Configure 48 000 Hz, 16-sample blocks; verify block size and rate at the callback
- [ ] 6.3 Place the scratch arena in DTCM, state in internal SRAM, bulk in SDRAM; assert the declared sizes are available at boot
- [ ] 6.4 Implement the audio callback skeleton producing silence, and a CPU-load and overrun counter
- [ ] 6.5 Implement the overrun behaviour: output silence for the affected block, increment the counter, surface it to the user
- [ ] 6.6 Bring up the microSD card and list files
- [ ] 6.7 Implement program and settings persistence in QSPI flash; verify survival across power cycles

## 7. Firmware pack loading and runtime

- [ ] 7.1 Port the container reader to firmware, validated against the same schema as the host tool
- [ ] 7.2 Implement version gating: refuse an unsupported pack, report the required version, keep the running engine
- [ ] 7.3 Implement memory budget validation before any arena write
- [ ] 7.4 Apply `DATA` and `ZERO` records; verify against a host-computed arena image for a known pack
- [ ] 7.5 Resolve all buffer references once at load and bounds-check every one; reject the pack on any violation
- [ ] 7.6 Port the primitive library to firmware and run the cross-check harness from 4.8 — host and firmware must agree numerically
- [ ] 7.7 Implement the graph interpreter and run a loaded pack to the audio outputs
- [ ] 7.8 Implement the firmware master chain
- [ ] 7.9 Implement glitch-free engine switching with fade out, swap, fade in; verify no stale buffer reaches the outputs

## 8. Control surface firmware

- [ ] 8.1 Implement multiplexer scanning with settle delay and per-channel oversampling; verify full-surface scan rate is at least 1 kHz
- [ ] 8.2 Implement smoothing and deadband so a stationary control emits no change; measure usable resolution and confirm at least 12 bits
- [ ] 8.3 Implement shift-register button reading with debounce; verify trigger-button latency is under 2 ms
- [ ] 8.4 Implement LED output, including distinguishing the sounding step from steps merely holding data
- [ ] 8.5 Implement rotary-switch band decoding with calibrated thresholds
- [ ] 8.6 Implement stepped-parameter quantisation to each pack's declared step count, with hysteresis at boundaries
- [ ] 8.7 Implement macro slot binding from `MACR`, including inactive controls for unused slots
- [ ] 8.8 Implement assignable-control binding and naming from `PARM`
- [ ] 8.9 Implement the OLED views: engine name and icon, assignable names, transient parameter feedback with timeout, mode and program
- [ ] 8.10 Verify all always-present parameters remain controllable with the display disconnected
- [ ] 8.11 Implement the modifier button layer

## 9. Sequencer

- [ ] 9.1 Implement the program and step data model: 32 programs, 1–16 steps, a step as a full snapshot
- [ ] 9.2 Implement step button addressing and the out-of-range press behaviour
- [ ] 9.3 Implement the three run modes with their advance and cue semantics
- [ ] 9.4 Implement next-step preloading so a cross-engine step change drops no trigger
- [ ] 9.5 Implement the three knob recall modes, including clamping in Relative mode
- [ ] 9.6 Implement snapshot capture with overwrite confirmation
- [ ] 9.7 Implement randomisation with Performer-exclude scope and range clamping
- [ ] 9.8 Implement Song-mode follow actions: loop, stop, chain
- [ ] 9.9 Implement backup to and restore from the card, with confirmation on restore

## 10. MIDI

- [ ] 10.1 Bring up MIDI input over UART; verify messages parse
- [ ] 10.2 Implement channel filtering and omni mode
- [ ] 10.3 Implement note-on triggering with velocity to the VELOCITY parameter, and velocity-0 treated as note-off
- [ ] 10.4 Implement note number to pitch with configurable reference note and semitone scaling, clamped to the engine range, and a disable switch
- [ ] 10.5 Implement note-off gate release and overlapping-note retrigger behaviour
- [ ] 10.6 Implement control-change to parameter mapping, including stepped quantisation
- [ ] 10.7 Implement MIDI learn and persist mappings to QSPI
- [ ] 10.8 Implement clock, start, stop and continue, with source selection against the gate input and the internal clock
- [ ] 10.9 Implement the clock-absent timeout: hold last tempo and indicate
- [ ] 10.10 Implement program change to program or engine selection with out-of-range handling
- [ ] 10.11 Verify dense control-change traffic causes no audio overrun

## 11. Gate and audio I/O bring-up

- [ ] 11.1 Verify trigger input: one event per rising edge, gate length honoured, single event on a noisy edge
- [ ] 11.2 Verify clock input against the drum sequencer's 5 V gates
- [ ] 11.3 Verify clock and taps outputs drive 5 V into a real module load
- [ ] 11.4 Measure output level, confirm no DC, and confirm short-circuit tolerance
- [ ] 11.5 Verify the input normalling and the clipping onset location
- [ ] 11.6 Measure noise at the outputs while sweeping controls, switching LEDs and reading the card
- [ ] 11.7 Verify silent power-on and power-off

## 12. Integration and release

- [ ] 12.1 Bring up the full panel against the compute board; verify every control, button, LED and jack
- [ ] 12.2 Run a deliberately heavy patch and measure CPU headroom; record the node budget that fits
- [ ] 12.3 Author at least three engine packs exercising wavetable, sample and filter-heavy paths
- [ ] 12.4 Measure and document current draw on both rails
- [ ] 12.5 Write the user documentation: panel reference, pack authoring guide, card layout
- [ ] 12.6 Confirm no Ohmforce content is present in the repository or on a distributed card, and that `KPK1` shares no identifiers with OIFF
