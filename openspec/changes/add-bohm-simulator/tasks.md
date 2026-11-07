## 1. Project setup

- [x] 1.1 Create `kosmo-bohm-sim/` as its own git repository, with the `kosmo-web-ui` stack and script layout: React 19, Vite 6, Zustand 5, Express 4, `concurrently` dev script, `src/` + `server/` split
- [x] 1.2 Add `worklet/` for the `AudioWorkletProcessor` and configure Vite to emit it as a separate, non-bundled asset
- [x] 1.3 Copy the teardown Node parsers into `server/pack/` as the loader's starting point, with their provenance noted in a header comment
- [x] 1.4 Add a test runner and wire `npm test`
- [x] 1.5 Create `docs/bohm-simulator.md` with status **Planned**, and add it to the module index in `docs/README.md`
- [x] 1.6 Place the code outside OneDrive at `C:\Users\tobyd\kosmo-bohm-sim\` as its own repo, and confirm the workspace repo does not see it
- [x] 1.7 Record the module's repo path and remote in the `CLAUDE.md` — Git Repositories table

## 2. Pack loading — server side

- [x] 2.1 Implement the nominated-directory setting, with path confinement rejecting anything outside it, and verify no write ever occurs to that directory
- [ ] 2.2 Implement pack listing: name plus decoded 128×64 icon for each `.oiff`
- [ ] 2.3 Implement container traversal with length-based skipping; report skipped tags
- [ ] 2.4 Decode the node graph including the two-level grammar — length-prefixed graph nodes and bare-tag kernels inside loop nodes
- [ ] 2.5 Assert declared node count equals traversed count for all nine shipped packs
- [ ] 2.6 Validate every buffer reference against its arena; assert zero out-of-bounds across all nine packs
- [ ] 2.7 Build arena images from copy and zero-fill records; report bytes copied and zeroed
- [ ] 2.8 Extract stepped parameter descriptors, step counts, defaults and label strings
- [ ] 2.9 Extract the macro slot table including which slots are unbound
- [ ] 2.10 Extract bulk audio content, interpret wavetables as 1024-sample frames allowing for guard samples, and expose per-block WAV export
- [ ] 2.11 Compute per-pack primitive coverage against the implemented set, with per-primitive call-site counts
- [ ] 2.12 Implement rejection paths with specific reasons: truncation, chunk overrun, out-of-bounds record, label/step mismatch
- [ ] 2.13 Define the prepared-pack interface the client receives — arena buffers as transferables plus node list, descriptors and icon as JSON

## 3. DSP primitives and tests

- [ ] 3.1 Implement the affine, affine-split, affine-exp, affine-power, exponential-through-origin and piecewise-constant kernels
- [ ] 3.2 Implement the quadratic-Bézier spline kernel with segment-index caching
- [ ] 3.3 Implement the kernel loop wrapper, deriving coefficient count from buffer length
- [ ] 3.4 Implement the clamped table lookup, the block mixer and the gain stage
- [ ] 3.5 Implement the state-variable filter using the recovered coefficient derivation and the pack-native rate constant
- [ ] 3.6 Implement the wavetable reader on 1024-sample frames with intra- and inter-frame interpolation, and the sample reader
- [ ] 3.7 Implement the control-signal representation (value plus slope) and its static fast path
- [ ] 3.8 Unit-test every primitive against known inputs, including the numeric cases named in the spec: affine `[2.0,1.0]` on `3.0` → `7.0`; lookup out of range → `0.0`; spline tension `0.5` → straight line
- [ ] 3.9 Measure the filter's corner frequency across 20 Hz–20 kHz and assert it tracks the request and stays stable at both extremes
- [ ] 3.10 Assert each primitive returns identical values inside and outside the graph

## 4. Audio engine

- [ ] 4.1 Implement the three-arena model with offsets resolved once at load
- [ ] 4.2 Implement the graph interpreter executing nodes in declared order, in 16-sample blocks
- [ ] 4.3 Implement pass-through for unimplemented primitives, with zero-hold for sources, counted separately
- [ ] 4.4 Port the interpreter into the `AudioWorkletProcessor`; preallocate everything and audit `process()` for hidden allocation
- [ ] 4.5 **Measure before building the UI**: run the heaviest shipped pack and record CPU headroom and underrun count. If it will not hold 48 kHz, stop and decide on the WASM path before proceeding
- [ ] 4.6 Implement the underrun counter and surface it in the client
- [ ] 4.7 Implement engine switching with fade out, handover, fade in; verify no stale or uninitialised audio reaches the output
- [ ] 4.8 Report the audio context rate against the pack-native design rate and the proportional error
- [ ] 4.9 Implement offline rendering and assert it matches real-time playback numerically for the same trigger sequence
- [ ] 4.10 Implement live coverage reporting for the running graph, and the reachable list of unimplemented primitives

## 5. Panel UI

- [ ] 5.1 Define the panel layout in millimetres as a data file: zones, control positions, diameters, labels, taken from `add-kosmo-bohm` design.md
- [ ] 5.2 Implement the renderer scaling the layout to the window while preserving the 400 × 200 mm aspect ratio
- [ ] 5.3 Implement the pot control: click-and-drag, fine-adjust modifier, reset to pack default
- [ ] 5.4 Implement the discrete selectors for the three FX types and the channel routing
- [ ] 5.5 Implement the 16 step buttons with indicators distinguishing sounding, populated and selected
- [ ] 5.6 Implement the transport, function and modifier buttons
- [ ] 5.7 Implement stepped-parameter quantisation to the pack's declared count, with boundary hysteresis and label display
- [ ] 5.8 Implement assignable control binding and naming from the pack, including the unassigned state
- [ ] 5.9 Render unbound macro slots as inactive, with an explanation available
- [ ] 5.10 Mark controls whose signal path contains an unimplemented primitive, naming the primitive on request
- [ ] 5.11 Implement the 128 × 64 display area: engine name, pack icon, assignable names, transient feedback with timeout, mode and program
- [ ] 5.12 Implement the dimension overlay and export of control positions for panel artwork
- [ ] 5.13 Implement keyboard trigger with gate-length behaviour
- [ ] 5.14 Verify the panel remains fully usable with the display area hidden

## 6. Session

- [ ] 6.1 Implement the Zustand store holding raw control positions as the source of truth, with parameters derived on the way to the engine
- [ ] 6.2 Implement 32 programs of 1–16 steps with step snapshots
- [ ] 6.3 Implement the three run modes with their advance and cue semantics
- [ ] 6.4 Implement the three knob recall modes, including Relative clamping
- [ ] 6.5 Implement snapshot capture with overwrite confirmation
- [ ] 6.6 Implement randomisation with Performer-exclude scope and range clamping
- [ ] 6.7 Implement local persistence, and a clean default start when persistence is empty or unavailable
- [ ] 6.8 Implement session export and import as a single JSON file, with round-trip equality asserted
- [ ] 6.9 Handle sessions referencing absent packs: load, mark unresolved, retain stored values, report the missing names
- [ ] 6.10 Verify behaviour against the `kosmo-bohm/sequencer` requirements and record any divergence as an open question in `docs/bohm-simulator.md`

## 7. External I/O

- [ ] 7.1 Implement MIDI input with device enumeration, channel filter and omni
- [ ] 7.2 Implement note-on triggering with velocity mapping, and velocity-zero as note-off
- [ ] 7.3 Implement note-to-pitch with configurable reference note and scaling, range clamping, and a disable switch
- [ ] 7.4 Implement note-off gate release and overlapping-note retrigger
- [ ] 7.5 Implement control-change to parameter mapping including stepped quantisation
- [ ] 7.6 Implement MIDI learn and persist bindings with the session
- [ ] 7.7 Implement clock, start, stop and continue, with source selection across internal, simulated gate and MIDI
- [ ] 7.8 Implement the clock-absent timeout holding last tempo, with indication
- [ ] 7.9 Implement program change to program or engine selection with out-of-range handling
- [ ] 7.10 Implement graceful degradation when MIDI access is unavailable or refused
- [ ] 7.11 Implement the on-screen trigger and clock inputs with gate-length behaviour
- [ ] 7.12 Implement audio output device selection, master level and a clipping indicator
- [ ] 7.13 Implement the Performer audio input from file or input device, with mono normalling
- [ ] 7.14 Implement WAV export of renders and of extracted pack content, with failure reported and no partial files left
- [ ] 7.15 Verify dense control-change traffic causes no audio underrun

## 8. Verification and documentation

- [ ] 8.1 Load all nine shipped packs and record for each: version, arena sizes, node count, reference count, coverage proportion, and uncovered primitives
- [ ] 8.2 Confirm no part of the interface describes output as accurate while coverage is below full
- [ ] 8.3 Render each pack to WAV and listen; record which engines are usable at current coverage and which are not
- [ ] 8.4 Sit at the simulated panel and evaluate the layout: reach, grouping, whether any control is hard to find. Record findings against `add-kosmo-bohm` task 5.8 rather than treating the simulator as a substitute for the card mock-up
- [ ] 8.5 Measure and record browser audio latency, and state in the functional doc that playing feel cannot be validated here
- [ ] 8.6 Confirm the repository contains no Ohmforce content and that the pack directory was never written to
- [ ] 8.7 Complete `docs/bohm-simulator.md`: purpose, what it does and does not validate, coverage status, open questions, and the current status from the `CLAUDE.md` vocabulary
- [ ] 8.8 Update `docs/README.md` module index and project status
- [ ] 8.9 Surface to the human the `CLAUDE.md` — Project Overview contradiction ("No further modules are planned") rather than editing it
- [ ] 8.10 Record which uncovered primitive to decompile next, based on what 8.3 and 8.4 showed to be audibly wrong
