## Purpose

Defines the program and step system that lets a performer store and recall complete sound snapshots, and the three run modes that determine how steps are advanced during playback.

## ADDED Requirements

### Requirement: Programs and steps

The system SHALL store 32 programs. Each program SHALL contain between 1 and 16 steps. A step SHALL be a complete snapshot: the selected engine plus the value of every parameter and control position.

#### Scenario: Recalling a step
- **WHEN** a step is recalled
- **THEN** the engine it names SHALL be loaded if not already current
- **AND** every stored parameter value SHALL be applied

#### Scenario: Program length changed
- **WHEN** a program's step count is reduced
- **THEN** playback SHALL wrap at the new length
- **AND** the data of the removed steps SHALL be retained in case the length is increased again

### Requirement: Step buttons address steps directly

Each of the 16 steps SHALL have a dedicated button. Pressing a step button SHALL select that step for editing, and in performance SHALL cue or jump to it according to the active run mode.

#### Scenario: Direct step selection
- **WHEN** the user presses step button 7
- **THEN** step 7 SHALL become the selected step
- **AND** no navigation through intervening steps SHALL be required

#### Scenario: Step button beyond program length
- **WHEN** the user presses a step button whose index exceeds the program's step count
- **THEN** the system SHALL either extend the program to that length or reject the press, and SHALL indicate which occurred

### Requirement: Three run modes

The system SHALL provide three run modes. **Studio** applies parameter changes immediately and does not sequence. **Song** advances through a program's steps in order on each trigger. **Jam** holds the program's steps as a set from which the next step is chosen freely.

#### Scenario: Studio mode is immediate
- **WHEN** the module is in Studio mode and a control is moved
- **THEN** the change SHALL take effect on the next block
- **AND** no step SHALL be advanced

#### Scenario: Song mode advances on trigger
- **WHEN** the module is in Song mode and a trigger arrives
- **THEN** the current step SHALL sound
- **AND** the next step in order SHALL be preloaded

#### Scenario: Jam mode cues without advancing
- **WHEN** the module is in Jam mode and the user selects a different step
- **THEN** that step SHALL be cued
- **AND** it SHALL take effect at the next trigger rather than immediately

### Requirement: Step preloading

In Song and Jam modes the system SHALL preload the next step's engine before it is needed, so that a step change does not introduce a gap.

#### Scenario: Consecutive steps use different engines
- **WHEN** two adjacent steps name different engines
- **THEN** advancing between them SHALL not drop a trigger or produce silence where a sound was expected

### Requirement: Knob recall modes

Each program SHALL declare how physical control positions interact with recalled step values, with three options. **Latch**: the stored value is used and the physical control is ignored until moved. **Relative**: the physical control offsets the stored value. **Override**: the stored value is ignored and the physical control governs.

#### Scenario: Latch mode
- **WHEN** a step is recalled in Latch mode and a control's physical position differs from the stored value
- **THEN** the stored value SHALL be used
- **AND** the control SHALL take over only once the user moves it

#### Scenario: Relative mode
- **WHEN** a step is recalled in Relative mode
- **THEN** the effective value SHALL be the stored value offset by the control's displacement from its centre
- **AND** the result SHALL be clamped to the parameter's valid range

#### Scenario: Override mode
- **WHEN** a step is recalled in Override mode
- **THEN** the control's physical position SHALL determine the value regardless of what was stored

### Requirement: Snapshot capture

The user SHALL be able to capture the current state into the selected step with a single deliberate action.

#### Scenario: Capturing a snapshot
- **WHEN** the user performs the snapshot action with step 3 selected
- **THEN** the current engine and all parameter values SHALL be written to step 3
- **AND** the display SHALL confirm the capture

#### Scenario: Capture over an existing step
- **WHEN** the snapshot action targets a step that already holds data
- **THEN** the system SHALL require confirmation before overwriting

### Requirement: Randomisation with selectable scope

The system SHALL offer randomisation of engine parameters, with a selectable scope that can exclude the Performer section.

#### Scenario: Randomise excluding Performer
- **WHEN** randomisation is invoked with Performer excluded
- **THEN** voice and Groove parameters SHALL be randomised
- **AND** every Performer parameter SHALL retain its value

#### Scenario: Randomisation stays musical
- **WHEN** randomisation is invoked
- **THEN** resulting parameter values SHALL lie within each parameter's declared range
- **AND** the output SHALL not exceed the output level limit

### Requirement: Follow actions in Song mode

A program in Song mode SHALL declare what happens when its last step completes: loop to the start, stop, or continue into another program.

#### Scenario: Loop
- **WHEN** a program declaring loop reaches its last step and receives another trigger
- **THEN** playback SHALL continue from step 1

#### Scenario: Chain to another program
- **WHEN** a program declaring a follow-on program completes
- **THEN** the named program SHALL become current and begin at its first step

### Requirement: Programs persist across power cycles

Programs, step snapshots and their settings SHALL survive loss of power without explicit user action beyond the capture itself.

#### Scenario: Power cycle
- **WHEN** the module is powered off and on again
- **THEN** all captured programs and steps SHALL be present
- **AND** the module SHALL return to the run mode it was in

### Requirement: Backup and restore

The user SHALL be able to write all programs and settings to the memory card as a single file, and restore from it.

#### Scenario: Backup
- **WHEN** the user invokes backup
- **THEN** all programs and settings SHALL be written to the card as one file
- **AND** the display SHALL confirm success or report the failure reason

#### Scenario: Restore replaces current state
- **WHEN** the user invokes restore
- **THEN** the system SHALL require confirmation
- **AND** on confirmation SHALL replace all programs and settings with the file's contents
