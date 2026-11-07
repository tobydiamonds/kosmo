## Purpose

Defines MIDI input behaviour, which is this instrument's modulation path in place of the control voltage inputs that the target rack cannot provide. It carries triggering, velocity, pitch, parameter modulation, tempo sync and program selection.

## ADDED Requirements

### Requirement: MIDI input is present and channel-filtered

The module SHALL accept MIDI input and SHALL respond only to messages on a user-selected channel, or on all channels when configured to do so.

#### Scenario: Message on another channel
- **WHEN** a note-on arrives on a channel other than the selected one, with omni disabled
- **THEN** the module SHALL ignore it

#### Scenario: Omni mode
- **WHEN** the module is set to respond on all channels
- **THEN** it SHALL act on notes regardless of channel

### Requirement: Note-on triggers the voice with velocity

A note-on message SHALL trigger the voice. The message's velocity SHALL set the VELOCITY parameter for that hit, scaled across the parameter's full range.

#### Scenario: Velocity affects level
- **WHEN** two note-on messages arrive with velocities 32 and 127
- **THEN** the second hit SHALL be louder than the first
- **AND** the difference SHALL follow the same mapping as the VELOCITY control

#### Scenario: Note-on with velocity zero
- **WHEN** a note-on with velocity 0 arrives
- **THEN** it SHALL be treated as a note-off rather than a trigger

### Requirement: Note number sets pitch

The note number SHALL set the voice pitch, with a user-configurable reference note mapping to the engine's base pitch and a configurable number of semitones per note.

#### Scenario: Pitch tracking
- **WHEN** notes one octave apart arrive
- **THEN** the resulting fundamental frequencies SHALL differ by one octave
- **AND** the result SHALL be clamped to the engine's declared pitch range

#### Scenario: Pitch tracking disabled
- **WHEN** note-to-pitch tracking is switched off
- **THEN** all notes SHALL sound at the pitch set by the PITCH control

### Requirement: Note-off releases the gate

A note-off SHALL end the gate, so that a held note sustains and its release begins the decay, matching the behaviour of the manual trigger button and the external gate input.

#### Scenario: Held note
- **WHEN** a note is held for longer than the attack phase
- **THEN** the envelope SHALL hold at its sustain level until the note-off
- **AND** the decay SHALL begin on note-off

#### Scenario: Overlapping notes
- **WHEN** a second note-on arrives while a previous note is still held
- **THEN** the voice SHALL retrigger
- **AND** the gate SHALL remain open until the last held note is released

### Requirement: Control change modulates parameters

Control change messages SHALL be mappable to any parameter the loaded engine exposes, including stepped parameters, which SHALL quantise to their declared step count.

#### Scenario: CC drives a continuous parameter
- **WHEN** a mapped control change sweeps from 0 to 127
- **THEN** the target parameter SHALL sweep across its full range
- **AND** the change SHALL be interpolated so no audible step occurs

#### Scenario: CC drives a stepped parameter
- **WHEN** a mapped control change targets a parameter declaring 11 steps
- **THEN** the incoming 0–127 range SHALL map onto exactly 11 values

#### Scenario: Unmapped control change
- **WHEN** a control change arrives with no mapping
- **THEN** it SHALL be ignored and SHALL NOT disturb any parameter

### Requirement: MIDI mappings are learnable and persistent

The user SHALL be able to assign a control change to a parameter by moving the physical control and sending the message, and such assignments SHALL survive a power cycle.

#### Scenario: Learning a mapping
- **WHEN** the user enters learn mode, moves a parameter control, and sends a control change
- **THEN** that control change SHALL be bound to that parameter
- **AND** the binding SHALL be present after a power cycle

#### Scenario: Reassigning a control change
- **WHEN** a control change already bound to one parameter is learned onto another
- **THEN** the previous binding SHALL be replaced and the change reported

### Requirement: MIDI clock drives tempo

MIDI clock, start, stop and continue SHALL be able to act as the tempo and transport source for the Groove taps and the sequencer, selectable against the gate clock input and the internal clock.

#### Scenario: External MIDI clock
- **WHEN** MIDI clock is selected as the source and clock messages are received
- **THEN** tap timing and sequencer advance SHALL follow that tempo

#### Scenario: Start and stop
- **WHEN** a MIDI start is received
- **THEN** the sequencer SHALL begin from the program's first step
- **AND** a MIDI stop SHALL halt advance without clearing the current step

#### Scenario: Clock source lost
- **WHEN** the selected clock source stops sending for longer than a defined timeout
- **THEN** the system SHALL hold its last tempo rather than stalling or racing
- **AND** SHALL indicate that the clock is absent

### Requirement: Program change selects programs and engines

Program change messages SHALL select either a stored program or an engine, according to a user setting.

#### Scenario: Program change selects a program
- **WHEN** program change 5 arrives and the setting targets programs
- **THEN** program 5 SHALL become current

#### Scenario: Program change out of range
- **WHEN** a program change names an index with no stored program or no pack on the card
- **THEN** the current selection SHALL be retained
- **AND** the condition SHALL be reported on the display

### Requirement: MIDI handling never blocks audio

MIDI parsing and the actions it triggers SHALL NOT cause an audio block to miss its deadline.

#### Scenario: Dense MIDI traffic
- **WHEN** the module receives a sustained burst of control change messages
- **THEN** audio SHALL continue without dropouts or overruns
- **AND** parameter updates MAY be coalesced to the block rate
