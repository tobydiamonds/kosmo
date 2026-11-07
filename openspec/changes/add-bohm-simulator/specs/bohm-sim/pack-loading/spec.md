## Purpose

Reads unmodified Ohmforce `.oiff` engine packs from a local directory and turns them into something the simulator can run: the node graph, parameter descriptors, macro bindings, arena images and icon — reporting honestly whatever it cannot interpret.

## ADDED Requirements

### Requirement: Source directory is user-supplied and read-only

The user SHALL nominate a local directory containing `.oiff` packs. The simulator SHALL treat that directory as read-only and SHALL NOT ship, copy into the repository, or modify any pack.

#### Scenario: Directory nominated
- **WHEN** the user nominates a directory
- **THEN** every `.oiff` file in it SHALL be listed with its name and icon
- **AND** files that are not packs SHALL be ignored without error

#### Scenario: Pack files are never written
- **WHEN** any simulator operation completes
- **THEN** no file in the nominated directory SHALL have been created, modified or deleted

### Requirement: Container traversal

The loader SHALL parse the pack container as a tree of length-prefixed tagged chunks, where each length includes its own header, and SHALL skip chunks it does not recognise by length.

#### Scenario: Unrecognised chunk
- **WHEN** a pack contains a chunk tag the loader does not handle
- **THEN** the loader SHALL skip it and continue
- **AND** SHALL list the skipped tag in the load report

#### Scenario: Chunk length overruns its parent
- **WHEN** a chunk's declared length extends past its parent or the end of file
- **THEN** the loader SHALL reject the pack and report the byte offset

### Requirement: Declared structure is reported

After loading, the simulator SHALL report the pack's format version, the byte size it requires in each arena, its declared node count, and the number of nodes actually reached by traversal.

#### Scenario: Declared and traversed node counts agree
- **WHEN** a pack is loaded successfully
- **THEN** the traversed node count SHALL equal the declared count
- **AND** a mismatch SHALL be reported as a load warning rather than failing silently

### Requirement: Two-level graph grammar

The loader SHALL decode both node forms: graph-level nodes that are length-prefixed, and the per-sample arithmetic kernels that appear inside a loop node as a bare four-character tag with no length prefix.

#### Scenario: Kernel inside a loop node
- **WHEN** a loop node is decoded
- **THEN** its child kernel SHALL be identified from the bare tag
- **AND** the kernel's coefficient count SHALL be derived from its coefficient buffer length

#### Scenario: Kernels are not lost
- **WHEN** a pack containing loop nodes is loaded
- **THEN** every kernel instance SHALL appear in the node inventory
- **AND** the inventory SHALL distinguish kernels from graph-level primitives

### Requirement: Buffer references are validated against arena bounds

Every buffer operand SHALL be checked to lie entirely within its declared arena before the pack is offered for playback.

#### Scenario: All references in bounds
- **WHEN** a pack loads successfully
- **THEN** every buffer reference SHALL have been validated
- **AND** the count of validated references SHALL be reported

#### Scenario: Reference out of bounds
- **WHEN** any buffer reference exceeds its arena's declared size
- **THEN** the loader SHALL reject the pack and name the node index and operand

### Requirement: Arena images are built from memory-init records

The loader SHALL apply the pack's copy and zero-fill records to build the initial arena contents, and SHALL verify each record's destination range lies within its arena.

#### Scenario: Arena image built
- **WHEN** a pack is loaded
- **THEN** the copy and zero-fill records SHALL be applied in file order
- **AND** the total bytes copied and zeroed SHALL be reported

### Requirement: Parameter descriptors and labels are extracted

The loader SHALL extract each stepped parameter's identifier, step count, default step, target control buffer, and the display label for every step, and SHALL make them available to the user interface.

#### Scenario: Parameter with labelled steps
- **WHEN** a pack declares a parameter with eleven steps and eleven labels
- **THEN** all eleven labels SHALL be available in order
- **AND** the default step SHALL be identified

#### Scenario: Label count disagrees with step count
- **WHEN** a parameter's label count differs from its declared step count
- **THEN** the loader SHALL report the discrepancy and expose the parameter with the smaller count

### Requirement: Macro bindings are extracted

The loader SHALL extract the fixed macro slot table, identifying for each slot whether it is used, which control buffer it drives, and its default value.

#### Scenario: Engine using a subset of slots
- **WHEN** a pack binds fewer than the full set of macro slots
- **THEN** the unused slots SHALL be reported as inactive
- **AND** the user interface SHALL be able to mark the corresponding controls inactive

### Requirement: Wavetables and samples are extracted and classified

Audio content held in a pack's bulk arena SHALL be extractable as audio, interpreted as an integer number of 1024-sample frames where it is a wavetable, accounting for any guard samples appended past the frame boundary.

#### Scenario: Wavetable with guard samples
- **WHEN** a bulk block's length is a whole number of 1024-sample frames plus a small guard remainder
- **THEN** it SHALL be interpreted as that many frames
- **AND** the guard samples SHALL be used for interpolation wrap-around rather than treated as a frame

#### Scenario: Content exported for inspection
- **WHEN** the user requests export of a pack's audio content
- **THEN** each block SHALL be written as a separate WAV file at the pack's native rate

### Requirement: Unsupported primitives are reported, never hidden

The load report SHALL list every primitive the pack uses that the audio engine does not implement, with the number of call sites for each, and the proportion of the pack's total call sites that are covered.

#### Scenario: Pack using unimplemented primitives
- **WHEN** a pack uses primitives the engine does not implement
- **THEN** the report SHALL name each one with its call-site count
- **AND** SHALL state the covered proportion of total call sites

#### Scenario: Fully covered pack
- **WHEN** every primitive a pack uses is implemented
- **THEN** the report SHALL state full coverage explicitly

### Requirement: Malformed packs fail with a specific reason

A pack that cannot be loaded SHALL produce a message naming the file, the failure kind, and the location in the file, and SHALL leave any previously loaded pack running.

#### Scenario: Truncated file
- **WHEN** a pack file is truncated mid-chunk
- **THEN** the loader SHALL report truncation and the offset
- **AND** the previously loaded engine SHALL continue to play
