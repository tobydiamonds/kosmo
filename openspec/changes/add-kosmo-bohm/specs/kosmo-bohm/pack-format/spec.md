## Purpose

Defines the `KPAK` container: the on-card file that carries a complete sound engine — its DSP graph, memory requirements, parameter descriptors and display icon — so that new engines ship as data files without a firmware update.

## ADDED Requirements

### Requirement: Container structure

A pack SHALL be a single file composed of a fixed magic identifier followed by a tree of length-prefixed, tagged chunks. Each chunk's length field SHALL include its own header, so that a reader can traverse a sibling list without interpreting any chunk it does not recognise.

#### Scenario: Reader skips an unknown chunk
- **WHEN** the loader encounters a chunk whose tag it does not recognise
- **THEN** it SHALL advance by that chunk's declared length and continue
- **AND** it SHALL NOT reject the pack

#### Scenario: Chunk length overruns its parent
- **WHEN** a chunk's declared length would extend past the end of its parent chunk or the file
- **THEN** the loader SHALL reject the pack and report a malformed-container error

### Requirement: Format version gating

A pack SHALL declare a format version. The firmware SHALL refuse to load a pack whose version it does not implement, and SHALL report which version the pack requires.

#### Scenario: Pack is newer than firmware
- **WHEN** a pack declares a format version higher than the firmware supports
- **THEN** the firmware SHALL decline to load it and display the required version
- **AND** the previously loaded engine SHALL continue running

### Requirement: Memory budget declaration

A pack SHALL declare, up front, the byte size it requires in each of the three memory arenas (scratch, persistent state, and bulk table storage). The loader SHALL validate these against available memory before allocating or reading any graph data.

#### Scenario: Pack exceeds available memory
- **WHEN** a pack declares a bulk-storage requirement larger than the hardware provides
- **THEN** the loader SHALL decline the pack and report which arena was exceeded
- **AND** it SHALL NOT have modified any arena contents

### Requirement: Memory initialisation records

A pack SHALL carry records that populate arena contents before the graph runs: a copy record (arena, destination offset, length, payload) and a zero-fill record (arena, destination offset, length) that carries no payload. Every record's destination range MUST lie entirely within that arena's declared size.

#### Scenario: Initialisation record is out of bounds
- **WHEN** a record's destination offset plus length exceeds its arena's declared size
- **THEN** the loader SHALL reject the pack
- **AND** report the offending record

#### Scenario: Large table is zero-filled rather than shipped
- **WHEN** a pack reserves bulk storage that the user fills later with their own wavetables
- **THEN** it SHALL declare that region with a zero-fill record and ship no payload for it

### Requirement: Graph encoding with typed operands

A pack SHALL encode its DSP graph as an ordered node list. Each node SHALL identify its primitive and carry its operands. Every node SHALL be preceded by an operand type descriptor, or reference one from a descriptor table in the pack, such that a reader can determine each operand's kind (immediate, buffer reference, or nested child) **without** knowledge of the primitive's implementation.

#### Scenario: Host tool validates a pack it has no engine for
- **WHEN** a host-side tool reads a pack containing a primitive it does not implement
- **THEN** it SHALL still parse the full node list, operand kinds and buffer references
- **AND** it SHALL report which primitives are unimplemented without failing to parse

#### Scenario: Node operand count disagrees with its descriptor
- **WHEN** a node's payload length does not match the operand count and widths its descriptor declares
- **THEN** the loader SHALL reject the pack and name the node index

### Requirement: Buffer references are arena-relative

A buffer operand SHALL be expressed as an arena identifier, a byte offset within that arena, and a byte length. A pack SHALL NOT contain absolute addresses. The loader SHALL verify every buffer reference lies within its declared arena before the graph is permitted to run.

#### Scenario: Every reference is bounds-checked at load
- **WHEN** a pack is loaded
- **THEN** the loader SHALL validate all buffer references and reject the pack if any falls outside its arena
- **AND** no bounds checking SHALL be required during audio processing

### Requirement: Macro bindings

A pack SHALL declare which of the fixed macro slots it uses, and for each, the control buffer the macro writes to plus a default value. A slot the pack does not use SHALL be marked unused, and the corresponding panel control SHALL have no effect on that engine.

#### Scenario: Engine uses fewer macros than the panel provides
- **WHEN** a loaded pack marks a macro slot unused
- **THEN** turning that panel control SHALL NOT alter the audio
- **AND** the display SHALL indicate the control is inactive for this engine

### Requirement: Self-describing stepped parameters

A pack SHALL declare each of its menu-driven parameters with: a stable identifier, the number of discrete steps, a default step, the control buffer it drives, and a display label for every step. The firmware SHALL render and format these labels without any engine-specific knowledge.

#### Scenario: Firmware displays a parameter it has never seen
- **WHEN** a pack declares a parameter with twelve steps labelled as frequencies
- **THEN** the panel SHALL offer exactly twelve positions
- **AND** the display SHALL show the pack's own label text for the selected step

#### Scenario: Label count disagrees with step count
- **WHEN** a parameter declares N steps but supplies a different number of labels
- **THEN** the loader SHALL reject the pack

### Requirement: Display icon

A pack SHALL carry a 128×64 single-bit icon shown when the engine is selected.

#### Scenario: Engine selected
- **WHEN** the user selects an engine
- **THEN** its icon SHALL be displayed

### Requirement: Packs are independent of Bohm's format

`KPAK` SHALL NOT reuse the magic identifier, chunk tags, primitive identifiers or parameter identifiers of Ohmforce's OIFF format, and SHALL NOT embed audio content originating from Ohmforce packs.

#### Scenario: Attempting to load a foreign pack
- **WHEN** a file using another vendor's container format is placed on the card
- **THEN** the firmware SHALL not recognise it as a pack and SHALL ignore it
