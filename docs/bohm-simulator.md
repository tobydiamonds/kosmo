# Bohm Simulator

**Status: Planned** — scaffolding executed, nothing validated. Plan of record: `openspec/changes/add-bohm-simulator`.

A Windows simulator for the Bohm-derived Kosmo instrument. It loads real Ohmforce `.oiff` engine
packs, runs them through the DSP primitives recovered in the teardown, and presents the proposed
Kosmo control surface on screen.

Code: `C:\Users\tobyd\kosmo-bohm-sim\` — its own git repo, deliberately **outside OneDrive** because `node_modules` and a dev server in a synced folder cause file-locking trouble. See CLAUDE.md, Git Repositories.

## Why it exists

The `add-kosmo-bohm` change commits to a 400 × 200 mm panel with 42 pots, 3 rotary switches,
16 step buttons and 24 indicators, plus a loadable-engine DSP runtime. That is an expensive and
largely irreversible commitment. The simulator retires two risks before PCBs are ordered:

1. Whether 42 dedicated controls are actually better to use than Bohm's encoder and menu tree.
2. Whether the runtime design — three arenas, 16-sample blocks, 3-float control records — holds up
   against real packs.

It later becomes the authoring and audition environment for our own engines.

## What it validates

- Panel layout: reach, grouping, whether any control is hard to find.
- Interaction design: the unfolded parameter set, stepped quantisation, assignable controls.
- Runtime design: arena model, block processing, control interpolation.
- Primitive correctness: each recovered primitive against known inputs.
- Session behaviour: 32 programs of 16 steps, run modes, knob recall, snapshots.

## What it does NOT validate

- **Playing feel and timing.** Browser audio latency is far worse than the hardware's 0.33 ms.
  Nothing about responsiveness measured here transfers.
- **Ergonomics under the hand.** A monitor is not a panel; there are no detents and a mouse is not
  a finger. `add-kosmo-bohm` task 5.8 (1:1 card mock-up with real knobs) still stands and is **not**
  replaced by this.
- **Audio fidelity against the real Bohm.** See below.

## Fidelity, stated plainly

Measured coverage is **58.5% to 66.8% of call sites** depending on the pack (lowest pm-k1, highest sp-6, vx-t and wt-4), counting each kernel instance as its own executable unit: 3,762 call sites across the nine packs, of which 2,668 are graph-level nodes and 1,094 are kernel instances inside loop nodes. Uncovered, by weight: `fnct`, `gans`, `ganm`, `wvsh`, `adsr`, plus the `paff`, `splq`, `splc` and `spqr` kernels.

A node whose primitive is not implemented passes its input through unchanged and is counted. The
interface displays live coverage whenever audio plays, and is **forbidden by spec** from describing
partial output as accurate.

That rule exists because it already went wrong once: during the teardown a generic-sounding render
was nearly read as evidence about Bohm's character, when it was really evidence about the guesses in
the renderer. Coverage reporting is a correctness feature here, not a diagnostic.

## Architecture

| Layer | Where | Notes |
|---|---|---|
| Pack parsing | `server/pack/` | Express; the nominated directory is read-only and path-confined |
| DSP primitives | `worklet/`, `src/audio/` | Plain JS first; WASM only if profiling demands it |
| Graph interpreter | `worklet/engine.js` | AudioWorklet; no allocation in `process()` |
| Panel | `src/` | React 19 and Zustand; layout defined in data, in millimetres |

Sample rate: the engine uses the **pack-native** constant — Bohm's filter constant is exactly
`pi/48014`, so its design rate is 48014 Hz — and reports the difference against the audio context's
rate rather than silently rescaling. This differs deliberately from `add-kosmo-bohm`, which uses
exactly 48000 Hz because parity with Bohm is not a goal for our own engines.

## Source material

Ohmforce packs and firmware are **not** committed, here or in the simulator's repo. The pack
directory is supplied by the user at runtime and is never written to. The teardown that informs this
work lives in `github.com/tobydiamonds/bohm-teardown` (private).

Cloning Bohm's sounds is an explicit non-goal.

## Open questions

- Whether to also load our own `KPAK` packs once that format exists. Deferred; nothing precludes a
  second loader behind the same prepared-pack interface.
- Which uncovered primitive to decompile next. Better answered after the simulator runs and shows
  what is audibly wrong than by guessing now.
- Whether the plain-JS interpreter holds 48 kHz for a roughly 300-node graph. **Task 4.5 measures
  this before any UI work**, and it is a go/no-go for the plain-JS approach.
