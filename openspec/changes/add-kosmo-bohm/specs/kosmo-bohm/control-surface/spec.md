## Purpose

Defines the physical control surface that replaces Bohm's single-encoder menu system: which parameters get dedicated controls, how stepped parameters are quantised, how model-specific parameters are assigned, and what remains on the display.

## ADDED Requirements

### Requirement: Always-present parameters have dedicated controls

Every parameter that exists for all engines SHALL have its own physical control. Reaching such a parameter SHALL NOT require entering a menu, holding a modifier, or turning a navigation encoder.

The always-present set SHALL comprise:

| section | parameters |
|---|---|
| Voice | PITCH, CURVE, ATTACK, SUSTAIN, LENGTH, COLOR, TRS DECAY, TRS TONE, FX AMOUNT, VELOCITY |
| Groove | TAP 2, TAP 3, TAP 4, LENGTH, PITCH, COLOR, FX AMOUNT, STEREO, VOL |
| Performer | DUCK, FX AMOUNT, DJ RESO, IN VOL, PERF MAX, STEREO, VOL |
| Master | LS FREQ, LS GAIN, PK FREQ, PK GAIN, PK Q, HS FREQ, HS GAIN, DUCK TIME, DUCK SMTH, DUCK BS, PAN B, MASTER VOL |

#### Scenario: Adjusting the equaliser
- **WHEN** the user wants to change the peak band's frequency
- **THEN** a dedicated PK FREQ control SHALL be available on the panel
- **AND** no mode change or menu navigation SHALL be required

#### Scenario: Two parameters adjusted at once
- **WHEN** the user turns two different parameter controls simultaneously
- **THEN** both changes SHALL take effect

### Requirement: Enumerated type parameters use discrete selectors

A parameter whose values are a short fixed list of named types SHALL be controlled by a discrete selector with one physical position per value, so the current selection is readable without the display. This SHALL apply to Voice FX type (7 values), Groove FX type (4 values), Performer FX type (5 values), and the Performer channel routing (3 values).

#### Scenario: Current FX type is visible at a glance
- **WHEN** the module is powered on with a Voice FX type already selected
- **THEN** the selector's physical position SHALL indicate the active type
- **AND** the display SHALL NOT be required to determine it

### Requirement: Stepped parameters quantise to their own step count

A continuous control bound to a stepped parameter SHALL quantise to exactly the number of steps that the loaded pack declares for that parameter, and SHALL display the pack's label for the selected step. The number of steps MAY differ between engines for the same control.

#### Scenario: Step count differs between engines
- **WHEN** one engine declares a parameter with 11 steps and another declares 23 for the same control
- **THEN** the control SHALL resolve to 11 positions for the first and 23 for the second
- **AND** each SHALL show that pack's own labels

#### Scenario: Quantisation does not flicker at a boundary
- **WHEN** a control rests near the boundary between two steps
- **THEN** the selected step SHALL NOT oscillate
- **AND** hysteresis SHALL be applied so a step change requires deliberate movement

### Requirement: Model-specific parameters use assignable controls

Parameters that exist only for particular engines SHALL be mapped to a bank of at least four assignable controls. The display SHALL name each assignable control's current target. An assignable control with no target for the loaded engine SHALL have no audible effect.

#### Scenario: Engine with four model parameters
- **WHEN** an engine declaring four model-specific parameters is loaded
- **THEN** all four assignable controls SHALL be bound
- **AND** the display SHALL show each control's parameter name

#### Scenario: Engine with no model parameters
- **WHEN** an engine declaring no model-specific parameters is loaded
- **THEN** the assignable controls SHALL be shown as unassigned
- **AND** moving them SHALL NOT change the audio

### Requirement: Control resolution and conditioning

Continuous controls SHALL be read at no less than 12 bits of usable resolution after noise rejection, and SHALL be smoothed so that a stationary control produces a stable value. Buttons SHALL be debounced.

#### Scenario: Stationary control is stable
- **WHEN** a control is left untouched
- **THEN** its reported value SHALL NOT drift or dither audibly
- **AND** no parameter change SHALL be emitted

#### Scenario: Control is swept quickly
- **WHEN** a control is swept from one extreme to the other in under 200 ms
- **THEN** the parameter SHALL follow without audible stepping or lag beyond one block

### Requirement: Control scan rate

All controls SHALL be scanned at a rate that makes the surface feel immediate, and no slower than 1 kHz for the full surface.

#### Scenario: Button press latency
- **WHEN** the user presses the manual trigger button
- **THEN** the voice SHALL sound within 2 ms of the press

### Requirement: Manual trigger

A dedicated button SHALL trigger the voice. Holding it SHALL behave as a sustained gate, matching the behaviour of an external gate input.

#### Scenario: Button held
- **WHEN** the trigger button is held down
- **THEN** the envelope SHALL hold at its sustain level
- **AND** releasing the button SHALL begin the decay phase

### Requirement: Display shows what the panel cannot

The display SHALL show the selected engine's name and icon, the names and values of the assignable controls, the value and label of the most recently moved stepped parameter, and the current run mode and program. It SHALL NOT be the only means of reaching any always-present parameter.

#### Scenario: Parameter feedback on move
- **WHEN** the user moves a stepped parameter control
- **THEN** the display SHALL show that parameter's name and its current step label
- **AND** SHALL revert to its default view after a timeout

#### Scenario: Display failure degrades gracefully
- **WHEN** the display is disconnected or fails
- **THEN** all always-present parameters SHALL remain fully controllable
- **AND** audio SHALL be unaffected

### Requirement: LED feedback

Illuminated indicators SHALL show sequencer step positions and playback position, the trigger state, and whether the Performer effect is active.

#### Scenario: Playback position
- **WHEN** the sequencer is running
- **THEN** the LED of the currently sounding step SHALL be distinguishable from steps that merely contain data

### Requirement: Secondary functions use an explicit modifier

Where a control carries a secondary function, it SHALL be reached by holding a single clearly labelled modifier button. Secondary functions SHALL NOT be reached by timed gestures such as double-clicks or long presses on parameter controls.

#### Scenario: Secondary function
- **WHEN** the user holds the modifier and presses a step button
- **THEN** that button's secondary function SHALL be invoked
- **AND** releasing the modifier SHALL restore primary behaviour
