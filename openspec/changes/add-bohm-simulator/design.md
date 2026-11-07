## Context

See `proposal.md` — Why. The constraints that shape the approach:

- **The DSP is already partly recovered, and partly not.** `docs/teardown/primitives.md` records working math for the seven scalar kernels, the quadratic-Bézier spline, the clamped table lookup, the block mixer and the state-variable filter's coefficient derivation — between 58.5% and 66.8% of call sites depending on the pack. `gans` (167 sites), `fnct` (161), `ganm` (60), `wvsh` (58) and `adsr` (56) are not yet done. The simulator must be useful *now* and improve as more primitives land, which makes honest coverage reporting a first-class feature rather than a diagnostic.
- **The container format is fully understood.** Node counts validate exactly against declarations across all nine packs, and all 10,677 buffer references resolve inside their arenas with none out of bounds. Loading is low-risk; the audio is where the uncertainty lives.
- **The stack is set by the repo.** `kosmo-web-ui` is React 19 + Vite 6 + Zustand 5 + Express 4. Matching it means one set of conventions for the human to maintain.
- **`CLAUDE.md` governs.** Rule 2 forbids filling planning gaps with guesses; rule 6 requires docs updated in the same pass; rule 8 sets the status vocabulary. A functional doc at `docs/bohm-simulator.md` is part of this change, not a follow-up.

## Goals / Non-Goals

**Goals:**

- Hear a real Ohmforce engine through the proposed Kosmo panel, on Windows, with no hardware.
- Never present partially-reproduced audio as faithful.
- Validate the panel layout well enough to commit it to PCB, or to reject it.
- Become the authoring and audition environment for our own engines later.

**Non-Goals:**

- Simulating Bohm's own control surface. The encoder and menu tree are deliberately absent; the point is to test the replacement.
- Bit-exact reproduction of Bohm. Not achievable while primitives are missing, and not the goal.
- Sharing code with the firmware. That is C++ on libDaisy; this is JavaScript. The specs are the shared artefact.
- Distributing any Ohmforce content.

## Decisions

### Audio in an AudioWorklet, DSP in plain JavaScript first

The graph interpreter runs in an `AudioWorkletProcessor` on the audio thread, with arenas as `Float32Array`s allocated at load and never resized during processing.

*Alternatives:* WebAssembly would be faster and could later share source with a C++ reference implementation. Rejected for the first pass because it adds a build step and a debugging layer while the real risk is *correctness of the recovered math*, not throughput. The graphs are ~300 nodes at 48 kHz in blocks of 16; plain JS in a worklet is very likely sufficient. If profiling says otherwise, the interpreter is the only thing that moves to WASM, and the arena model makes that a contained change.

*Consequence:* the worklet must be written with no allocation in `process()` — no array literals, no closures created per block, preallocated scratch for everything.

### Pack parsing on the server, not in the worklet

Express reads and parses `.oiff` files and returns a prepared description — arena images as transferable buffers, plus the node list, descriptors and icon as JSON. The client hands the buffers to the worklet.

*Rationale:* file access is the server's job, the Node parsers from the teardown already run there, and parsing a 30 MB pack must not touch the audio thread. It also keeps the "read-only, confined to the nominated directory" requirement enforceable in one place.

### Unimplemented primitives pass through rather than silence

A node the engine cannot execute copies input to output. Silence would make a partially-covered engine sound broken in a way that is easy to misread as a bug in our code; pass-through degrades toward "the signal survives but is unshaped", which is both more useful and more honestly interpretable. Sources with no input hold zero, reported distinctly.

*This pairs with a hard rule:* coverage is displayed whenever audio plays, and no part of the interface may call the output accurate while coverage is below full. The failure mode this guards against is the one that already bit us once in this project — a generic-sounding render being taken as evidence about Bohm's character when it was really evidence about our own guesses.

### Coverage is computed per loaded graph, not per pack library

The displayed proportion is over the call sites in the *currently running* graph. A pack that is 90% covered and one that is 40% covered should not be presented with the same confidence, and a library-wide average would hide exactly that.

### Panel layout lives in data

Zones, control positions, diameters and labels come from a layout definition file in millimetres, which the renderer scales to the window. The same file can be exported for panel artwork.

*Rationale:* the layout is the thing under test. Hard-coding it in JSX would mean every alternative arrangement is a code change, and the point of building this is to try arrangements cheaply. It also removes the risk of the on-screen panel and the eventual artwork drifting apart.

