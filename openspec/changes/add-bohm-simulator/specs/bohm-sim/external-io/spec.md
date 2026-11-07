## Purpose

Connects the simulator to the outside world the way the hardware will be connected: MIDI input from the rack's sequencer, simulated gate inputs, audio output device selection, and audio file import and export.

## ADDED Requirements

### Requirement: MIDI input mapping matches the hardware specification

MIDI input SHALL be mapped exactly as the `kosmo-bohm/midi-control` capability requires: note-on triggers the voice with velocity driving the velocity parameter, note number sets pitch subject to a configurable reference note and scaling, note-off releases the gate, control changes modulate mapped parameters, clock and transport drive tempo, and program change selects programs or engines.

#### Scenario: Note-on with velocity
- **WHEN** note-on messages arrive with differing velocities
- **THEN** the velocity parameter SHALL follow them over its full range

#### Scenario: Note-on with velocity zero
- **WHEN** a note-on with velocity zero arrives
- **THEN** it SHALL be treated as a note-off

#### Scenario: Held note sustains
- **WHEN** a note is held beyond the attack phase
- **THEN** the envelope SHALL hold at sustain until note-off

#### Scenario: Divergence from the hardware spec is surfaced
- **WHEN** a hardware MIDI requirement cannot be met in the browser environment
- **THEN** the limitation SHALL be reported in the interface and recorded as an open question
- **AND** SHALL NOT be substituted with different behaviour silently

### Requirement: MIDI device and channel selection

The user SHALL be able to choose among available MIDI inputs and set the receive channel or omni.

#### Scenario: Device list
- **WHEN** MIDI access is granted
- **THEN** all available input ports SHALL be listed and selectable

#### Scenario: Channel filtering
- **WHEN** a specific channel is selected
- **THEN** messages on other channels SHALL be ignored

#### Scenario: Device connected or removed while running
- **WHEN** a MIDI device is attached or detached during a session
- **THEN** the device list SHALL update
- **AND** audio SHALL continue uninterrupted

### Requirement: MIDI unavailability degrades gracefully

Where MIDI access is unavailable or refused, the simulator SHALL remain fully usable through on-screen controls.

#### Scenario: MIDI access refused
- **WHEN** the user declines MIDI access or the environment does not provide it
- **THEN** the simulator SHALL state that MIDI is unavailable
- **AND** all panel controls, the trigger and the sequencer SHALL continue to work

### Requirement: MIDI learn with persistence

The user SHALL be able to bind a control change to a parameter by moving the parameter's control and sending the message, and bindings SHALL persist with the session.

#### Scenario: Learning a binding
- **WHEN** the user enters learn mode, moves a control, and sends a control change
- **THEN** that control change SHALL be bound to that parameter
- **AND** the binding SHALL be present after a reload

#### Scenario: Rebinding
- **WHEN** a control change already bound is learned onto a different parameter
- **THEN** the previous binding SHALL be replaced and the change reported

### Requirement: Simulated gate inputs

The simulator SHALL provide on-screen trigger and clock inputs that behave as the hardware's 5 V gate inputs do, including gate length.

#### Scenario: Gate length honoured
- **WHEN** the on-screen trigger is held
- **THEN** the envelope SHALL sustain for the hold duration
- **AND** release SHALL begin the decay

#### Scenario: Clock source selection
- **WHEN** the user selects among the internal clock, the simulated clock input and MIDI clock
- **THEN** tap timing and sequencer advance SHALL follow the selected source

#### Scenario: Clock source stops
- **WHEN** the selected external clock stops for longer than a timeout
- **THEN** the last tempo SHALL be held
- **AND** the absence SHALL be indicated

### Requirement: Audio output device selection and level

The user SHALL be able to choose the audio output device where the environment permits, set a master output level, and see when the output is clipping.

#### Scenario: Clipping indicated
- **WHEN** the output signal exceeds full scale
- **THEN** a clipping indicator SHALL be shown
- **AND** it SHALL persist long enough to be noticed

#### Scenario: Output device change
- **WHEN** the user selects a different output device
- **THEN** audio SHALL resume on that device
- **AND** the engine state SHALL be unchanged

### Requirement: Audio input for the Performer section

The user SHALL be able to feed the Performer section's stereo input from either an audio file or a live input device, so ducking and the Performer effects can be heard working on real material.

#### Scenario: File as sidechain source
- **WHEN** the user loads an audio file as the input source and starts it
- **THEN** that audio SHALL feed the Performer input
- **AND** ducking SHALL be audible against the triggered voice

#### Scenario: Mono source normalled
- **WHEN** a mono source is supplied
- **THEN** it SHALL feed both input channels, matching the hardware's input normalling

#### Scenario: No input source
- **WHEN** no input source is selected
- **THEN** the Performer input SHALL be silent
- **AND** the rest of the signal path SHALL be unaffected

### Requirement: Audio export

The user SHALL be able to export rendered audio and extracted pack content as WAV files to a location they choose.

#### Scenario: Render exported
- **WHEN** the user exports a render
- **THEN** a WAV file SHALL be written at the engine's processing rate
- **AND** the file's sample rate and length SHALL be reported

#### Scenario: Export location refused
- **WHEN** the chosen location cannot be written
- **THEN** the failure SHALL be reported with its reason
- **AND** no partial file SHALL be left behind

### Requirement: Backend file access is confined

The backend SHALL serve only the user-nominated pack directory and the user-chosen export location, and SHALL reject paths outside them.

#### Scenario: Path traversal attempt
- **WHEN** a request names a path outside the nominated directories
- **THEN** it SHALL be rejected
- **AND** no file outside those directories SHALL be read or written
