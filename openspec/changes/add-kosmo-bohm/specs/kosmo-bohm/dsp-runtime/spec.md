## Purpose

Defines how a loaded pack's graph is executed to produce audio: the memory model, the block and control rates, the semantics of each DSP primitive, and the firmware-owned master chain that every engine feeds.

## ADDED Requirements

### Requirement: Three-arena memory model

The runtime SHALL provide exactly three memory arenas: **scratch**, holding every signal wire in the graph and reusable each block; **state**, holding values that persist across blocks; and **bulk**, holding wavetables and samples. Arena offsets in a pack SHALL be resolved to addresses once, at load.

#### Scenario: No allocation during audio processing
- **WHEN** the audio callback runs
- **THEN** it SHALL perform no memory allocation and no pointer resolution
- **AND** processing time SHALL not depend on heap state

### Requirement: Block and sample rates

Audio SHALL be processed in blocks of 16 samples at a sample rate of 48 000 Hz, giving a processing latency of one block.

#### Scenario: Latency budget
- **WHEN** the engine is running
- **THEN** input-to-output latency contributed by block processing SHALL be 16 samples (approximately 0.333 ms)

### Requirement: Two signal widths

The runtime SHALL support exactly two signal kinds. An **audio signal** SHALL be 16 single-precision floats, one per sample in the block. A **control signal** SHALL be 3 single-precision floats carrying a value and the per-sample slope needed to interpolate across the block.

#### Scenario: Control change does not produce a step
- **WHEN** a control signal's value changes between two blocks
- **THEN** any primitive consuming it SHALL interpolate across the block using the supplied slope
- **AND** the output SHALL NOT contain a discontinuity at the block boundary

#### Scenario: Static control is not interpolated
- **WHEN** a control signal's slope indicates no change
- **THEN** the runtime MAY take a fast path that skips per-sample interpolation

### Requirement: Deterministic node execution order

The runtime SHALL execute nodes in the order the pack declares. A node SHALL be able to rely on every earlier node in the list having completed for the current block.

#### Scenario: Producer precedes consumer
- **WHEN** a pack declares a node that writes a buffer before a node that reads it
- **THEN** the reader SHALL observe the current block's values

### Requirement: Per-sample kernel wrapper

The runtime SHALL provide a loop primitive that applies a named scalar kernel across a signal, reading the kernel's coefficients from a buffer operand whose element count is derived from its declared length. The kernel SHALL be identified within the node, and the set of available kernels SHALL be fixed by the firmware.

#### Scenario: Unknown kernel named
- **WHEN** a node names a kernel the firmware does not implement
- **THEN** the loader SHALL reject the pack and name the kernel

### Requirement: Scalar kernel semantics

The firmware SHALL implement at least the following kernels, where `x` is the input and `c` the coefficient array:

| kernel | definition |
|---|---|
| affine | `c[1] + c[0]*x` |
| affine-split | `x < 0.5 ? c[1] + c[0]*x : c[3] + c[2]*x` |
| affine-exp | `exp(c[1] + c[0]*x)` |
| affine-pow | `c[1] + c[0]*pow(x, c[2])` |
| exp-origin | `(exp(c[0]*x) - 1) * c[1]` |
| piecewise-constant | value of the first `(threshold, value)` pair whose threshold exceeds `x` |
| spline-quadratic | quadratic Bézier over `(x, y, w)` triples, control point `y0 + w*(y1 - y0)` |

#### Scenario: Affine kernel
- **WHEN** the affine kernel is applied with coefficients `[2.0, 1.0]` to input `3.0`
- **THEN** the result SHALL be `7.0`

#### Scenario: Spline is piecewise continuous
- **WHEN** the quadratic spline kernel is evaluated at a breakpoint shared by two segments
- **THEN** both segments SHALL yield the same value at that point

#### Scenario: Spline tension at midpoint is linear
- **WHEN** the spline tension `w` is `0.5`
- **THEN** the segment SHALL be the straight line between its endpoints

### Requirement: Segment search caching

A primitive that locates a segment within a breakpoint table SHALL cache the found index and resume from it on the next evaluation.

#### Scenario: Monotonic input
- **WHEN** successive inputs advance slowly through a breakpoint table
- **THEN** the search cost per sample SHALL be independent of the table length

### Requirement: Core graph primitives

The firmware SHALL implement at least: a block mixer summing two audio signals; a clamped table lookup mapping an integer index to a float with a defined out-of-range result; a gain stage; a piecewise transfer function over breakpoints; a state-variable filter whose coefficients are derived at runtime from frequency and Q control signals; a crossfade; a panner; a smoother; and wavetable and sample readers.

#### Scenario: Clamped lookup out of range
- **WHEN** a table lookup receives an index greater than or equal to the table's element count
- **THEN** it SHALL output `0.0` rather than reading out of bounds

#### Scenario: Filter coefficients follow a swept control
- **WHEN** a filter's frequency control sweeps while audio is processed
- **THEN** its coefficients SHALL be recomputed per block from the control signal
- **AND** the filter SHALL remain stable across the whole declared frequency range

### Requirement: Wavetable frame format

A wavetable SHALL consist of an integer number of 1024-sample frames. A reader SHALL interpolate within a frame and MAY interpolate between adjacent frames to allow a continuous morph.

#### Scenario: User supplies a wavetable
- **WHEN** a 16384-sample mono file is loaded as a wavetable
- **THEN** it SHALL be interpreted as 16 frames of 1024 samples

#### Scenario: Wavetable length is not a frame multiple
- **WHEN** a wavetable file's length is not a whole multiple of 1024 samples
- **THEN** the loader SHALL reject it and report the expected size

### Requirement: Master chain is firmware-owned

The ducker, three-band equaliser, stereo width stage, panner and output level SHALL be implemented in firmware and applied to every engine's output. A pack SHALL NOT contain the master chain.

#### Scenario: Master chain improves without touching packs
- **WHEN** the firmware's equaliser implementation is revised
- **THEN** every existing pack SHALL benefit with no pack change and no re-release

#### Scenario: Engine output is routed through the master chain
- **WHEN** an engine produces its stereo output
- **THEN** that output SHALL pass through ducking, equalisation, width and level before reaching the audio outputs

### Requirement: Engine switching is glitch-free

Loading a different engine SHALL NOT produce audible discontinuity or dropout beyond a defined fade.

#### Scenario: User selects a new engine while audio is running
- **WHEN** a new pack is loaded during playback
- **THEN** the runtime SHALL fade out, swap the graph, and fade in
- **AND** no unmuted buffer of uninitialised or stale audio SHALL reach the outputs

### Requirement: Processing overrun is contained

If graph processing cannot complete within its block budget, the runtime SHALL degrade predictably rather than corrupting audio or hanging.

#### Scenario: Graph too heavy for the block budget
- **WHEN** a block exceeds its processing deadline
- **THEN** the runtime SHALL output silence for the affected block and increment an overrun counter
- **AND** the condition SHALL be visible to the user
