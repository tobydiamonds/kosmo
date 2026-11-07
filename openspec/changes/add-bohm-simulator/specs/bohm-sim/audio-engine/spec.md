## Purpose

Runs a loaded pack's node graph in real time to produce audio, using the DSP primitives recovered in the teardown, and is explicit at all times about which parts of the graph it reproduces faithfully and which it does not.

## ADDED Requirements

### Requirement: Three-arena memory model

The engine SHALL allocate scratch, state and bulk arenas at the sizes the pack declares, and SHALL resolve every buffer reference to an address once at load.

#### Scenario: No allocation during processing
- **WHEN** the audio process callback runs
- **THEN** it SHALL perform no allocation and no reference resolution

#### Scenario: Arena sizes honoured
- **WHEN** a pack declaring a large bulk arena is loaded
- **THEN** the engine SHALL allocate that size or decline the pack with a clear reason

### Requirement: Block and control rates

Audio SHALL be processed in blocks of 16 samples. Control signals SHALL be 3 floats carrying a value and a per-sample slope, and SHALL be updated at block rate.

#### Scenario: Control interpolates across the block
- **WHEN** a control value changes between blocks
- **THEN** consumers SHALL interpolate across the block using the slope
- **AND** no discontinuity SHALL appear at the block boundary

#### Scenario: Static control takes the fast path
- **WHEN** a control's slope indicates no change
- **THEN** the engine MAY skip per-sample interpolation for that control

### Requirement: Node execution follows pack order

The engine SHALL execute nodes in the order the pack declares, so each node observes the current block's output from every earlier node.

#### Scenario: Declared order preserved
- **WHEN** a graph is executed
- **THEN** node execution order SHALL match the pack's node list order

### Requirement: Implemented primitive set

The engine SHALL implement at least the primitives recovered in the teardown: the affine, affine-split, affine-exp, affine-power, exponential-through-origin and piecewise-constant kernels; the quadratic-Bézier spline kernel with segment caching; the per-sample kernel loop wrapper; the clamped table lookup; the block mixer; and the state-variable filter with runtime coefficient derivation.

#### Scenario: Affine kernel
- **WHEN** the affine kernel is applied with coefficients `[2.0, 1.0]` to input `3.0`
- **THEN** the result SHALL be `7.0`

#### Scenario: Clamped lookup out of range
- **WHEN** a table lookup receives an index at or beyond the table's element count
- **THEN** the result SHALL be `0.0`

#### Scenario: Spline tension at midpoint
- **WHEN** the quadratic spline kernel's tension is `0.5`
- **THEN** the segment SHALL be exactly the straight line between its endpoints

#### Scenario: Filter stays stable across its range
- **WHEN** a state-variable filter's frequency control is swept across the full range the engine admits
- **THEN** the filter SHALL remain stable
- **AND** its measured corner frequency SHALL track the requested frequency

### Requirement: Pack-native coefficient constants

Where a primitive's behaviour depends on a rate constant embedded in the original firmware, the engine SHALL use that constant rather than deriving it from the audio context's sample rate, and SHALL report any difference between the two.

#### Scenario: Context rate differs from the pack's design rate
- **WHEN** the audio context runs at a rate other than the packs' design rate
- **THEN** the engine SHALL report both rates and the resulting proportional error
- **AND** SHALL continue to use the pack-native constant

### Requirement: Unimplemented primitives pass through and are counted

A node whose primitive the engine does not implement SHALL copy its primary input to its primary output unchanged, SHALL NOT produce silence or noise, and SHALL be counted.

#### Scenario: Unimplemented node encountered
- **WHEN** the graph contains a node the engine cannot execute
- **THEN** that node SHALL pass its input through
- **AND** the engine SHALL increment a counter for that primitive

#### Scenario: Unimplemented node has no input to pass
- **WHEN** an unimplemented node is a source with no input buffer
- **THEN** its output SHALL be held at zero
- **AND** this SHALL be reported distinctly from pass-through

### Requirement: Fidelity is continuously visible

While audio is playing, the simulator SHALL display the proportion of the running graph's call sites that are faithfully executed, and SHALL make the list of unimplemented primitives reachable without stopping playback.

#### Scenario: Partial coverage during playback
- **WHEN** a pack with unimplemented primitives is playing
- **THEN** the interface SHALL show the coverage proportion
- **AND** SHALL indicate that output is not a faithful reproduction

#### Scenario: Output is never presented as faithful when it is not
- **WHEN** coverage is below full
- **THEN** no part of the interface SHALL describe the output as accurate or as matching the original hardware

### Requirement: Real-time safety

Audio processing SHALL run without allocation, blocking, or file access, and SHALL report underruns rather than producing silent corruption.

#### Scenario: Underrun
- **WHEN** the audio callback misses its deadline
- **THEN** an underrun counter SHALL increment
- **AND** the count SHALL be visible to the user

#### Scenario: Pack loading during playback
- **WHEN** a pack is loaded while audio is playing
- **THEN** parsing and arena construction SHALL happen off the audio path
- **AND** the switch to the new graph SHALL be a single handover

### Requirement: Engine switching is clean

Switching engines SHALL fade out, hand over, and fade in, so no stale or uninitialised buffer reaches the output.

#### Scenario: Switch during playback
- **WHEN** the user selects a different engine while audio plays
- **THEN** the transition SHALL be free of clicks and of audible stale audio

### Requirement: Offline rendering

The user SHALL be able to render the current state to a WAV file faster than real time, with identical results to real-time playback for the same inputs.

#### Scenario: Render matches playback
- **WHEN** the same trigger sequence is played in real time and rendered offline
- **THEN** the two results SHALL be numerically identical within single-precision tolerance

#### Scenario: Render length specified
- **WHEN** the user requests a render
- **THEN** they SHALL be able to specify its duration
- **AND** the resulting file SHALL be written at the engine's processing rate

### Requirement: Primitive implementations are testable in isolation

Each primitive SHALL be executable outside the audio graph against known inputs, so its numeric behaviour can be asserted independently.

#### Scenario: Primitive unit test
- **WHEN** a primitive is invoked outside the graph with a given input and coefficients
- **THEN** it SHALL return the same value it would produce inside the graph