### Pack-native rate constants, not context-derived ones

The state-variable filter's scaling constant in Bohm's firmware is exactly `π/48014`, so its design rate is 48 014 Hz. The browser's audio context will typically run at 48 000 Hz. The engine uses the pack-native constant and reports the 0.03% discrepancy rather than silently rescaling.

*Rationale:* rescaling would make the simulator disagree with the firmware we decompiled, for an inaudible gain. Reporting it keeps the discrepancy visible if a future measurement needs to account for it. Note this differs from `add-kosmo-bohm`, which deliberately uses exactly 48 000 Hz because parity with Bohm is not a goal for *our* engines — here we are reproducing *theirs*.

### Session state in Zustand, persisted locally, exportable as JSON

One store holds parameters, programs, steps and mode, mirroring `kosmo-web-ui`'s use of Zustand. Local persistence for convenience; a single JSON export for anything that must be reliable, version-controlled or compared against firmware.

*Rationale:* browser storage can come back empty and must not be the only copy of a session the human cares about.

### Control values are the single source of truth, parameters derived

The store holds raw control positions; quantisation to a pack's step count and mapping to control buffers happens on the way to the engine. Switching engines therefore re-derives parameters from the same positions rather than losing them.

*Consequence:* this is what makes the Latch and Relative recall modes implementable at all, since both need the stored value and the control position to coexist.

### The simulator is its own repository; planning stays in the kosmo workspace

The simulator is its own module repository with its own `.git`, like the Case 1 module firmwares. Unlike them it lives **outside the workspace and outside OneDrive**, at `C:\Users\tobyd\kosmo-bohm-sim\`, because it is a web project: `node_modules` and a running dev server in a OneDrive-synced folder cause the file-locking failures `CLAUDE.md` warns about. It therefore needs no nested-repo marker in the workspace `.gitignore` — git never sees it.

The OpenSpec planning artifacts stay in `kosmo/openspec/`. One planning home means this change and `add-kosmo-bohm` appear in a single `openspec list`, and the `kosmo-bohm/*` requirement citations throughout these specs resolve within one OpenSpec root instead of across repositories — which matters because the simulator exists to validate the hardware change and the two must not drift apart.

*Trade-off:* the code and its specs live in different repositories, so a clone of `kosmo-bohm-sim` alone does not carry its own plan. Accepted: the plan of record for every module in this project already lives in the workspace, in `docs/` and `openspec/`.

## Risks / Trade-offs

- **Partial DSP coverage could mislead** → Coverage is displayed during playback, controls feeding unimplemented nodes are marked, and the interface is forbidden from describing partial output as accurate. This is a specified requirement, not a nicety.
- **Plain-JS interpreter may not hold 48 kHz for a 300-node graph** → Measure with the heaviest shipped pack early, before building the panel. Underruns are counted and surfaced. Escape hatch is moving the interpreter to WASM behind the same arena interface.
- **`AudioWorklet` forbids allocation in `process()`, and JavaScript allocates easily by accident** → Preallocate every buffer at load; review the hot path specifically for hidden allocation; watch for garbage-collection pauses in the underrun counter.
- **30 MB arenas as `Float32Array`s transferred into a worklet** may stress memory and transfer time → Transfer ownership rather than copying; load off the audio thread; accept a load pause and show progress.
- **Browser audio latency is worse than the hardware's 0.33 ms**, so the simulator cannot validate playing feel → State this limit in the functional doc. The simulator validates layout, reach, grouping and behaviour; it cannot validate timing feel, and should not be trusted to.
- **The panel on a monitor is not a panel under your hands.** Screen size, no tactile detents, mouse instead of fingers → Treat the simulator as necessary but not sufficient: `add-kosmo-bohm` task 5.8 (1:1 card mock-up with real knobs) still stands and is not replaced by this.
- **Reading Ohmforce packs is for interoperability and study**, and the repository must stay clean of their content → The pack directory is user-supplied and read-only, nothing is committed, and the simulator ships no packs. A task verifies this before any commit.

## Open Questions

- Whether the simulator should eventually load our own `KPAK` packs alongside `.oiff`. Deferred: `KPAK` does not exist yet, and nothing in this design precludes a second loader behind the same prepared-pack interface.
- Which of the five uncovered primitives to decompile next. Driven by what the panel evaluation shows up as audibly wrong, so it is better answered after the simulator runs than before.
