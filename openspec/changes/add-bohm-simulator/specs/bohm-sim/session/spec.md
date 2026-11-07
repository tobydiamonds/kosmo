## Purpose

Holds the performance state the panel drives: 32 programs of up to 16 steps, the three run modes, how recalled values interact with on-screen control positions, and how a session is persisted and transferred.

## ADDED Requirements

### Requirement: Behaviour matches the hardware specification

Program, step, run-mode, knob-recall, snapshot and randomisation behaviour SHALL match the corresponding requirements of the `kosmo-bohm/sequencer` capability, so that interaction validated in the simulator transfers to firmware without reinterpretation.

#### Scenario: Divergence is surfaced
- **WHEN** the simulator cannot implement a hardware requirement as specified
- **THEN** the divergence SHALL be recorded as an open question in the module's functional doc
- **AND** SHALL NOT be resolved by silently choosing different behaviour

### Requirement: Programs and steps

The session SHALL hold 32 programs, each with between 1 and 16 steps, where a step is a complete snapshot of the selected engine and every parameter value.

#### Scenario: Step recall
- **WHEN** a step is recalled
- **THEN** its engine SHALL be loaded if not current
- **AND** every stored parameter value SHALL be applied

#### Scenario: Shortening a program
- **WHEN** a program's step count is reduced
- **THEN** playback SHALL wrap at the new length
- **AND** data for the removed steps SHALL be retained in case the length is increased again

### Requirement: Three run modes

Studio mode SHALL apply control changes immediately and not sequence. Song mode SHALL advance through steps in order on each trigger. Jam mode SHALL allow the next step to be chosen freely and apply it at the next trigger.

#### Scenario: Studio is immediate
- **WHEN** a control is moved in Studio mode
- **THEN** the change SHALL take effect at the next processing block
- **AND** no step SHALL advance

#### Scenario: Song advances on trigger
- **WHEN** a trigger arrives in Song mode
- **THEN** the current step SHALL sound and the next SHALL become pending

#### Scenario: Jam cues rather than jumps
- **WHEN** a different step is selected in Jam mode
- **THEN** it SHALL be cued
- **AND** SHALL take effect at the next trigger, not immediately

### Requirement: Knob recall modes

Each program SHALL declare one of three recall behaviours. Latch SHALL use the stored value and ignore the on-screen control until it is moved. Relative SHALL offset the stored value by the control's displacement from centre, clamped to range. Override SHALL ignore the stored value and use the control position.

#### Scenario: Latch
- **WHEN** a step is recalled in Latch mode and a control's position differs from the stored value
- **THEN** the stored value SHALL apply
- **AND** the control SHALL take over only once moved

#### Scenario: Relative clamps
- **WHEN** a Relative-mode offset would push a value past its range
- **THEN** the result SHALL be clamped to the valid range

#### Scenario: Override
- **WHEN** a step is recalled in Override mode
- **THEN** the control's position SHALL determine the value

### Requirement: Snapshot capture

The user SHALL be able to capture the current state into the selected step in one deliberate action, with confirmation required to overwrite a populated step.

#### Scenario: Capture into an empty step
- **WHEN** the user captures with an empty step selected
- **THEN** the current engine and all parameter values SHALL be stored
- **AND** the capture SHALL be confirmed on screen

#### Scenario: Capture over a populated step
- **WHEN** the target step already holds data
- **THEN** confirmation SHALL be required before overwriting

### Requirement: Randomisation with selectable scope

Randomisation SHALL be available with a scope that can exclude the Performer section, SHALL keep values within each parameter's declared range, and SHALL not exceed the output level limit.

#### Scenario: Performer excluded
- **WHEN** randomisation runs with the Performer excluded
- **THEN** Performer parameter values SHALL be unchanged
- **AND** Voice and Groove values SHALL be randomised within range

### Requirement: Session persists across reloads

The session SHALL survive a page reload or application restart without explicit user action.

#### Scenario: Reload
- **WHEN** the application is reloaded
- **THEN** all programs, steps, the current mode and the selected engine SHALL be restored

#### Scenario: Persistence unavailable
- **WHEN** local persistence is unavailable or cleared
- **THEN** the application SHALL start from defaults without error
- **AND** SHALL indicate that the previous session could not be restored

### Requirement: Sessions are exportable and importable

A complete session SHALL be exportable to a single human-readable file and importable from one, so sessions can be version-controlled, shared, and compared against firmware behaviour.

#### Scenario: Round trip
- **WHEN** a session is exported and then imported into a fresh instance
- **THEN** every program, step and parameter value SHALL be identical

#### Scenario: Import of an incompatible file
- **WHEN** a file of the wrong kind or version is imported
- **THEN** the import SHALL be rejected with a reason
- **AND** the existing session SHALL be left intact

### Requirement: Engine references survive a missing pack

A session referencing an engine whose pack is not present SHALL load without data loss and SHALL report which packs are missing.

#### Scenario: Missing pack on import
- **WHEN** an imported session names an engine not in the nominated directory
- **THEN** the session SHALL load with that step marked unresolved
- **AND** the missing pack name SHALL be reported
- **AND** the step's stored parameter values SHALL be retained
