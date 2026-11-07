## Purpose

Presents the proposed 400 × 200 mm Kosmo control surface on screen at true relative proportions, so the panel layout can be judged and the interaction design tested before any PCB is ordered.

## ADDED Requirements

### Requirement: Panel geometry is dimensionally faithful

The on-screen panel SHALL reproduce the physical layout from the `add-kosmo-bohm` design at true relative proportions, including overall aspect ratio, zone boundaries, and control pitch, so that spacing judgements made on screen carry to the physical panel.

#### Scenario: Aspect ratio preserved
- **WHEN** the panel is displayed at any window size
- **THEN** its aspect ratio SHALL remain that of a 400 × 200 mm panel
- **AND** controls SHALL retain their relative positions and sizes

#### Scenario: Dimensions readable
- **WHEN** the user enables dimension display
- **THEN** each control's position and diameter SHALL be shown in millimetres
- **AND** the values SHALL be exportable for use in panel artwork

### Requirement: Full control inventory is present

The panel SHALL present every control the `kosmo-bohm/control-surface` capability requires: the Voice, Groove, Performer and Master pot groups, three discrete FX-type selectors, the channel-routing selector, four assignable controls, 16 step buttons with indicators, the transport and function buttons, the modifier, and the display area.

#### Scenario: Every always-present parameter is reachable
- **WHEN** the user wants to change any parameter that exists for all engines
- **THEN** a dedicated on-screen control SHALL exist for it
- **AND** no menu navigation SHALL be required

#### Scenario: No encoder
- **WHEN** the panel is displayed
- **THEN** it SHALL NOT present a navigation encoder or a menu tree

### Requirement: Controls are operable with mouse and keyboard

A pot SHALL respond to click-and-drag with a fine-adjust modifier, and SHALL support reset to default. The trigger SHALL be operable from the keyboard.

#### Scenario: Dragging a pot
- **WHEN** the user drags vertically on a pot
- **THEN** its value SHALL change proportionally to the drag distance
- **AND** holding the fine-adjust modifier SHALL reduce the rate

#### Scenario: Keyboard trigger
- **WHEN** the user presses and holds the designated trigger key
- **THEN** the voice SHALL be gated for as long as the key is held

#### Scenario: Reset to default
- **WHEN** the user invokes reset on a control
- **THEN** it SHALL return to the value the loaded pack declares as default

### Requirement: Stepped parameters quantise to the pack's own step count

A control bound to a stepped parameter SHALL offer exactly the number of positions the loaded pack declares, SHALL display that pack's label for the current step, and SHALL apply hysteresis at step boundaries.

#### Scenario: Step count varies by engine
- **WHEN** one engine declares eleven steps for a parameter and another twenty-three
- **THEN** the control SHALL offer eleven positions for the first and twenty-three for the second

#### Scenario: Label shown on change
- **WHEN** the user moves a stepped control
- **THEN** the pack's label for the selected step SHALL be displayed

#### Scenario: No oscillation at a boundary
- **WHEN** a control is left at a step boundary
- **THEN** the selected step SHALL NOT alternate

### Requirement: Assignable controls are named from the pack

The four assignable controls SHALL be bound to the loaded engine's model-specific parameters and labelled with the names the pack supplies. An assignable with no target SHALL be shown as unassigned and SHALL have no effect.

#### Scenario: Engine with model parameters
- **WHEN** an engine declaring model-specific parameters is loaded
- **THEN** each assignable SHALL show its bound parameter's name

#### Scenario: Engine without model parameters
- **WHEN** an engine declaring none is loaded
- **THEN** all four assignables SHALL be shown unassigned
- **AND** operating them SHALL NOT change the audio

### Requirement: Inactive controls are visibly inactive

A control whose macro slot the loaded engine does not bind SHALL be visually distinguishable from an active one, and operating it SHALL have no audible effect.

#### Scenario: Engine binding a subset of macros
- **WHEN** an engine leaves macro slots unbound
- **THEN** the corresponding controls SHALL be rendered as inactive
- **AND** the interface SHALL explain why on request

### Requirement: Controls affected by unimplemented primitives are marked

Where a control's value feeds a part of the graph containing an unimplemented primitive, the panel SHALL mark that control so the user knows its effect is not faithfully reproduced.

#### Scenario: Control feeding an unimplemented node
- **WHEN** a parameter's control buffer is consumed by a node whose primitive is not implemented
- **THEN** that control SHALL carry a fidelity warning marker
- **AND** the marker SHALL name the unimplemented primitive on request

### Requirement: Display area behaves as the hardware display would

The on-screen display area SHALL be 128 × 64 in its own coordinate space and SHALL show only what the hardware display is specified to show: engine name and icon, assignable names, transient parameter feedback with timeout, and the current mode and program.

#### Scenario: Icon rendered
- **WHEN** an engine is selected
- **THEN** its 128 × 64 icon from the pack SHALL be rendered in the display area

#### Scenario: Transient feedback times out
- **WHEN** the user moves a stepped parameter and then stops
- **THEN** the display SHALL show that parameter and value
- **AND** SHALL revert to its default view after a timeout

#### Scenario: Panel remains usable without the display
- **WHEN** the display area is hidden
- **THEN** every always-present parameter SHALL remain controllable

### Requirement: Step indicators distinguish content from position

Step indicators SHALL distinguish a step that holds data from the step currently sounding, and from the step selected for editing.

#### Scenario: Three states visible
- **WHEN** the sequencer is running over a program with some steps populated
- **THEN** the sounding step, the populated steps and the selected step SHALL each be visually distinct

### Requirement: Secondary functions use an explicit modifier

Secondary functions SHALL be reached by holding a single visible modifier control, never by timed gestures such as double-clicks or long presses.

#### Scenario: Modifier held
- **WHEN** the user holds the modifier and activates a control
- **THEN** that control's secondary function SHALL be invoked
- **AND** the panel SHALL indicate the modifier is active

### Requirement: Layout is adjustable for evaluation

The zone layout SHALL be defined in data rather than hard-coded, so an alternative arrangement can be tried and compared without changing application code.

#### Scenario: Trying an alternative layout
- **WHEN** the user supplies an alternative layout definition
- **THEN** the panel SHALL render it with the same controls and behaviour
- **AND** switching between layouts SHALL preserve all parameter values
