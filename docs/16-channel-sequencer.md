# 16-Channel MIDI Sequencer — Functional Documentation

**Controller:** Teensy 4.1
**Case:** 2 — its own enclosure, with 3 rack-mounted synths
**Control link:** **Asynchronous serial + ground from the Song Manager** *(decided 2026-10-03; protocol unspecified)*. This module is **not on Case 1's I2C bus** — see [Inter-Case Interconnect](inter-case-interconnect.md). The previously proposed I2C slave address 11 is **moot**.
**Clock:** External **+5 V** 24 PPQN input on the CLOCK IN jack (rising edge, interrupt-driven) — ✅ the level is stated in the manual as of 2026-10-06 and matches the 5 V-side conditioning already drawn. ✅ **The clock comes from Case 1 through a 6N138 opto** *(decided 2026-10-06)* — tapped from Case 1's clock splitter, barrier at the Case 2 end, injected on the jack terminal internally; see [the circuit](16-channel-sequencer-hardware.md#isolated-clock-from-case-1--the-hand-wired-6n138-board). ⚠️ It must **not** be patched from Case 1's Tempo module into the CLOCK IN jack — see [open question 6](#open-questions)
**Reset:** External pulse on RESET jack
**MIDI:** 1× MIDI IN (DIN), 2× MIDI OUT (DIN — **MIDI OUT 1** and **MIDI OUT 2**, duplicated), USB MIDI **host** for internally mounted synths (min 3 devices, via a **Goobay GB-74456** hub). ✅ **Every MIDI message goes to all three outputs** *(2026-10-11)* — USB, OUT 1 and OUT 2 all carry the same stream; there is no per-track port routing. See [MIDI Ports and Routing](#midi-ports-and-routing)
**Serial (debug):** 115200 baud USB

**Status — 2026-10-03:**

| Aspect | State |
|---|---|
| Behaviour / functional spec | **Settled.** ⚠️ The [user manual](16-channel-sequencer-user-manual.md) is the **source of truth** as of 2026-10-05; this document is the implementation spec beneath it. **Reconciled against the manual's 2026-10-06 revision** — +5 V clock level, edit-mode LED and live recording, play-mode MIDI-activity LED, divider `64`. **Plus a decisions pass the same day** closing OQ 3, 12, 28, 29, 30, 31, most of 8, 10 and 32, and the machine-swap mechanism; the clock source is now Case 1, transport open |
| Schematics | **Executed — awaiting validation.** Reconciled against a netlist export 2026-09-18 |
| PCBs | **Ordered** — main board, row board, step-settings board. None powered up |
| Components | Majority sourced |
| Front panel | **Assembly in progress** |
| Firmware | **In progress** (`firmware/v1/16-channel-midi-sequencer/`, 2026-12-08). `UI`, `PanelTypes`, `MidiController`, `Step`, `Channel`, `ChannelHelper`, `Machine` and `SequencerMachine`. ⚠️ **There is no `Shell`** — `UI` owns every button handler, the selection, the mode, the mute state and the two control-row LEDs, and it calls the machine of the selected channel directly. Steps 2 to 6 of the manual's first sequence ran on hardware on 2026-12-07, but the 2026-12-08 restructure rewrote that path, so **validation is owed again**. ⚠️ ✅ **The CLOCK IN jack is implemented AND VALIDATED on 2026-12-13, on Teensy pin 15.** ✅ **The chord machine is implemented AND VALIDATED 2026-12-13.** ✅ **The drum machine is implemented 2026-12-13 — awaiting validation.** Still missing: no encoders, no LED compositor, no save code, no control link, and no RESET jack. See [Firmware](#firmware) |
| Control link protocol | **Blocked on a planning decision** — see open question 2 |

Built under the [plan → execute → validate](ways-of-working.md) model from the start. Nothing here is validated: every hardware claim traces to a schematic or netlist, not to a bench.

## Overview

16-track MIDI step sequencer. Each track has up to 128 steps, its own clock divider, its own MIDI channel and port, and rich per-step data: up to 4 simultaneous notes, gate length, velocity, envelope shape, 3 CC messages, a program change, and a conditional trigger rule.

Songs are stored on this module's **own SD card**. The Song Manager sends only song index, part index and transport, over the **serial link** between the two cases. Each part holds the full 16-track configuration; the module plays the active part and switches parts on the master's instruction, as the Drum Sequencer does — but it loads the data itself rather than receiving it. **The card is touched only on song load and song save:** the whole song sits in PSRAM and the active part is copied into on-chip RAM to be played — see [Memory Model](#memory-model--decided).

Unlike the Drum Sequencer (which is a trigger-per-step grid), this module is a full note sequencer — the step grid shows one track at a time, and the bottom third of the panel is a step-parameter editor.

---

## Front Panel Layout

Panel: 399.3 × 399.3 mm (Kosmo, 16 columns at 25 mm pitch).

| Region | Control | Count | LED |
|--------|---------|-------|-----|
| Row 1 (top) | Yellow buttons — per-track **mode selector** | 16 | RGB common cathode, Ø5 mm |
| Row 2 | Green buttons — per-track **enable/disable** + long-press modifier | 16 | RGB common cathode, Ø5 mm |
| Rows 3–10 | Black buttons — **step grid**, 8 rows × 16 = 128 steps | 128 | RGB common cathode, Ø5 mm |
| Bottom | Rotary encoders (with push switch) — step parameters | 12 | — |
| Bottom | 7-segment display windows | 15 (42 digits) | — |
| Bottom edge | CLOCK IN, RESET (3.5 mm jacks) | 2 | — |
| Bottom edge | MIDI IN, MIDI OUT 1, MIDI OUT 2 (DIN) | 3 | — |

**Totals for the schematic:** 160 buttons, **160 RGB LEDs = 480 driven elements** (16 LEDs × 3 anodes on each of 10 boards), 12 encoders + 12 encoder push switches, 42 seven-segment digits. All 10 row boards are the same PCB *and* the same population — one LED part number throughout. See [the hardware doc](16-channel-sequencer-hardware.md).

⚠️ Driven on a MAX7219, each LED gives **7 on/off colours, not a full gamut** — there is no per-segment PWM, and the three dies share one current setting, so mixed colours need firmware frame dithering to look right. If the UI depends on precise colour, read the colour-mixing section of the hardware doc before committing.

**No USB cutout is needed on the panel.** USB host is for internally mounted synths only; external gear connects on the DIN sockets. The panel SVG as drawn is complete.

⚠️ **The two DIN outputs are named `MIDI OUT 1` and `MIDI OUT 2`** *(2026-10-11, from the human)*. This document previously called them **OUT A / OUT B**, and the [hardware doc](16-channel-sequencer-hardware.md) and the schematic still do — `MIDI OUT A` = **`J31`** = **OUT 1**, `MIDI OUT B` = **`J17`** = **OUT 2**. ❓ **Not verified:** whether the panel SVG and the [user manual](16-channel-sequencer-user-manual.md) label them 1/2 or A/B — neither was renamed in this pass, since renaming the schematic's designators was not asked for. Check the artwork before it is cut.

### Step-Parameter Section

Three rows of four groups. Each group is one encoder plus its display(s):

| | Column 1 | Column 2 | Column 3 (2 displays) | Column 4 |
|---|---|---|---|---|
| **Row 1** | NOTE 1 *(2 digits)* | NOTE 4 *(2 digits)* | CC1 — number + value *(3+3)* | ENV *(4 digits)* |
| **Row 2** | NOTE 2 *(2 digits)* | LENGTH / **DIVIDER** *(3 digits)* | CC2 — number + value *(3+3)* | PROGRAM *(3 digits)* |
| **Row 3** | NOTE 3 *(2 digits)* | VOLUME *(2 digits)* | CC3 — number + value *(3+3)* | TRIGGER *(4 digits)* |

✅ **The widths are confirmed by the human, 2026-10-06** — NOTE 1–4 and VOLUME are **2** digits, ENV and
TRIGGER are **4**, and everything else is **3**. That upgrades the table above from a reading of the panel
artwork to a confirmed fact, and it reconciles exactly with the hardware doc's independent inventory of
**15 windows, 42 digits**: 5 × 2 + 8 × 3 + 2 × 4 = 42, where the eight 3-digit windows are LENGTH,
PROGRAM and the six CC number/value windows.

Three consequences worth keeping in view, all already reflected below: a note is **letter + octave with
the decimal point as sharp** because 2 digits is all there is; **VOLUME shows 0–99** scaled from 0–127 for
the same reason; and **ENV and TRIGGER are the only windows that can render a 4-character code**, which is
what makes `FSt2`/`LSt3` and the arpeggio pattern codes possible at all.

**Four windows carry a second, green silkscreen label — the track layer, reached by holding the channel's green button.** Read from the panel artwork, 2026-10-04:

| Window | Green label | Track parameter |
|--------|-------------|-----------------|
| NOTE 4 *(2 digits)* | **DIVIDER** | Track divider, **1–64** — the 2026-10-06 addition of `64` still fits 2 digits |
| LENGTH *(3 digits)* | **LENGTH** | ❓ see below |
| VOLUME *(2 digits)* | **VOLUME** | Track volume |
| TRIGGER *(4 digits)* | **SCALE** | Scale to lock notes to — see [Scale](#scale) |

⚠️ **This contradicts what this document previously stated** — that the *LENGTH* window carried the second DIVIDER label. The panel is the artifact, so it is recorded here as the fact; confirm against the fabricated silkscreen before firmware. The panel's arrangement is also the dimensionally coherent one, and the confirmed widths make the fit exact rather than fortunate: DIVIDER tops out at **64** and still fits NOTE 4's 2 digits, a track LENGTH of up to 128 needs LENGTH's 3, and a scale name needs TRIGGER's 4.

❓ **What track-level LENGTH is.** If it is the loop length then it is the same value as `lastStep`, which is already set by the green-hold + step-press gesture — two controls for one field, which is useful (coarse by button, exact by encoder) but needs confirming rather than assuming.

The remaining 8 of the 12 track-layer slots are unlabelled.

⚠️ **Encoder step size needs a UI decision.** The encoders are EC11s at **20 detents per revolution**, so a 0–127 parameter — VOLUME, CC value, PROGRAM — takes **6.4 full turns** to sweep end to end. One step per click is right for fine adjustment and unusable for gross moves, so one of these is needed:

- **Velocity scaling** — measure the interval between detents and multiply the step, e.g. ×1 above 40 ms, ×5 above 10 ms, ×10 below.
- **Push-and-turn for coarse** — every encoder already has a push switch under it, so it costs no hardware.

The two can coexist, but which one leads decides how the encoders feel across the whole editor, so it belongs here rather than in firmware. See open item #5 in [the hardware doc](16-channel-sequencer-hardware.md#open-items) for the electrical side, which is settled.

---

## Modes

Mode is per-channel and selected with that channel's yellow **channel select-button**.

✅ **The machine concept is ratified** *(user manual, 2026-10-05)*. Each channel has a machine
attached to it — **sequencer, chord, drone, arpeggio or drum** — and the machine owns grid geometry,
encoder meaning and display formatting. See
[16-channel-sequencer-machines.md](16-channel-sequencer-machines.md).

| Mode | Channel select LED | Purpose |
|------|--------------------|---------|
| **Play**, not selected | The machine's colour, **extinguished while the channel is sending no MIDI** *(manual, 2026-10-06)*. Lit for **the length of a sounding note**; **100 ms** for a non-note message *(decided 2026-10-06)* | Normal playback |
| **Play**, selected | **Solid** in the machine's colour — **no activity blanking** *(decided 2026-10-06)* | The grid displays this channel's sequence |
| **Edit** (programming / recording) | **Blinking between the machine's colour and red** *(manual, 2026-10-06)*. **Red means recording** | Settings changed and steps programmed by hand on the grid, **and** live MIDI recorded. Editing is possible while the sequence plays. |

⚠️ **Colour encodes the machine, and the blink partner is red.** The sequencer machine is **yellow**
and every other machine has its own colour, so **blink state carries the mode** — and the manual's
2026-10-06 revision settles what it blinks *against*: **red**, meaning the channel is recording. This
supersedes the earlier scheme — play yellow, step-edit solid **red**, realtime-edit blinking **red**
— under which colour was spent on the mode. Two consequences, both of them improvements:

- The sequencer's colour is **yellow**, not the orange that the MAX7219 cannot produce. Machines
  doc collision #2 is resolved.
- Machine identity stays visible **in** edit mode, which is when the encoder semantics matter most.
  Machines doc collision #3 is resolved.

⚠️ **Red is therefore not a machine colour.** An earlier pass recorded red as free again "now that it no
longer marks edit mode" — it marks edit mode again, as half of every edit blink, and a red machine would
blink red against red and show nothing. ✅ The five colours were assigned out of the remaining palette on
2026-10-06 — **sequencer yellow, chord cyan, drone green, arpeggio magenta, drum blue** — leaving red to
the edit blink and white to the step grid. See
[Selecting a Channel's Machine](#selecting-a-channels-machine).

✅ **The play-mode LED is an activity indicator, and selection overrides it** *(decided 2026-10-06)*.
The manual's "off when no messages are being sent" applies to the **15 channels that are not selected**;
the selected channel holds its colour solid, so selection stays legible and the grid always has a
visible owner. Three rules, all settled:

| Case | Select LED in play mode |
|------|-------------------------|
| **Selected** channel | **Solid** machine colour. Activity is not shown — selection wins |
| Unselected, note sounding | Machine colour, lit **for the length of the note** — on at note-on, off at note-off |
| Unselected, non-note message (CC, program change) | Machine colour, lit **100 ms maximum** per message |

⚠️ **Three firmware consequences.** The LED follows the *scheduled gate*, not the note-on alone, so the
compositor needs the same note-off time the scheduler holds — including fractional gates (`0.1` of a step)
and ratchets, where a single step produces several short lights. The **100 ms cap on non-note messages**
is what stops a CC7 envelope ramp — 10 points per step, sent continuously — from pinning the LED on for
the whole step; it is a cap, not a pulse width, so a ramp lights the LED in 100 ms bursts rather than
solid. And an **enabled channel resting between notes is dark**, so enable remains readable only from the
green button's own LED.

### Channel select-button (yellow)

| State | Single press | Long press |
|-------|--------------|------------|
| Not selected | Select the channel (deselects all others) | Select the channel **and** enter edit mode |
| Selected, play mode | — | Enter edit mode |
| **Edit mode** | **Save** changes, return to play mode | **Discard** changes made since the last save, return to play mode |

In both edit-mode cases the LED stops blinking.

✅ **Realtime edit is not a separate mode — edit mode *is* the recording mode** *(manual, 2026-10-06)*.
The manual's [Live recording](16-channel-sequencer-user-manual.md#live-recording) section settles what the 2026-10-05
pass left open: there is **one editing state**, its LED blinks the machine colour against **red**, and
"red means recording". Hand programming on the grid and live recording from a MIDI keyboard are the same
mode, running at the same time. The three-mode model is **withdrawn**; two modes stand:

| Mode | Channel select LED | Purpose |
|------|--------------------|---------|
| **Play** | Machine colour, dark while the channel sends nothing | Playback |
| **Edit** (recording) | Blinking machine colour ↔ **red** | Steps programmed by hand on the grid **and** live MIDI quantised into the sequence |

This also disposes of the "two gestures, three destinations" problem that the 2026-10-05 pass raised:
single-press *saves*, long-press *discards*, and nothing needs to switch between two edit modes because
there is only one.

⚠️ **The firmware's `TrackMode` enum therefore loses a state.** `PLAY | STEP_EDIT | REALTIME_EDIT` in the
[machines doc](16-channel-sequencer-machines.md#the-interface) becomes `PLAY | EDIT`. A machine that does
not want live notes has to ignore them, rather than rely on a mode that excludes them.

✅ **With no clock, edit mode is step editing** *(decided 2026-10-06)*. There is nothing to quantise
against, so incoming MIDI notes go **to the step being held** — the hold-a-step-and-strike-a-key route,
and only that route. A note arriving with **no step held and no clock** is discarded.

So MIDI IN has one meaning per mode and per gesture, with no overlap:

| Mode | Clock | Step held | Where an incoming note goes |
|------|-------|-----------|------------------------------|
| Edit | running | yes | The **held** step — the gesture wins over quantising |
| Edit | running | no | **Quantised** to the closest step (live recording) |
| Edit | stopped | yes | The **held** step |
| Edit | stopped | no | **Discarded** |
| Play | either | — | **Transposes** the channel — see [Play-mode transposition](#play-mode-transposition) |

⚠️ **The held step wins over quantising while the clock runs** — that follows from the two gestures
being specified independently, and it is the only reading that keeps hand entry usable during playback,
but it is a reading. Flagged rather than assumed.

Only one track's sequence is displayed in the grid at a time — selecting a track deselects the others.


### Green Button — Channel Enable / Channel Settings

- **Single press:** enable / disable the channel. Disabling prevents MIDI being sent, muting any
  external device on that channel. ✅ **A channel can be toggled without being selected.**
- **Hold:** the step-parameter section addresses the **channel-level** settings — **DIVIDER, LENGTH,
  VOLUME, SCALE** per the panel's green labels, plus MIDI channel. ✅ Confirmed as the route to every
  channel setting *(user manual, 2026-10-05)*; this holds on every machine, including those with no
  step data of their own.
- ✅ **Hold + press a step:** sets the channel's **last step**, with all steps up to it lit until the
  green button is released. *(Confirmed 2026-10-05.)* It applies on **every machine that has a
  number of steps** — so the sequencer, chord and arpeggio machines, and a drum lane; the drone
  machine, which has no step count, ignores it.
- ✅ **Hold + press yellow:** **selects the channel's machine.** Each yellow press advances to the
  next machine, the mode LED previewing that machine's colour; on **releasing green** the machine is
  created on the channel. *(Confirmed 2026-10-05.)*

A **disabled channel keeps advancing its step counter and sends no MIDI** — it runs silently, so
re-enabling returns it in phase rather than from step 1. ⚠️ The drone machine's gate pattern is
specified to *start* when the channel is enabled, which pulls the other way; see the
[machines doc](16-channel-sequencer-machines.md#drone-machine).

Green LED: on = channel enabled.

### Selecting a Channel's Machine

✅ **Green held + yellow pressed** *(decision, 2026-10-05)*. This closes the last unspecified
gesture in the module.

✅✅ **IMPLEMENTED IN FIRMWARE 2026-12-12**, with two parts superseded by the human: each press
**commits** the machine, so the preview of an uncommitted value in the table below does not
exist, and the cycle runs over the **two** machines that exist. See
[the machine gesture](#the-machine-gesture-is-implemented-2026-12-12).

| Step | What happens |
|------|--------------|
| Hold green | The channel enters its settings layer, as above |
| Press yellow | Advance to the next machine. The mode LED shows **that machine's colour** |
| Press yellow again | Advance again, cycling through the five machines |
| Release green | **The machine is created on the channel** |

**Green-hold is one modifier with three targets**, and they do not overlap because each uses a
different button:

| While green is held | Target |
|---------------------|--------|
| Turn an encoder | Channel settings — DIVIDER, LENGTH, VOLUME, SCALE |
| Press a step | Set the channel's last step |
| Press yellow | Cycle the channel's machine |

⚠️ **The LED is previewing an uncommitted value while green is held.** That is a new LED state: it
shows a *candidate* machine, not the channel's current one. Firmware has to keep the pending value
separate from the committed one, and the compositor has to be told which it is showing.

✅ **The cycle order and all five colours are assigned** *(decided 2026-10-06)*. The gesture can now be
walked end to end:

| Order | Machine | Colour |
|-------|---------|--------|
| 1 | **Sequencer** | Yellow |
| 2 | **Chord** | **Cyan** |
| 3 | **Drone** | Green |
| 4 | **Arpeggio** | **Magenta** |
| 5 | **Drum** | Blue |

Cycling wraps from drum back to sequencer. **Red and white are unused** — red is the edit blink partner,
and white is already the step grid's "within length, inactive" colour.

⚠️ **Cyan and magenta are the two mixed colours, and mixing is the MAX7219's weak point.** Cyan is
green + blue and magenta is red + blue, so each lights two dies of one LED off **one shared current
setting** — against yellow (red + green) which the panel already relies on. All three mixes land on the
brightness-trim problem in the [hardware doc](16-channel-sequencer-hardware.md#-colour-mixing-is-a-firmware-problem-not-a-wiring-one);
they are decided on the panel's logic, and the trim values are a bring-up measurement. ⚠️ Specifically
worth checking that **cyan reads as distinct from blue and from white** at the trim finally chosen —
of the five, that is the pair most likely to look alike.

❓ **There is no abort.** Releasing green commits whatever colour is showing, so a mis-press is
undone only by cycling round again — at most four more presses with five machines. Acceptable, but
worth knowing it is deliberate rather than missing.

✅ **The swap costs nothing, because machines are stateless** *(ratified 2026-10-06)*. The question was
asked on memory grounds and answered by a design change: a machine is one of **five singletons** holding no
per-channel state, so a swap is `machineType = x; validate(ch); reset(rt)`.

| Settled | |
|---|---|
| **Nothing is constructed or destructed** | There is no instance to create, so the manual's word *"created"* has no mechanical consequence to interpret. No heap anywhere, therefore no leak; no per-channel object, therefore no stale pointer mid-press |
| **No second copy of the step data** | The channel's **2 KiB** stays where it is and the new machine reinterprets it through `validate()`. ⚠️ **Two corrections, 2026-10-09.** This row previously read "≈ 32 KB … per channel", which is the size of a *part*, not a channel — a channel is 128 steps × 16 B = **2 KiB**. ⚠️ **Updated 2026-10-11:** the memory argument still carries no weight, but the reason changed — PSRAM no longer holds a second song copy at all, so what rules out a rollback copy is that **nothing in the model keeps one**, not that it would be too expensive. ~7.5 MiB of the chip is spare |
| **Runtime state is dropped, not migrated** | `reset(rt)` clears the cursor, counters and phases in `ChannelRuntime` (RAM2). Nothing from the old machine's runtime can leak into the new one, which was the subtle risk in the stateful version |
| **Therefore no undo** | Without a copy there is nothing to restore, so the swap is committed the moment green is released. ⚠️ **Firmer as of 2026-10-11:** the PSRAM baseline this row used to argue against **no longer exists** — the only last-saved state is on the card. Rolling back would mean an SD re-read that throws away every unsaved edit on that channel, not just the machine change, so the conclusion is unchanged and the ground for it is stronger, not weaker |

❓ **What is still open is the step data: does `validate()` clear to defaults, or clamp in place?** Both
cost the same memory, so the criterion does not choose between them. ⚠️ Note what the combination implies:
the select gesture has **no abort**, so if a swap *clears*, one mis-press destroys a channel's steps with
no way back. Clamping is the behaviour that survives a mis-press; clearing is the one that matches the word
"created". See [machines doc collision 7](16-channel-sequencer-machines.md#collisions--resolved-and-remaining).

### Parameter Layers — Scope Rule

The 12 encoders address three layers, selected by which button is held. This keeps per-step and
per-channel editing on separate gestures, so a turn of an encoder is never ambiguous about what it
changes:

| Gesture | Layer | Scope |
|---------|-------|-------|
| Nothing held | **Base** parameters (NOTE 1–4, LENGTH, VOLUME, CC1–3, ENV, PROGRAM, TRIGGER) | Selected **step** |
| **Black** step button long-pressed | **ALT** parameters — a second parameter on each encoder | Selected **step** |
| **Green** channel button held | **Channel** settings — **DIVIDER, LENGTH, VOLUME, SCALE** per the panel's green labels; the other 8 slots are unlabelled | Whole **channel** |

The ALT layer's 12 slots are reserved and none are defined yet. ⚠️ **The layers are
machine-interpreted**: a machine with no per-step data has no ALT layer and reads its base layer as
channel-scoped — the drone machine does both.

**Encoder push-and-hold has one defined use:** long-pressing the **NOTE 1** encoder in edit mode
resets every value on the selected step to its default.
---

## Step Grid

- 128 black buttons in 8 rows of 16. On the sequencer machine this is the full 128 steps of one
  channel, all visible at once with no paging. ⚠️ **Grid geometry is machine-owned** — the drum
  machine reads the same buttons as 8 lanes × 16, and the drone machine as one gate row plus three
  modulation bars.
- Shows the **selected** channel's sequence; the playhead is indicated on top of the programmed steps.

**Step LED colours** *(user manual, 2026-10-05)*:

| Step LED | Meaning |
|----------|---------|
| **Unlit** | Beyond the channel's length — the sequence never reaches it |
| **White** | Within the length, inactive — sends nothing |
| **Yellow** | Active — will sound when the playhead reaches it |

So the white-plus-yellow region shows the loop length at a glance, and newly selecting a channel with
length 16 lights the first 16 steps white.

### Step Button Gestures

| Gesture | Effect |
|---------|--------|
| **Press** | Activates / deactivates the step **and** selects it for editing. Activating a step sets **NOTE 1 to A3** |
| **Long press (held)** | Opens the **ALT parameter layer** for that step — **momentary**, active only while the button is held |
| **Long press, then press another step** | **Copies** every setting to that step. The source may be held and further destinations pressed, to fan one step out quickly |
| **Press while holding a step + striking a MIDI key** | Records the struck note onto the held step — see [MIDI IN](#midi-in-din) |
| **Press while a green channel button is held** | ✅ Sets that step as the channel's **last step** — on every machine that has a step count |

An active step sends the notes, CCs and program change configured on it. A deactivated step sends
nothing — its stored parameters are retained, just not transmitted.

**Up to 4 notes are stored per step.** Striking a fifth note from a MIDI keyboard **replaces the
first**.

The ALT layer is **momentary** — held, not latched. Simple to implement and impossible to get stuck
in; the cost is that editing several ALT values in a row means holding the step button throughout.
---

## Step Parameters

Each of the 128 steps of each of the 16 tracks carries all of the following.

### Note

Which MIDI note(s) to start on the step — up to 4 simultaneous notes (NOTE 1–4). LENGTH decides when
the note-off is sent. ✅ **Activating a step sets NOTE 1 to A3** *(user manual, 2026-10-05)*; notes
2–4 start empty, and an empty note reads `--`. A note can only be set to a note within the channel's
**scale**.

Display encoding: **first digit = tone, second digit = octave, decimal point = sharp** (e.g. `A4`,
`d.3` = D♯3). The octave digit covers 0–9, i.e. 120 of the 128 MIDI notes — the lowest octave
(MIDI 0–11) is not reachable from the panel, which is musically irrelevant but worth knowing when
MIDI IN records a note below C0.

⚠️ **A FLAT SPELLING WAS BUILT AND THEN REVERTED ON 2026-12-26, both by the human's call.** It put a
second decimal point on the **octave** digit as a flat and spelled the five black keys C♯, E♭, F♯, A♭,
B♭. The human read it on the panel and called it weird, so **the encoding above stands and every
black key is a sharp**. Recorded because this repo's own lesson is to record removals, not only
additions.

🔑 **Keep the finding that made it cheap, in case it is ever revisited:** both digits of one display
share its segment map **by construction**, because the SEG lines are the anodes and the DIG lines are
the cathodes. So data bit 2 lights the decimal point of whichever digit the chip is scanning, and a
second decimal point needs **no new measurement**.

### Length

Decides when the note-off is sent. The value is **in units of the channel's step interval**, i.e. it
scales with the divider:

- `divider = 1, length = 1` → one 16th note
- `length = 2` → two step intervals
- Values below 1 (`0.1`–`0.9`) set a fractional gate length within one step interval

✅ **A step whose length runs over following active steps suppresses their note-ons**
*(user manual, 2026-10-05)*. Their other MIDI — CCs and program change — is still sent; only the
notes are swallowed.

✅ **Fractional gate lengths are retained** *(confirmed 2026-10-05; the manual's omission was an
oversight and has been corrected there)*. Tenths of a step interval, stored as `1 = 0.1 … 255 =
25.5`. ⚠️ **This is what obliges the event scheduler to be time-based rather than pulse-counting**:
at `divider = 1` a step is only 6 PPQN, so `length = 0.1` is 0.6 of a pulse and cannot be expressed
as a pulse count at all. See the
[machines doc](16-channel-sequencer-machines.md#the-interface) on `pulse()` enqueuing rather than
transmitting.

### Divider

The rate at which the track advances one step. `divider = 1` follows the tempo at 16th notes. Accessed by holding the track's green button.

| Divider | Step interval |
|---------|--------------|
| 1 | 1/16 note |
| 2 | 1/8 note |
| 4 | 1/4 note |
| 8 | 1/2 note |
| 16 | 1/1 (whole) note |
| 32 | 2/1 (double whole) note |
| 64 | 4/1 (quadruple whole) note — ✅ **added by the manual, 2026-10-06** |

✅ **The divider table and the manual agree** — the manual's sequence skipped the half note
(`4 → 1/4` straight to `8 → 1/1`) and was corrected at source on 2026-10-05 to the consistent
doubling above; `64` was then added on 2026-10-06, extending the doubling one more rung.

At 24 PPQN, PPQN-per-step = `6 × divider`. At `divider = 64` that is **384 PPQN — four whole bars per
step**, so a 128-step channel spans 512 bars and a step with `length = 25.5` holds its gate for 102 bars.
⚠️ Worth checking the scheduler holds at that extreme: gate length is in tenths of a step interval rather
than in pulses, and the playhead moves once every four bars, so whatever indicates it on the grid has no
visible motion for minutes at a time. The long dividers are what the drone machine wants —
see [open question 33](#raised-by-the-manuals-2026-10-06-revision).

### Volume

MIDI velocity for the step's notes, 0–127. Confirmed as note velocity — MIDI IN records notes, length and velocity into steps.

✅ **Stored as 0–127, displayed as 0–99** *(decided 2026-10-06)*. The full MIDI range is kept in the data model and the 2-digit window shows it scaled: `display = round(velocity × 99 / 127)`, and an edit writes back `velocity = round(display × 127 / 99)`. The panel artwork's `80` is a display value, i.e. velocity ≈ 103.

⚠️ **The scaling is lossy in one direction** — 128 values into 100 — so an encoder detent moves velocity by 1 or 2, and a value entered from a MIDI keyboard (which records the real 0–127 velocity) will not always display back as the number the encoder would have produced. That is the right trade for a 2-digit window, but the editor must **not** round-trip through the display: it stores the encoder's own 0–127 result, never `display → velocity → display`, or repeated edits would drift. Applies to the channel-level VOLUME on the same window too.

### Envelope

Applied from the first PPQN of the step through to the step's LENGTH.

| Display | Name | Behavior |
|---------|------|----------|
| `Gat` | Gate | Plays the sound at full volume |
| `SaV` | Saw | Plays the sound with an increasing volume |
| `Ra2` | Ratchet 2 | Repeats the sound 2 times within the step |
| `Ra3` | Ratchet 3 | Repeats the sound 3 times within the step |
| `Ra4` | Ratchet 4 | Repeats the sound 4 times within the step |


✅ **Envelope display codes are settled** — the manual's `R43` was a typo for `Ra4` and is corrected
there. The five codes are `Gat`, `SaV`, `Ra2`, `Ra3`, `Ra4`. ⚠️ The manual writes them in mixed
case, which a 7-segment digit cannot express; rendering is case-insensitive in practice, so treat the
codes as the three-character strings and let the display do what it can.

**Volume-modulating envelopes are implemented with the volume CC.** Any envelope that changes volume while the note is sounding — `SaV`, and any future shape — is sent as a **Channel Volume (CC7) ramp** across the step, since velocity is fixed at note-on and cannot be changed mid-note. Ratchets (`Ra2`–`Ra4`) need no CC; they are repeated note-on/note-off pairs.

**Span:** envelopes and ratchets span **one step interval** — the divider-dependent step length, not a literal 16th note. A ratchet on a track with `divider = 4` therefore repeats within a quarter note.

#### ✅✅ The ratchets are implemented and VALIDATED ON HARDWARE *(2026-12-28)*

✅✅ **VALIDATED ON HARDWARE 2026-12-28 — the human reports "the ratchets are working".** ⚠️ **That
covers that the repeats are audible.** Still owed: `Ra2`, `Ra3` and `Ra4` each counted, the repeats
against a divider other than 1, and the LENGTH fraction inside a slice.


⚠️⚠️ **THE ENVELOPE BYTE WAS WRITTEN, SHOWN AND SAVED, AND `FireStep()` NEVER READ IT. The human
reported that the ratchets had no effect.** The `ENV` encoder set the code and the window showed
it, so the fault looked like a playback fault and was a missing feature.

- ✅ `RatchetRepeats()` in `SequencerMachine` returns 2, 3 or 4 for `Ra2`, `Ra3` and `Ra4`, and 1
  for everything else. `FireStep()` divides **one step interval** by that count and fires the
  first repeat. `ServiceRatchet()`, which `Tick()` calls, fires the rest on time.
- 🔑 **The gate keeps its meaning inside a slice.** Each repeat sounds for the LENGTH fraction of
  its own slice, so LENGTH still sets how long each hit is, and 10 tenths fills the slice.
- 🔑 **`Tick()` sends the note-offs BEFORE the ratchet repeats.** At 10 tenths the note-off of one
  repeat and the note-on of the next fall on the same microsecond, and a mono synth needs the
  note-off first.
- ⚠️ **The ratchet state is runtime state in RAM1 and it is not saved.** `Reset()`, `FlushNotes()`
  and `Create()` all cancel it.
- ⚠️⚠️ **`SaV` IS STILL NOT IMPLEMENTED. A `SaV` step plays as `Gat`.** The CC7 ramp needs a ramp
  scheduler that this machine does not have.
- ✅ **`d` now prints `env=` for each step**, so the bench can read the code without the panel.
- ⚠️ **Executed — awaiting validation. Not run on hardware.**

#### ✅ DIAGNOSED — a step reverted to A3 with nobody touching the panel *(2026-12-28)*

**The report:** channel 1 running, step 16 holds G4, and it reverts to **A3** on its own. The human
was not touching the panel.

✅✅ **CONFIRMED ON HARDWARE 2026-12-28: THE REVERTING STOPPED the moment the shaft switches were
latched off.** That closes the causal chain — the floating switch bits fired the NOTE 1 shaft long
press, which reset the step. ⚠️ **The firmware was never at fault. The data path does not exist in
a working state**, which the pad-to-net read below localises.

🔑🔑 **ONE CODE PATH OVERWRITES A NOTE 1 THAT ALREADY HOLDS A VALUE, AND ONLY ONE:
`SequencerMachine::OnEncoderSwitchLongPressed()`, the NOTE 1 shaft long press.** It calls
`ResetStep()`, keeps the active state and writes `NOTE 1 = 57`, which **is A3**. Every other writer
of 57 now writes only into an **empty** NOTE 1, or writes the key the operator played.

🔑 **IT NEEDS NO STEP BUTTON.** `TargetStep()` falls back to `_selectedStepIndex`, so the gesture
resets **the selected step**. Step 16 was the selected step, which is why that step changed.

⚠️ **The suspected trigger is the shaft switch bit, and it is NOT established.** `src/StepSettings.h`
records that **it is not verified on hardware that the switch bits arrive at the tail of the fin
chain** — the test sketch read those two chips on a separate hand-wired bus, and the 2026-12-13 fin 6
finding proves a chain link can be open while the board otherwise works. 🔑 **A press reads 1 on
these switches**, so an open chain that floats high reads as **every shaft held**, and a noisy bit
refires the long press, because a new down edge clears `_swLongFired`.

**✅ Two changes went in, and neither is a fix for the cause:**

- 🔑 **A bad switch chain now suppresses all twelve shafts.** `UI::Update()` runs
  `Panel::StepSettings::SwitchChainLooksBad()` on every poll and feeds `FeedSwitches()` only when
  it passes. It prints one line when the state changes. The test is free: **`U10` inputs D4 to D7
  are tied to ground in copper, so that nibble must read 0.**
- 🔑 **The reset now names itself on the serial port** — `STEP RESET by the NOTE 1 shaft long
  press: step n`, and it says whether a step button was held or whether it took the selected step.
  The gesture is destructive and has no undo, so it prints unconditionally.

**✅✅ THE GROUND-NIBBLE TEST FIRES, AND IT ALTERNATES ON ALMOST EVERY POLL.** The human ran the new
build on 2026-12-28 and the port filled with `LOOKS BAD` / `reads clean again`, over and over.

🔑🔑 **THE READ SETTLED IT. `w` returned `last bad U9=0xFF U10=0xFF` against a live
`U9=0x00 U10=0x00`, with `bad=12033` of `polls=19619` and `ground bits ever set=0xF0`.**

✅✅ **SO ALL SIXTEEN BITS SWING TOGETHER, BETWEEN ALL ONES AND ALL ZEROS. THAT IS A FLOATING DATA
LINE, AND IT EXCLUDES THE SECOND READING OUTRIGHT** — a wrong bit map would still show structure,
because twelve pull-downs and four grounded inputs cannot read `0xFF`.

🔑🔑🔑 **THE WIRING, READ PAD TO NET FROM `kosmo-16-channel-sequencer-main-board.kicad_pcb`, AND IT
VINDICATES THE FIRMWARE MODEL:**

| `J12` pad | Net | What it is |
|---|---|---|
| 13 | `GND` | Terminates the switch chain. `U10` pad 10 is its serial input |
| **14** | **`Net-(J10-Pin_13)`** | 🔑 **The switch chain's `QH` feeds the SERIAL INPUT of the LAST FIN** |
| 15 | `/165_CLK` | The fin chain clock. A parallel bus |
| 16 | `/165_SH{slash}LD` | The fin chain load. A parallel bus |
| 18, 19, 20 | `/165_ENC_*` | The encoder chain, which is separate and works |

✅ **`J12` is the step settings connector, and the shaft switch chain sits IN FRONT OF THE FINS.**
Fin button data runs `J10` → `J1` → Teensy, so a chip fed into `J10` pad 13 shifts out **after** all
160 fin bits. **The firmware's "at the tail of the 176-bit read" model is CORRECT and the design
supports it.** The unverified note in `src/StepSettings.h` can be closed on the wiring.

🔑🔑 **SO THE FAULT IS THE ONE POINT-TO-POINT LINK, AND THE 2026-12-13 FIN 6 LESSON NAMES IT
EXACTLY: pads 13 and 14 are the ONLY point-to-point signals on these connectors.** Everything else —
power, ground, `/165_CLK`, `/165_SH{slash}LD`, `/MAX_CLK`, `/MAX_LOAD_STEP_SETTINGS` — is a parallel
bus. So a partly seated connector **fails the chain link first** and leaves the board powered,
clocked, loading and lighting. That is exactly what the bench shows: **the displays paint, the
twelve encoders turn, and only the switch bits are dead.**

🔑 **The blast radius rule holds, mirrored:** the switch chips are the furthest from the Teensy, so
an open there hides **only** them. The 160 fin buttons are parallel-loaded and shift out first, so
they are untouched — which is why nothing else broke.

**Candidates, in order. ❓ None is measured.**

1. **`J12` not fully seated**, or its pad 14 joint.
2. **`J10` not fully seated**, or its pad 13 joint.
3. The **`J12` pad 14 ↔ `J10` pad 13 route** on the main board.
4. **`U9` pad 9 (`Q7`)** on the step settings board, or its joint.

**The test: power off and meter continuity from `J12` pad 14 to `J10` pad 13, and from `J12` pad 14
to `U9` chip pin 9.** ⚠️ A DMM cannot test this live — the line is a shifting data signal.

✅ **One shared cause is excluded:** the button chain runs on Teensy pins 3, 4 and 5 and the two
MAX7219 chains on 11, 13 and 10, so a display flush cannot clock the button shift registers.

**What the firmware does now:**

- 🔑 **The suppression LATCHES on the first bad poll** and prints **three lines once**, not one line
  for each change. A per-poll gate was wrong here: with a 50 percent duty it still let half the
  polls through, and the destructive NOTE 1 reset only needs one.
- ✅ **The encoders are a SEPARATE chain** — Teensy pins 1, 27 and 2 — so turning a knob still works.
  The latch costs only the CC pair toggle and the NOTE 1 shaft reset.
- ✅ **`w` prints the counts:** polls, bad polls, every ground-nibble bit that has **ever** been set,
  the two bytes of the last bad poll, and whether the shafts are latched off.
- **A Teensy reset re-arms the shafts.**

**The bench order, cheapest first:**

1. **Send `w` several times and compare the binary lines.** Read which bits move.
2. **Confirm the A3 reverting has STOPPED** now that the shafts are latched off. ⚠️ **If a step
   still reverts to A3 with the shafts off, this whole diagnosis is WRONG** — the `STEP RESET`
   line would then not appear either, and the cause is elsewhere.
3. **Verify the bit map before trusting any of it** — read `U9` and `U10` pad to net from the
   `.kicad_pcb`, never from a pin table. That is this rig's own standing rule.

❓ **NOT SETTLED: whether the NOTE 1 shaft long press should require a HELD step.** Requiring one
would make a stuck bit harmless, but it would break the documented flow, where a press selects the
step and the shafts then act on it. **Not changed.**

#### ✅ A step press takes three paths *(2026-12-28)*

✅ **SETTLED BY THE HUMAN 2026-12-28.** A plain toggle switched a step **off** every time the
operator pressed it to select it for the encoders, which made selecting an active step destructive.

| The step | A plain press does |
|---|---|
| **Inactive** | Activate it **and** select it |
| **Active, NOT selected** | **Select it only.** It stays active |
| **Active and ALREADY selected** | Deactivate it |

- 🔑 **Switching a step off now takes TWO presses, and the second one is the deliberate one.**
- ⚠️ **The step STAYS SELECTED after it goes off**, so the encoders keep acting on it and a third
  press switches it back on.
- ✅ **`SequencerMachine` and `ChordMachine` both take this rule**, because the chord machine uses
  the sequencer's step gestures and holds the same selected step.
- ⚠️ **`DrumMachine` does NOT take it, and that is deliberate.** Its grid is an 8-lane hit map, a
  press is a hit toggle, and it has no step settings editor, so two presses to clear a hit would be
  worse. ❓ **Not confirmed with the human.**
- ✅ **THE SELECTED-STEP BLINK NOW KEEPS THE STEP'S OWN COLOUR** on its lit phase, settled by the
  human the same day. The press rule reads the active state, so that state must stay readable: an
  active step blinks YELLOW against black and an inactive one blinks WHITE against black. See the
  blink entry under [Step colours](#step-colours-in-sequencermachine).
- ⚠️ **Executed — awaiting validation. Not run on hardware.**

#### ✅ Enabling a step, and the first key of a note entry hold *(2026-12-28)*

⚠️⚠️ **THE HUMAN REPORTED THAT ENABLING A STEP GAVE IT VALUES FOR ALL FOUR NOTES.** A press that
turned a step on wrote `NOTE 1 = 57` **unconditionally** and **left NOTE 2, 3 and 4 as they were**.
The behaviour was half preservation and half reset: a step that had once held a chord came back as
that chord, and a NOTE 1 the operator had dialled was lost to A3 on every off-and-on cycle.

**Both halves are now settled by the human, and the two decisions work together.**

1. ✅ **A step keeps its values whatever its state.** Enabling writes `NOTE 1 = 57` **only into an
   empty NOTE 1**, and it never touches NOTE 2, 3 or 4. **Switching a chord step off and on again
   keeps the chord.** 🔑 This also stops a press destroying a NOTE 1 that the operator dialled.
   - ⚠️ **So a step that genuinely holds four notes still shows four notes when you enable it.**
     That is preservation working, and the human chose it over a clean start.
2. ✅ **THE FIRST KEY OF ONE NOTE ENTRY HOLD CLEARS THE NOTES AND TAKES NOTE 1.** Each later key of
   the **same** hold fills NOTE 2, 3 and 4, so one hold still writes a chord of four notes. 🔑 This
   is what removes the unwanted A3: the gesture **sets** the notes instead of adding to them.
   - ⚠️⚠️ **THIS SUPERSEDES THE MERGE RULE that the docs gave this machine.** Under the merge rule
     the A3 stayed as NOTE 1 for ever, so one key gave **two** sounding notes, and on a mono synth
     the operator heard the key and not the A3 — which is why it read as *"it plays the last
     note"*.
   - ⚠️ **THE COST: a key can no longer be ADDED to a step in a LATER hold.** One hold writes the
     whole chord.
   - 🔑 It is the rule `DroneMachine` already used for its cluster, so the two machines now agree.

⚠️ **Executed — awaiting validation. Neither change is run on hardware.**

⚠️ **The design note on the board still reads "within the 16th note" throughout** — *"applied from the first ppqn of the 16th note to the length"*, *"repeats the sound N times within the 16th note"*. That is the superseded wording; the step-interval decision above stands. Do not re-propagate the literal 16th note into firmware. The same applies to that note's **divider table**, which still carries the broken `8 → 1/1, 16 → 2/1, 32 → 4/1` sequence corrected under [Divider](#divider).

**Ramp resolution: 10 points per step.** Enough to avoid an audibly stepped ramp without flooding the port; to be fine-tuned once it can be heard.

**Collision rule: CC7 is reserved outright.** ✅ The manual states that a step's CC slot targeting
**CC#7 is ignored**, because CC7 belongs to the envelope *(user manual, 2026-10-05)*. This is
stronger than the earlier rule, which gave the envelope precedence only when one was actually
running: CC7 is now never available to a step's CC slots, whatever the envelope is set to.

⚠️ **DIN bandwidth ceiling.** MIDI DIN carries ~3,125 bytes/s, so a 10-point ramp costs 30 bytes ≈ **9.6 ms of port time per step, per track**. At 120 BPM a 16th-note step is 125 ms, so one enveloped track uses ~8 % of the port, four use ~31 %, and roughly **twelve simultaneous volume envelopes would saturate it** — before counting notes and clock. Treat this as the number to revisit if DIN timing ever feels loose.

❗ **As of 2026-10-11 this is a hard global limit, and the escape hatch is gone.** This note used to end: *the internal synths on USB have no comparable limit, so prefer USB-routed tracks for heavy envelope use*. That advice depended entirely on `midiPort` — a track could be sent to USB **instead of** the DIN. With [per-track routing removed](#midi-ports-and-routing), **every** track's envelope ramps go out both DIN sockets as well as to USB, so the ~12-envelope ceiling now applies to the whole instrument unconditionally and **cannot be dodged by choosing a port**. ⚠️ **Nothing here has been measured.** The mitigation is now a firmware one — thinning ramp points, or coalescing CC7 updates per output tick — not a routing choice. Recorded as a consequence of the routing decision, not as a new decision.

### CC

Up to 3 CC messages sent on the step. Each has a **CC number** (0–127) and a **value** (0–127); default `--` on both. The encoder's push switch selects which of the two fields it is editing.

⚠️ **CC#7 cannot be used here** — it is reserved by the envelope. See [Envelope](#envelope).

### Program

Which program change to send on the step. Values 0–127, default `--`.

### Trigger

Conditional trigger rule — decides whether the step actually fires on a given pass. Displayed in a
4-character window.

✅ **"Occurrence" means a repeat from the Song Manager** — the manual confirms it, noting that `LSt`,
`LSt2` and `LSt3` "only work in combination with Song Manager repeats". That is what makes "last"
knowable in advance.

✅ **The probability family is removed** *(decision, 2026-10-05)* — a step either fires on a rule or
it does not. Nothing in this module decides what to play at random. Two families remain:

| Family | Display | Values | Meaning |
|--------|---------|--------|---------|
| **Ratio** | `1.1` … `1.8` | fires on 1 of every *m*, m = 1–8 | `1.1` = every time (default), `1.2` = every 2nd pass, … `1.8` = every 8th |
| **Position** | `FSt`, `LSt`, `FSt2`, `LSt2`, `FSt3`, `LSt3` | 6 values | Fires only on the first / last / first two / last two / first three / last three occurrences |

The four-character display window exists precisely for `FSt2`-style values; ratios read as `n.m` with
the decimal point standing in for the colon.

**Encoding:** 8 + 6 = **14 distinct values**, trivially one byte. The earlier scheme counted 143
because it included 0–100 probability and the full 36-entry `n:m` grid.

❓ **Only the `1.m` row of the ratio grid is defined.** The manual lists `1.1`–`1.8`, i.e. "one pass
in every *m*". The earlier spec allowed any `n:m` with n = 1…m — `2.3` meaning "the 2nd pass of every
3" — which is 36 combinations and a musically useful thing to have. Whether the other rows exist is
unstated; the table above is the manual's subset.

### Scale

✅ **Four scales are implemented first; the set grows later** *(decision, 2026-10-05)*. The manual's
four are the build target, and more are wanted — but that is **pinned until the first four work**.

| Code | Scale | Semitones from root | Mask |
|------|-------|---------------------|------|
| `CHr` | Chromatic (default) | all 12 | `0xFFF` |
| `PMa` | Pentatonic Major | 0 2 4 7 9 | `0x295` |
| `PMI` | Pentatonic Minor | 0 3 5 7 10 | `0x4A9` |
| `BLU` | Blues | 0 3 5 6 7 10 | `0x4E9` |

⚠️ **The 7-segment display problem is dormant, not solved.** All four codes above render on a
7-segment digit, so it does not bite today — but `PMa` and `PMI` are still distinguished only by
case, which a 7-segment digit cannot express, and the ten deferred scales include eight codes
containing **M**, **W** or **X**. Picking codes from the renderable alphabet is cheaper to do while
there are four of them than after the set has grown. See [open question 9](#open-questions) and the
full fourteen-scale table below, which is retained as the roadmap.

**A track-level parameter**, on the TRIGGER encoder's green label. Decides which scale notes are locked to. **Default: Chromatic** (all 12 semitones), which is a no-op — so a track that wants no scale behaviour gets it by default.

The scale is **also applied when transposing the sequence.** ❓ *Transposition has no control, gesture or link instruction defined anywhere in this document — see open question 8.*

⚠️ **Scale applies to every machine, not just the chord machine.** It is a note filter on the track's output. The chord machine additionally uses it to derive the 4th and 5th of the base chord from the root, so for that machine it is a required input rather than an optional lock.

**The set — 14 scales**, from the design notes of 2026-10-04. Semitone offsets are from the root; the mask is a 12-bit pitch-class set, bit *n* = semitone *n*, which is the representation firmware should use (the whole table is 28 bytes, and "is this note in the scale" becomes one bit test).

| Scale | Display | Semitones from root | Notes | Mask |
|-------|---------|---------------------|-------|------|
| Major (Dur) | `MAJ` / `C-M` | 0 2 4 5 7 9 11 | 7 | `0xAB5` |
| Natural Minor (Ren Mol) | `MIN` / `C-m` | 0 2 3 5 7 8 10 | 7 | `0x5AD` |
| Harmonic Minor | `H-m` | 0 2 3 5 7 8 11 | 7 | `0x9AD` |
| Melodic Minor *(ascending)* | `M-m` | 0 2 3 5 7 9 11 | 7 | `0xAAD` |
| Dorian (Dorisk) | `DOR` | 0 2 3 5 7 9 10 | 7 | `0x6AD` |
| Phrygian (Frigisk) | `PHR` | 0 1 3 5 7 8 10 | 7 | `0x5AB` |
| Lydian (Lydisk) | `LYD` | 0 2 4 6 7 9 11 | 7 | `0xAD5` |
| Mixolydian | `MIX` | 0 2 4 5 7 9 10 | 7 | `0x6B5` |
| Locrian (Lokrisk) | `LOC` | 0 1 3 5 6 8 10 | 7 | `0x56B` |
| Pentatonic Major | `P-M` | 0 2 4 7 9 | 5 | `0x295` |
| Pentatonic Minor | `P-m` | 0 3 5 7 10 | 5 | `0x4A9` |
| Blues | `BLU` | 0 3 5 6 7 10 | 6 | `0x4E9` |
| Chromatic (Kromatisk) | `CHR` | all 12 | 12 | `0xFFF` |
| Whole Tone (Helstone) | `WHO` | 0 2 4 6 8 10 | 6 | `0x555` |

✅ All fourteen pitch sets check out against standard theory.

**Ionian and Aeolian are deliberately absent** — the design notes list them in the modal group but mark them identical to Major and Natural Minor respectively, and give them no display code. Fourteen distinct entries, no duplicates. ❓ Confirm they are not also selectable as aliases.

❓ **Harmonic Major** appears only as a parenthetical (`H-M`) beside Harmonic Minor, and has no row in the pitch tables. Confirm whether it is in the set; if so it needs its offsets recorded (it would be a 15th entry).

#### ⚠️ Eight of the fourteen display codes cannot be rendered on a 7-segment digit

This is a blocking UI problem, not a cosmetic one. A 7-segment digit cannot form **M, W or X** in either case — the design notes already concede this (*"M (3 linjer)"*, *"W vises ofte som U eller dobbelt U"*, *"X vises ofte som H"*). Affected: `MAJ`, `MIN`, `M-m`, `MIX`, `P-M`, `P-m`, `WHO`, and `H-m` via its lowercase m.

Worse, **three pairs are distinguished only by the case of an unrenderable letter:**

| Pair | Distinguished by |
|------|------------------|
| `H-m` Harmonic Minor vs `H-M` Harmonic Major | case of M |
| `P-M` Pentatonic Major vs `P-m` Pentatonic Minor | case of M |
| `M-m` Melodic Minor | both glyphs unrenderable |

The renderable 7-segment alphabet is roughly **A b C c d E F G H h I J L n O o P q r S t U u y** — no K, M, V, W, X, and Z only as a 2.

❓ **The codes need reassigning before the editor is written.** Three structural options, none chosen: pick codes from the renderable alphabet only; use the spare 4th digit (every code above uses just 3 of the 4 available) to disambiguate; or fall back to a numeric index. Note that some natural choices are already renderable — `DOR`, `PHR`, `LYD`, `LOC`, `BLU`, `CHR` all work as-is, and the modal names give renderable alternatives for the two that collide (`IOn` for Major, `AEO` for Natural Minor).

❓ **`MAJ` vs `C-M` is an unresolved display choice**, and the two are not equivalent: the `C-M` form names a **root**, and there is no track-level key field in the data model — NOTE 1 is per-step. Choosing the root-bearing form adds a field.

#### The snap rule — decided

✅ **Nearest note in the scale, and on a tie the lower note** *(decided 2026-10-06)*. One rule everywhere a note meets a scale, which is what makes it cheap: the same comparison serves note entry, live recording and the play-mode transposition the manual specifies for the sequencer and chord machines — where the manual already states "if 2 notes are evenly close to the incoming note, the lower note is chosen".

```
snap(n, mask):  for d = 0, 1, 2, …     // nearest first
                  if (n − d) in mask  return n − d      // low side wins a tie
                  if (n + d) in mask  return n + d
```

Testing the low side first at each distance *is* the tie rule — no separate case. With the chromatic default every note is in the mask, so `d = 0` always hits and the whole thing costs one bit test.

#### ❓ When the lock is applied

**Still open**, and the two answers behave very differently:

- **At entry (destructive)** — an out-of-scale note is snapped as it is stored. Changing scale afterwards leaves existing notes alone.
- **At playback (non-destructive)** — the stored note is kept and snapped on output. Changing scale re-voices the whole sequence, and you can always get back.

Non-destructive makes scale a performance control; destructive makes it an entry aid. ⚠️ The snap *rule* above is settled either way — this is only about **when** it runs. See [open question 10](#open-questions).

### Channel Length (Last Step)

✅ **Track-level LENGTH and `lastStep` are the same field** *(user manual, 2026-10-05)* — the
long-standing question is answered. It is **the maximum length of the sequence, 1–128**, set by
holding the green channel button and turning the **LENGTH** encoder. While turning, the length is
shown by the inactive steps lit **white**.

Reducing the length below an active step leaves that step lit, but the sequence never reaches it, so
its data is preserved.

❓ The green-hold **+ step press** gesture also set this value coarsely. The manual does not mention
it — see [open question 14](#open-questions).

---

## Data Model

```
SequencerPart
└── channel[0..15]
    ├── machineType: uint8_t  (0=sequencer 1=chord 2=drone 3=arpeggio 4=drum)
    ├── step[0..127]
    │   ├── note[0..3]:  uint8_t   (0–127, 0xFF = none)
    │   ├── velocity:    uint8_t   (0–127)          ← VOLUME
    │   ├── length:      uint8_t   (⚠️ tenths of a step interval: 1 = 0.1 … 255 = 25.5 — see Length)
    │   ├── envelope:    uint8_t   (0=Gat 1=SaV 2=Ra2 3=Ra3 4=Ra4)
    │   ├── cc[0..2]:    { number: uint8_t, value: uint8_t }   (0xFF = none)
    │   ├── program:     uint8_t   (0–127, 0xFF = none)
    │   ├── trigger:     uint8_t   (condition code)
    │   └── flags:       uint8_t   (step active, …)
    ├── midiChannel: uint8_t  (1–16, defaults to the channel's own number)
    ├── divider:     uint8_t  (1, 2, 4, 8, 16, 32, 64)
    ├── lastStep:    uint8_t  (1–128 — the panel’s LENGTH; the same field)
    ├── volume:      uint8_t  (channel level — the green VOLUME label)
    ├── scale:       uint8_t  (scale index, 0 = Chromatic — see Scale)
    └── enabled:     uint8_t  (0 or 1 — disabled channels advance silently)
```

**Size — exact. Every field is `uint8_t`, so there is no padding anywhere:**

| Unit | Bytes | |
|---|---|---|
| `Step` | 4 notes + velocity + length + envelope + 3×2 CC + program + trigger + flags = **16** | |
| `Channel` | 128 × 16 = 2,048 step bytes **+ 7 channel-level bytes** = **2,055** | 2.01 KiB |
| **`Part`** | 16 × 2,055 = **32,880** | **32.1 KiB** |
| Song (16 parts) | 16 × 32,880 = **526,080** | **513.8 KiB** |

The 7 channel-level bytes are `machineType`, `midiChannel`, `divider`, `lastStep`, `volume`,
`scale` and `enabled`. ⚠️ They are easy to drop from the arithmetic, and dropping them is exactly what
produced the "32 KiB per part / 512 KiB per song" figures that briefly stood here — those count the step
array only. **Corrected 2026-10-09**; the document's original "≈ 32.9 KB / ≈ 526 KB" were right, in
decimal kB.

✅ **`midiPort` was removed 2026-10-11** (it was the 8th byte, `0 = DIN out, 1..N = USB host slot`).
Every MIDI message now goes to **USB, OUT 1 and OUT 2 alike**, so there is nothing for a per-channel
port field to select — see [MIDI Ports and Routing](#midi-ports-and-routing). A `Channel` is therefore
**2,055 B, not 2,056**, and every figure below moved with it.

❓ **2,055 is odd, and that is a firmware-time choice this document is not making.** Every field is still
`uint8_t`, so there is genuinely no padding and the `static_assert` below holds at 2,055. But if a future
field ever wants 16-bit alignment, re-adding the freed byte as an explicit `reserved` to get back to an
even **2,056** costs nothing today and would avoid a save-format migration later. Recorded as an option,
not a decision.

⚠️ **Guard the layout with `static_assert`** — `sizeof(Step) == 16`, `sizeof(Channel) == 2055`. The
moment one field becomes `uint16_t` the compiler inserts alignment padding, and both the RAM budget and
the save-file format shift underneath.

❓ **A micro-optimisation, while the struct is still on paper.** Placing all 7 channel-level bytes
**before** `step[128]`, rather than one in front and six behind 2 KiB of steps, keeps the per-tick
header read inside a single cache line for the same 2,055 bytes. Free if serialisation stays explicit, as
the Song Manager's text song files are. A firmware-time choice, not a decision for this document.

The full per-tier budget is in [Memory Model](#memory-model--decided) below.

✅ **`machineType` is now required**, since the machine concept is ratified — a Step therefore becomes
a **machine-interpreted payload** rather than a fixed record, and the same 16 bytes mean different
things on a drum channel than on a sequencer channel.

✅ **The drum machine needs no new fields** *(confirmed 2026-10-05)*. A drum lane's settings are
**exactly the ones already defined on that lane's first step** — steps 1, 17, 33, 49, 65, 81, 97 and
113 — reached by long-pressing the lane head. There are no other per-lane settings, so `length`,
`velocity`, `cc[]` and `trigger` on the lane-head step serve as the lane's, and the per-channel
fields keep their single copies. **`divider` therefore stays channel-wide** on a drum channel, since
it is not among the per-lane settings.

⚠️ **One field still unsettled:** a **key/root** field, if the `C-M` scale display form is ever
chosen. Not needed for the four scales being built first.

### Memory Model — decided

✅ **Three tiers, decided 2026-10-09; revised 2026-10-11 to a single song copy.** The SD card is touched
on song load and song save **and on the channel discard gesture**; PSRAM holds **one** copy of the song,
the working song; the clock path reads a copy of the active part in on-chip RAM. This
**supersedes** two earlier readings of this document — that each part is loaded from SD on the master's
instruction, and that playback reads step data out of `EXTMEM`. Neither is true under this model.

✅ **The baseline song copy was dropped 2026-10-11** (from the human). The earlier model held the song
**twice** in PSRAM — a working copy and a last-saved baseline. There is now **only the working song**:
load, save and discard all act on it, and with no master connected it is still the working song that is
being edited. ⚠️ **The memory saving is not the point and is not worth much on its own** — it frees
513.8 KiB of an 8 MiB chip that already had ~7 MiB spare. What it does change is the discard gesture,
which loses its source: see [What dropping the baseline costs](#-what-dropping-the-baseline-costs).

| Tier | Holds | Size | Touched when |
|---|---|---|---|
| **SD card** | `song_<index>` — the whole 16-part song | 513.8 KiB per song | The master's LoadSong / SaveSong, **and the channel discard gesture** |
| **PSRAM (`EXTMEM`)** | **Working song** — 16 parts, live state. **The only copy** *(2026-10-11)* | 513.8 KiB | Part write-back, load, save |
| **On-chip RAM** | **Active part** — all 16 channels | 32.1 KiB | Every step; this is what `pulse()` reads |
| | Second part buffer *(see [OQ 37](#raised-by-the-manuals-2026-10-06-revision))* | 32.1 KiB | Filled on `SetPartIndex` |
| | `ChannelRuntime rt[16]` | ~4 KiB | Every pulse |

**The arithmetic**, from the 16-byte step record above:

| | Bytes | |
|---|---|---|
| Step | 16 | |
| Channel | 128 × 16 + 7 channel-level bytes = **2,055** | 2.01 KiB |
| Part | 16 × 2,055 = **32,880** | 32.1 KiB |
| Song | 16 × 32,880 = **526,080** | 513.8 KiB |

Resident total: **526,080 B — 0.50 MiB of the 8 MiB PSRAM (6.3 %)** for the single song copy, leaving
~7.5 MiB spare, and **69,856 B (68.2 KiB) of on-chip RAM** for two part buffers plus `ChannelRuntime`.

**What the clock path actually reads per tick**, which is the figure that justifies the RAM tier at all:
worst case is all 16 channels advancing on the same 24 PPQN tick — 16 × `Step` = 256 B, plus the channel
header fields (`divider`, `lastStep`, `enabled`, `midiChannel`) for each, 64 B. **About 320 B, ten
32-byte cache lines.** Trivial in volume; it was the *random, latency-bound* access
pattern that made PSRAM the wrong home, never the bandwidth.

#### ⚠️ Why all 16 parts cannot simply live in RAM

The question is worth recording because the answer is not "it is close". A 16-part song is **513.8 KiB**,
and the Teensy 4.1's 1 MiB of on-chip RAM is **two separate pools**, not one allocation. Measured from a
compile on this board (`free for local variables` / `free for malloc/new`):

| Pool | Usable | Shares with |
|---|---|---|
| **RAM1 DTCM** | **448 KiB** — 64 KiB of the 512 KiB FlexRAM went to ITCM for code | stack, every ordinary global |
| **RAM2 OCRAM** | **512 KiB** | `DMAMEM` allocations |

513.8 KiB of parts **exceeds the whole of RAM2**, and splitting the array across both pools leaves no
usable margin once the real firmware's other consumers are counted — 4×
`MIDIDevice_BigBuffer` for USB host, SD buffers, the 128-LED RGB frame buffers, the MAX7219 chains and
the stack, none of which are in the figures above. **One part in RAM, the song in PSRAM, is therefore
not a compromise — it is the only arrangement that fits.**

#### ⚠️ The one open question that would move these numbers

`Step` is 16 bytes **today**, and the figures above all rest on that. The
[ALT parameter layer](#parameter-layers--scope-rule) is **12 undefined per-step slots**
([OQ 4](#remaining-after-that-pass)). If those land as per-step storage at one byte each, `Step` goes
16 → 28 bytes and everything scales with it:

| | Now | If ALT becomes per-step |
|---|---|---|
| `Step` | 16 B | 28 B |
| `Channel` | 2,055 B | 3,591 B |
| `Part` | 32,880 B | 57,456 B (56.1 KiB) |
| Song | 513.8 KiB | 897.8 KiB |
| PSRAM, one copy | 0.50 MiB of 8 | 0.88 MiB of 8 |
| On-chip, two buffers + runtime | 68.2 KiB | ~116 KiB |

So the model **survives it comfortably** in both tiers — but it nearly doubles the step record, and it is
the only open question that changes the budget materially. Nothing should treat 16 bytes as settled until
OQ 4 is answered.

#### Why PSRAM stops being the play source

The machines doc's context rule — PSRAM is on QSPI and does not belong in the clock path — becomes
satisfied **by construction** rather than by careful coding: `pulse()` reads a 32.1 KiB RAM buffer and
never addresses `EXTMEM` at all. PSRAM is backing store, not the play source.

#### The flow

| Event | Action |
|---|---|
| Master `LoadSong(n)` | SD `song_<n>` → PSRAM **working song**; copy part 0 → RAM |
| Master `SetPartIndex(p)` | **Write the live RAM part back to the PSRAM working song first**, then copy part *p* PSRAM → RAM |
| UI edit (edit mode) | Mutates the **RAM** copy, selected channel only |
| Edit mode ends | Write the RAM part back to the PSRAM working song |
| Channel discard gesture | **Re-read that channel from SD `song_<n>`** → PSRAM working song → RAM. ⚠️ **This is an SD read** — see [What dropping the baseline costs](#-what-dropping-the-baseline-costs) |
| Master `SaveSong(n)` | PSRAM working song → SD `song_<n>` |
| **No master connected** | Song 1, part 0. Editing is allowed and lives in RAM/PSRAM; **no SD write ever happens**. ❗ Discard may therefore have no source at all — see [What dropping the baseline costs](#-what-dropping-the-baseline-costs) |

✅ **SD writes are master-commanded only — decided 2026-10-09.** Edit-mode exit writes the RAM part back
to the **PSRAM working copy and nothing else**. The card is written **only** on the master's `SaveSong`,
under the song index that command itself carries. With no Song Manager connected the module sits on
**song 1, part 0**, accepts edits normally, and **never writes the card**.

| Why | |
|---|---|
| **The stale-index risk disappears** | A save can only ever use an index that arrived in the same command, so there is no "last song the master mentioned" to go stale and no way to overwrite the wrong `song_<n>`. This is [OQ 3's rule](#keeping-the-two-cards-in-step--decided) — the master names the song — carried through to its conclusion rather than weakened by a local save path |
| **A dropped link cannot corrupt the card** | If Case 1 disappears mid-programming, the module has no save path to get half-finished work onto the card under a guessed index. The card keeps whatever the last commanded save put there |
| **The two volatile tiers stay local** | PSRAM write-back on part change and edit exit is automatic and needs no master; only the durable tier is gated on the link |

⚠️ **The cost is that standalone work cannot be persisted at all.** PSRAM is volatile, so with no master
connected every edit dies at power-off. That is accepted deliberately — losing unsaved work is judged
better than writing it under an index nobody authorised.

⚠️ **This bites during bring-up, where it matters most right now.** Case 1's end of the serial link is
**not fitted**, so until it is, this module can *never* save — a firmware developer cannot program a
pattern and keep it. The obvious escape hatch is the **USB serial CLI**, which is already planned for
part data (see [Programming over the link](#programming-over-the-link--new-protocol-requirement)) and
could carry `LoadSong` / `SaveSong` as a bench path. ❓ Whether the CLI counts as an authorised
commander, or is explicitly developer-only, is **not decided here** — see
[OQ 36](#raised-by-the-manuals-2026-10-06-revision).

❓ **One behaviour is unstated:** whether "song 1, part 0" with no master means the module **loads**
`song_1` from the card at boot, or starts from an empty song. A load is a *read*, which this decision
does not restrict, and auto-loading would make the module usable standalone — but it is not what the
decision says, so it is recorded as open rather than assumed.

#### ⚠️ What dropping the baseline costs

The baseline copy existed for exactly one reason: it was the source for the manual's **channel discard
gesture** (*discard changes since the last save*). With a single song copy there is no in-memory
last-saved state, so discard has to re-read that channel from the card.

| | Before (two PSRAM copies) | Now (one copy, 2026-10-11) |
|---|---|---|
| Discard source | PSRAM baseline | **SD `song_<n>`** |
| Card touched during programming | **Never** | **Yes, on every discard** |
| Discard cost | ~2 KiB PSRAM→PSRAM→RAM copy, microseconds | A seek + 2,055 B read from the card |
| Dirty-tracking needed | No | No |

⚠️ **This reverses a correction made on 2026-10-09.** Both this document and the
[machines doc](16-channel-sequencer-machines.md#-stateless-machines--one-instance-per-type-all-state-in-the-channel)
were changed that day *from* "re-read the part from SD" *to* "copy from the PSRAM baseline", and "the card
is never touched during programming" was written down as a property of the model. **That claim is no
longer true.** Flagged here rather than quietly deleted, because it was recorded as a benefit.

⚠️ **Discard becomes a card read next to the clock path.** 2,055 B is trivial in volume, but an SD read
has unbounded latency, so it must happen **in the loop and never in the clock ISR** — the same rule the
part-swap copy already follows. Unlike the part swap, **this one has not been measured.**

❗ **Discard may have no source at all.** Two already-recorded decisions combine badly:

1. With **no master connected**, the module sits on song 1, part 0 and **never writes the card**.
2. ❓ Whether it *reads* `song_1` at boot in that state is **still open** (recorded below).

If it does not auto-load, the working song starts empty, nothing has ever been saved under that index,
and discard has no last-saved state to return to. ⚠️ **This is a behavioural gap, not an implementation
detail** — and it is precisely the state the module is in during bring-up, since Case 1's end of the link
is not fitted. The smallest coherent options are that discard becomes a **no-op (or an error flash)**
when the card holds no song for the current index, or that the module **auto-loads `song_1` at boot**,
which would also settle the open question above. ❗ **Not decided here** — recorded as
[OQ 38](#raised-by-the-humans-2026-10-11-inputs) for the human, because choosing either one would be
inventing a decision.

⚠️ **The write-back on part change is a consequence of the model, not part of the human's statement of
it.** Edits live in the RAM buffer, so an incoming `SetPartIndex` would otherwise overwrite them
silently. The trigger is therefore **part change or edit-mode exit, whichever comes first**, and it
targets PSRAM, not SD. Recorded here as the smallest rule that makes the model coherent.

✅ **Timing — measured 2026-10-09, and the risk is closed.** The part swap is a 32.1 KiB (32,880 B)
PSRAM→RAM copy that must finish inside one step interval. The tightest case is divider 1 at high tempo: a 16th note at
200 BPM is **75 ms**, so the copy needs better than **0.44 MB/s**. The full `teensy41_psram_memtest`
sweep on this board moved **912 MiB** — 57 patterns, each writing 8 MiB and reading back 8 MiB with
verification — in **29.60 s**, i.e. **~31 MiB/s aggregate**. That figure *includes* `volatile`
word-at-a-time access, three xorshift rounds per word on the random passes and a full 8 MiB cache flush
every pass, so it is a **floor, not a ceiling**. At that rate a 32.1 KiB part copies in **~1 ms against a
75 ms budget — about 70× margin**. ❓ A direct `memcpy` benchmark is still the cleaner measurement, but
nothing about the part-swap budget is in doubt. Do the copy in the loop, never in the clock ISR.

⚠️ **Which pool the RAM buffers live in is a measurement, not a planning decision.** `ChannelRuntime`
is already specified as RAM2; whether the part buffers join it there or go to DTCM should follow a
timing measurement, not this document.

✅ **The PSRAM this model rests on is validated** *(2026-10-09)*. One 8 MB chip fitted to position 1 of
the sequencer's Teensy 4.1, detected at **8 Mbyte / 105.6 MHz**, and `teensy41_psram_memtest` passed the
**full sweep — 57 patterns (44 pseudo-random, 13 fixed) over the whole 8 MiB — with zero errors in
29.60 s**. Status: the hardware is **Validated**; the memory model itself is **Planned**, pending
firmware. ⚠️ Detection failed on the first attempt and was fixed by reworking solder joints, so the
single chip occupies the `FLEXSPI2_A_SS0_B` footprint — a chip in the other (flash) position reads
0 Mbyte, because the core's `configure_external_ram()` probes position 1 first and gives up if it is
absent.

**Precedent — the Song Manager, plus one tier.** `song-manager-v2.ino:33,36` holds
`EXTMEM Channel parts[PARTS]` as the working copy and `EXTMEM Song currentSong` as the baseline;
`onProgrammingEnded` copies working → baseline then saves to SD, and `onProgrammingCancelled` copies
baseline → working **with no SD read**. ⚠️ Note what the Song Manager does *not* do, since it is easy to
assume otherwise: it keeps **no RAM-resident copy** and performs **no swap on programming start/end** —
`onProgrammingStarted` only logs. It edits `EXTMEM` in place, because it never reads step data on a
tick. This module does, which is the entire reason for the third tier.

⚠️ **As of 2026-10-11 this module no longer follows the Song Manager's two-copy pattern.** The Song
Manager does keep a working copy *and* a baseline in `EXTMEM`, and `onProgrammingCancelled` is what uses
it. This module keeps **one** copy, so the precedent still supports the *tiering* argument but **not** the
discard/cancel mechanism — there the two modules now deliberately differ, and the Song Manager's code
should not be read as a template for discard.

---

## Clock and Step Advancement

✅ **Case 2's clock comes from Case 1** *(decided 2026-10-06)*. This settles the *source*; what is not
settled is **how it crosses**, which is a three-way choice with real differences — see
[Where the clock crosses](#where-the-clock-crosses) directly below. ⚠️ It does **not** license a patch
cable from Case 1's Tempo module into this module's CLOCK IN jack: that remains prohibited, for the
reason in [`inter-case-interconnect.md`](inter-case-interconnect.md#the-governing-constraint--partly-superseded-see-below)
— an unbalanced DC-coupled sleeve ground is a second chassis bond, and a second bond is what turns the
serial link's accepted ground into a loop.

- 24 PPQN clock input on the CLOCK IN jack, interrupt on rising edge.
- `ppqnCounter` cycles 0–23.
- Each track advances independently when `ppqnCounter` aligns with `6 × track.divider`.
- When a track's step index passes its `lastStep`, it wraps to step 0 — tracks of differing dividers and last steps therefore drift in and out of phase (polyrhythm).
- RESET jack pulse: all tracks return to step 0, `ppqnCounter = 0`.
- ❓ *(Confirm the clock-loss timeout behavior. The Drum Sequencer resets after 2000 ms without a pulse; this module additionally needs to send all-notes-off / note-offs for anything still sounding.)*
  ✅ **Answered in code, not in the plan, on 2026-12-13.** `Clock::CLOCK_LOSS_MS` is **2,000 ms**,
  copied from the Drum Sequencer, and a loss calls `Stop()` — the note-offs go out and every track
  returns to step 1. ⚠️ **That is an implementation reading of a silent plan, so the question stays
  open.** Confirm the window, and confirm whether a loss should stop or pause. See
  [The CLOCK IN jack](#-the-clock-in-jack-is-implemented-and-validated-2026-12-13).

**Hanging notes:** every note-on must have a guaranteed note-off. On stop, reset, part change, track disable, and clock loss, the module must send note-offs for all sounding notes (or All Notes Off, CC123) on every channel it has used.

### Where the clock crosses

Three transports satisfy "clock from Case 1" without adding a second chassis bond. ❓ **The choice is
open — see [open question 6](#open-questions)** — and it is worth making deliberately, because it decides
whether step timing comes from a hardware edge or from a byte.

#### A — MIDI clock over a DIN cable

| | |
|---|---|
| **Isolation** | ✅ Inherent. MIDI is opto-isolated by specification: the cable drives an LED, and the receiver's output is referenced to Case 2's ground only. Leave pin 2 / shield unconnected at the receive end and **no bond is added** |
| **Case 2 hardware** | ✅ **None.** MIDI IN (DIN) is already fitted and wired |
| **Case 1 hardware** | A MIDI OUT. Either **(i)** a new one on the Song Manager — one spare hardware UART TX, two series resistors, a DIN socket — or **(ii)** the Tempo module's existing MIDI OUT, which costs nothing to build |
| **What it carries** | 24 PPQN as `0xF8` — **exactly the rate CLOCK IN expects** — plus `0xFA`/`0xFB`/`0xFC` for start / continue / stop |
| **Firmware** | The PPQN source becomes a parsed byte rather than an interrupt edge. ⚠️ **This reopens a recorded decision:** "MIDI IN is not used as a clock source" no longer holds |
| **Jitter** | A byte at 31250 baud takes 320 µs, against 20.8 ms between ticks at 120 BPM — the wire is not the problem. The sender's loop is. ⚠️ **Route (ii) is the risk:** Tempo bit-bangs MIDI on `SoftwareSerial` on an Uno, which is blocking, and its jitter has never been measured. Route (i) is a Teensy hardware UART regenerating `0xF8` from the clock edge it already receives on pin 12 |

⚠️ **A also fixes a hardware defect for free.** `J19` RESET [cannot register a reset as drawn](16-channel-sequencer-hardware.md#j19-reset-cannot-register-a-reset-as-drawn); `0xFA` start carries the same meaning over the link, so the broken jack stops being on the critical path.

#### B — in-band on the existing serial link

| | |
|---|---|
| **Isolation** | Neutral. The link's ground bond already exists and is accepted; clock riding it adds no second path |
| **Hardware** | ✅ **None at either end** beyond fitting the link itself, which [open item 3](inter-case-interconnect.md#open-items) requires anyway |
| **Firmware** | ⚠️ **Clock becomes a protocol concern.** A tick must pre-empt everything else on the wire — a queued CLI line ahead of it delays step timing directly. That means a one-byte pre-emptive frame and a priority rule, both inside [open question 2](#open-questions) |
| **Jitter** | The worst of the three in principle, and the hardest to bound, because it depends on protocol behaviour under load rather than on a wire |

#### C — a dedicated isolated clock conductor, tapped from Case 1's existing splitter

| | |
|---|---|
| **Isolation** | ✅ Preserved by an opto-coupler or digital isolator; the clock conductor carries no ground continuity |
| **Hardware** | One isolator plus a pair in the link cable. ⚠️ The receive side must land **inside** Case 2, diode-OR'd onto the conditioned 5 V node alongside the panel jack — the way `D18` already ORs the clock output — **not** on the front-panel jack |
| **Firmware** | ✅ **Least change of the three.** A hardware rising edge on Teensy pin 15, exactly as drawn today |
| **Jitter** | Best — an edge, not a byte, and the existing HCT Schmitt conditioning still cleans it up |

✅ **The tap point is Case 1's existing clock splitter** *(proposed by the human, 2026-10-06)*. Case 1
already mults Tempo's clock to the Song Manager and the Drum Sequencer, so a third tap costs nothing and
needs no new source. ⚠️ **But the splitter is not an isolation barrier**, and that distinction is the whole
of this question:

| | |
|---|---|
| **What a passive splitter is** | Copper. It ties its outputs together *and* to Case 1's ground. A dedicated conductor is not a galvanically isolated one — isolation needs a transformer or an opto in the path, not a separate wire |
| **So running it straight to Case 2** | Is the patch cable [rule 2](inter-case-interconnect.md#rules-that-hold-regardless-of-the-link) prohibits: signal plus sleeve ground is a **second chassis bond** beside the serial link's ground, and two bonds make the loop that one bond avoids |
| **Honest about the risk** | ⚠️ The clock *signal* would very likely work — 5 V swing into an HCT Schmitt with ~2 V of margin, a series diode and a 100 kΩ pulldown. This is **not** I2C's 1.1 V window, and a dropped clock edge is not a wedged bus. The objection is **hum, not logic**: a new chassis-to-chassis loop in a system with a standing unexplained hum, and Case 2's synth audio leaves its case directly |
| **The fix is one part** | Put an **opto at the boundary** and the splitter tap becomes transport C in full — best jitter of the three, and **no firmware change at all** |

**What the isolated version looks like,** with the opto at the Case 2 end — the same arrangement MIDI uses.
⚠️ **Note what the cable does and does not carry:** Case 1's ground **is** one of the two conductors (the
sleeve, if the Case 1 end is a TS plug into the splitter). What makes this isolated is that **no conductor
is common to both grounds** — Case 1's ground dies on the LED cathode, the input side of the barrier, and
never reaches anything referenced to Case 2. The same two wires landed on Case 2's CLOCK IN *jack* instead
would bond the chassis, because that jack's sleeve is Case 2 ground. The difference is the far end, not the
cable:

```
CASE 1                                    │  cable: 2 conductors, no ground ref
  splitter out (5 V clock) ──[R ~330R]──► LED+                              │
                                          LED− ──────────────────────────── │ ──┐
                                                                            │   │
CASE 2                                                                      │   ▼
  +5V ──[R 10K]──┬──► (opto out, non-inverting: emitter follower)  ──[D]──► U12.5 node
                 │                                                   (100K pulldown already
            phototransistor                                           defines the idle low)
```

Three details to get right, none of them expensive:

- **Speed is a non-issue.** 24 PPQN at 300 BPM is 120 Hz. A PC817-class opto is ample; nothing here needs
  a 6N137.
- ⚠️ **Polarity.** A common-emitter opto stage **inverts**, and the existing chain (gates C then D) is
  non-inverting from the jack onward. So either take the opto output non-inverting as drawn above, or use
  `U12`'s **spare gate F** to re-invert before the diode. Getting this wrong gives a clock that triggers on
  the wrong edge — which still runs, at a half-pulse offset, and is miserable to spot.
- **Diode-OR, don't hard-wire.** The isolated feed and the panel jack both reach the same node; a series
  diode on each keeps either one from loading the other, exactly as `D20` does today.

⚠️ **One thing to confirm in Case 1 before building it:** what "isolated" means on the existing
splitter-to-module runs. If they are ordinary patch cables or internal wiring, there is no barrier there
today — which is fine *inside* one case, where everything already shares a ground, and is precisely what
stops being fine at the case boundary.

#### What changes regardless of which one is chosen

1. **The front-panel CLOCK IN jack stops being the system clock path.** It stays useful for a local source and for bench work, but the inter-case feed must not arrive through it.
2. **Clock loss and link loss become the same failure.** The clock-loss timeout above now also fires when Case 1 goes away mid-song, and it must still send note-offs for everything sounding.
3. **[Open question 2](#open-questions) grows a clause:** the protocol has to state whether clock is in-band (B) or explicitly not (A and C).
4. **Rule 2 in [`inter-case-interconnect.md`](inter-case-interconnect.md#rules-that-hold-regardless-of-the-link) stands unchanged** — no patch cable between the cases, clock included.

---

## MIDI Ports and Routing

✅ **Every MIDI message goes to every output — decided 2026-10-11** (from the human). There is **no
per-channel output port**. The same stream is sent to the **USB host devices**, **MIDI OUT 1** and
**MIDI OUT 2** alike, and a channel is addressed by its **MIDI channel number alone**. This is what
removed the `midiPort` field from the [data model](#data-model).

✅ **Channels default to the matching MIDI channel** *(user manual, 2026-10-05)* — sequencer channel
1 sends and receives on MIDI channel 1, channel 2 on MIDI channel 2, and so on. The assignment is
editable per channel from the green-hold layer.

| Port | Purpose | Direction | Transport |
|------|---------|-----------|-----------|
| **MIDI OUT 1 + OUT 2** | External gear. **One logical port** — OUT 2 duplicates OUT 1 for patching convenience | Out | 31250 baud, one hardware UART driving both sockets |
| **DIN IN** | Note entry (see below) | In | 31250 baud, opto-isolated |
| **USB host slots 1..N** | Internally mounted synths (min 3) | Out / in | Second Teensy USB port, via internal hub |

⚠️ **The whole output side is one logical port — 16 destinations in total, not 16 per output.** This
paragraph used to end "Internally mounted USB devices add 16 channels each", which was true while
`midiPort` existed and **is now false**. Because OUT 1, OUT 2 and every USB device all receive the
identical stream, the instrument addresses exactly **16 destinations**, one per MIDI channel, across all
outputs combined.

⚠️ **Two internal synths set to the same MIDI channel will both play.** With no port field there is
nothing for the sequencer to disambiguate with, so the three internal synths must be set to **distinct,
non-overlapping MIDI channels**. That is a setting **on each synth**, which this module cannot read,
enforce or display. ❓ Whether the UI should indicate anything about it is not specified.

✅ **This simplifies the output path rather than complicating it:** one event stream, built once per tick
and written to three sinks, instead of a per-track fan-out decision. The cost is the
[DIN bandwidth ceiling](#envelope), which every track now pays.

Message order per step: **program change → CC messages → note-on(s)**. Note-off(s) follow after LENGTH.

**MIDI clock is forwarded.** The module emits MIDI clock and transport — `0xF8` clock, `0xFA` start, `0xFC` stop — on the DIN outputs and to the internal USB synths, so their arpeggiators, LFOs and delays stay locked to the Kosmo clock. The incoming CLOCK IN rate is 24 PPQN, which is exactly MIDI's clock rate, so each input pulse maps 1:1 to one `0xF8` with no division needed.

⚠️ Clock adds to the DIN load: 24 `0xF8` bytes per quarter note is ~48 bytes/s at 120 BPM — negligible alone, but it shares the port with notes and any CC7 envelope ramps (see Envelope).

### USB MIDI Host — Internal Synths

The host port drives **synths mounted inside the system**, not user-facing gear. In practice: a Behringer K-2 and a Behringer PRO-800, with room for at least a third. External instruments and controllers use the DIN sockets.

Handled by **`USBHost_t36`**, which ships with Teensyduino (verified present in the installed 1.62.0 core) and supports hubs and multiple simultaneous MIDI devices. One static object per device slot, plus one per hub:

```cpp
USBHost myusb;
USBHub  hub1(myusb);
MIDIDevice_BigBuffer usbmidi1(myusb);   // K-2
MIDIDevice_BigBuffer usbmidi2(myusb);   // PRO-800
MIDIDevice_BigBuffer usbmidi3(myusb);   // spare
MIDIDevice_BigBuffer usbmidi4(myusb);   // spare — declare headroom now, it is free
```

`myusb.Task()` must be called regularly from the main loop. **This is a timing risk for a sequencer**: USB host processing must never delay clock handling or step output. Clock handling is interrupt-driven, but MIDI output scheduling in the loop must tolerate host-stack jitter.

✅ **The enumeration-order risk dissolved on 2026-10-11.** This paragraph used to read: *Device identity must not depend on enumeration order … a part stores each track's port assignment, so a track bound to slot 2 could address the K-2 on one boot and the PRO-800 on the next. Bind ports to VID:PID.* That hazard existed **only** because a track stored a port slot. With [every message going to every device](#midi-ports-and-routing), the order the three synths enumerate in **cannot misroute anything** — each receives the identical stream and responds to its own MIDI channel. No VID:PID binding is required.

⚠️ **It is dissolved, not solved — and it returns the moment per-track routing does.** If a future revision reintroduces any per-track output selection, this hazard comes back in full; `USBHost_t36` exposes `idVendor()`, `idProduct()` and `product()` on each device object for exactly that purpose, which is why the method is kept on record here. ❓ It may still be worth resolving devices by product name purely so the **serial CLI can report which synths are present** — a diagnostics question, not a routing one.

*The Teensy's own USB port is used for programming and the serial CLI only — the module is not a USB MIDI interface to a computer. That remains available later by changing **Tools → USB Type** to a `Serial + MIDI` variant, which does not affect the hardware.*

### MIDI IN (DIN)

**Purpose: note entry.** Playing an external keyboard into DIN IN enters MIDI information onto
steps — **notes, length, and velocity (VOLUME)**.

✅ **The gesture is: hold a step button and strike a key** *(user manual, 2026-10-05)*. Up to four
notes are stored per step; a **fifth note replaces the first**. The struck note is subject to the
channel's scale like any other.

MIDI IN is **not** used as a clock source (the CLOCK IN jack is) and does not act as a thru.

#### Live recording

✅ **Specified by the manual, 2026-10-06.** The second way notes reach steps, and it needs no step button
held:

- The channel must be in **edit mode** — the select LED blinking machine-colour against **red**, where
  red *is* the recording indication.
- The **clock must be running**. Live recording is defined as notes arriving from an external keyboard
  while the clock runs.
- Each incoming note is **quantised to the closest step**.

Both entry routes write the same `note[0..3]` field, so the four-notes-per-step limit and the
fifth-replaces-first rule apply to recorded notes as well.

✅ **The write rules — decided 2026-10-06:**

| Rule | Decision |
|---|---|
| **Activation** | A recorded note **activates** the step it lands on. Recording into an empty sequence therefore builds it, rather than filling steps that stay silent |
| **Merge vs replace** | **Merge.** The note is added to whatever the step already holds, under the existing four-note limit — so a fifth note replaces the first, exactly as the hold-a-step route does |
| **Tie** | A note falling exactly between two steps goes to the **next** step — forward, never back |
| **Past the last step** | **Wraps to step 1.** This is the tie rule's own consequence: a note after the channel's last step rounds forward, and forward from the last step is step 1 |

Quantising is **per channel**, against that channel's own step interval of `6 × divider` PPQN — so the
same keyboard phrase lands differently on a `divider = 1` channel than on a `divider = 4` one.

⚠️ **Merge + activate means recording cannot subtract.** Every pass adds notes and switches steps on; nothing
in live recording ever clears a note or deactivates a step. Removing a mistake means pressing the step
(which deactivates it) or long-pressing the NOTE 1 encoder (which resets it) by hand. Worth knowing before
the first long take, and worth considering whether an undo or a "replace" variant is wanted later.

⚠️ **And the wrap is audible at the loop seam.** A note played a hair late at the end of a bar lands on
step 1 of the *same* pass, not the next one — so it sounds immediately rather than a loop later. That is the
decided behaviour, not a defect, but it is the one case where quantising moves a note backwards in time by
almost a whole loop.

❓ **Two parts still open:** whether **velocity and length** are captured (the hold-a-step route records
notes, length and velocity; whether the live route derives length from the note-off is unstated), and what
live recording does on **drone, arpeggio and drum** — the drone has no steps, the arpeggio *generates* its
steps from one seed note, and a drum lane's NOTE 1 is a device mapping rather than a pitch. See
[open question 32](#raised-by-the-manuals-2026-10-06-revision).

### Play-mode transposition

✅ **This is what the Scale section's "applied when transposing" refers to, and the manual specifies it**
*(user manual, Play Mode)*. It is the **third** meaning of MIDI IN, and it needs no gesture at all: in
play mode, notes arriving on a channel's MIDI channel transpose that channel rather than being recorded.
So transposition is **per channel, from MIDI IN** — not per part, not from the panel, and not an
instruction on the Song Manager link.

| Machine | What an incoming note does |
|---------|---------------------------|
| **Sequencer** | Transposes the **whole sequence**, to the nearest scale note relative to the incoming note. Ties go to the **lower** note — the same [snap rule](#the-snap-rule--decided) as everywhere else. **Single note only:** with several held, the **last** one is used; the sequencer does not transpose by chords |
| **Chord** | Transposes the **root note**; the channel scale then re-derives the other notes of the chord from their own settings |
| **Drum** | **No effect** — a drum lane's NOTE 1 is a device mapping, not a pitch |
| **Arpeggio** | ⚠️⚠️ **IT DOES NOT TRANSPOSE, AND THAT IS DELIBERATE.** On the arpeggio a key SETS THE NOTE POOL, so it cannot also transpose — the human asked for incoming MIDI notes as a pool source on 2026-12-28. `SetTransposeSource()` is overridden to do nothing. ⚠️ A first version of that machine DID follow, and this supersedes it. See [The arpeggio machine](#-the-arpeggio-machine--the-fifth-and-last-machine-2026-12-28) |
| **Drone** | ✅ **FOLLOWS, settled by the human 2026-12-28.** The reference is NOTE 1 of the cluster. A sounding cluster moves AT ONCE. ⚠️ No document covers it |

⚠️ **Note that this makes MIDI IN's meaning mode-dependent**, which is a clean split but has to be
implemented as one: in **play** mode an incoming note transposes, in **edit** mode the same note is
recorded or written to a held step. Nothing in the data path is shared except the parser.

#### ✅✅✅ VALIDATED ON HARDWARE 2026-12-28

**The human's words:** *"that fixed: the feedback notes, the transposition with multiple channels,
the default midi channel — so now it is easy to get started with the sequencer machine"*.

✅ **Validated:** the transposition itself, the latch, several channels following one keyboard at
once, the `MidiInChannel = 0` default, and the self-echo guard.

⚠️ **STILL OWED:** the snap on a non-chromatic scale, the clamp at the ends of the note range, the
chord machine's root, the drone's cluster moving at once, and `T` as a bench substitute for a
keyboard.

The human asked for the feature in their own words, which turned out to describe what the manual
already specified, and then settled every open question in one session.

**The three questions this section used to list are ANSWERED, all by the human on 2026-12-28:**

| Question | ✅ The answer |
|---|---|
| **Relative to what?** | **NOTE 1 of the first active step that holds a note**, searched from step 1 and stopping at `LastStep`. 🔑 An active step whose NOTE 1 was cleared does **not** block the search — the code skips to the next one. With no active step holding a note the channel **does not transpose** |
| **Momentary or latched?** | ⚠️⚠️ **LATCHED. The human changed this later the same day and it SUPERSEDES the momentary answer** — see "The transposition is latched" below. 🔑 Separately, the **reference** is latched too: it re-reads only when the **note** changes, so editing the grid afterwards cannot make the pitch jump |
| **Is the transposed pitch stored?** | **No.** It is an output-time offset, so the step data never changes. That keeps it clear of the scale-lock question entirely |

**And four more decisions the manual never raised:**

- 🔑 **`MidiInChannel` = 0 means ALL CHANNELS**, which is what lets one keyboard transpose several
  channels at once. 1 to 16 listens to that one MIDI channel. ⚠️ **It is a SAVED byte — pin the
  encoding before a song file format exists.** ✅✅ **0 IS ALSO THE DEFAULT ON EVERY CHANNEL** (the
  human, 2026-12-28). `ChannelHelper::Reset()` used to write the channel number, so a keyboard on
  MIDI channel 1 transposed channel 1 only. ⚠️ **MIDI OUT still defaults to the channel number**,
  because an output must name one channel.
- ⚠️⚠️ **OUT OF RANGE CLAMPS TO 0 OR 127.** ⚠️ **The cost is real and the human took it knowingly:**
  at a large offset several notes of one step land on the same pitch, so chords and intervals
  collapse at the ends of the range. ⚠️ **The chord machine's derived notes still DROP** out of
  range, because "out-of-range values ignored" is that machine's own documented and validated rule.
  So the root clamps and the bass can vanish. ❓ **That inconsistency is not resolved.**
- ✅ **The drone FOLLOWS, and a sounding cluster moves AT ONCE** — note-offs for the pitches it
  actually started, then note-ons for the new ones, in the same pass. A wait for the next gate
  column would lag by up to one column and read as broken. ⚠️ **No document covers the drone here.**
- ✅ **The drum machine never follows**, which the manual already settles.

**How it is built:**

- 🔑🔑 **A HELD-KEY STACK IN `MidiController`, not a queue.** The manual gives **last-note
  priority**, so releasing the newest key must fall back to the key still held under it — which one
  variable cannot do. The parser maintains the stack from **both directions** of note-on and
  note-off, including the running-status form where a note-on of velocity 0 is a note-off. 8 slots;
  a full stack drops the **oldest**, because the newest key is the one the operator means.
- ✅ **USB host keys reach the stack too.** ⚠️ **AND HERE IS A GAP I FOUND: USB host MIDI was read
  and only PRINTED — it never reached the note queue, so NOTE ENTRY IS DIN-ONLY and always has
  been.** That is pre-existing and this change does not alter it.
- 🔑 **The snap needs a root and this machine has none**, so the code snaps the incoming note in the
  scale **rooted at the reference**. ❓ **That is a reading. No document names the root for this
  snap.** With the default Chromatic scale the snap is a no-op, so it stays invisible until a scale
  is set.
- 🔑 **The offset applies at note-on time only.** A note that already sounds keeps its pitch and its
  booked note-off, or the note-off would carry a pitch the instrument never started. **The ratchet
  stores the transposed notes** for the same reason — every repeat of one step sounds at the pitch
  the first hit used.
- ⚠️ **Runtime state lives in the machine object** as three `int16_t`. `Channel` is frozen at 2,056
  bytes, so it could not go there. ⚠️ The ratified decision asks for a RAM2 `ChannelRuntime`, which
  does not exist; this follows the pattern every machine already uses.
- ⚠️ **A channel in EDIT mode does not transpose** and drops back to its original notes. Leaving
  Edit mode is what makes it follow again.
- ⚠️ **Note entry still does NOT filter on `MidiInChannel`**, and this change does not alter that.
  ❓ **Making it filter is one line and it is NOT DECIDED.** It is also a regression risk: note entry
  is validated on hardware, and a keyboard on the wrong MIDI channel would stop writing notes.
- ⚠️ **No LED shows that a channel is transposed.** The select row is slot 1, which has no red.

#### ⚠️⚠️ THE TRANSPOSITION IS LATCHED — this SUPERSEDES the momentary answer above (2026-12-28)

The human changed the rule the same day, after the first version reached the bench: *"it should
latch the last incoming note, so I don't have to hold it on the keyboard"*.

🔑 **The doc's own two readings were "momentary makes it a performance gesture, latched makes it a
setting". The human chose the setting.**

**What changed:**

- 🔑🔑 **`MidiController` now holds a LATCHED note: the last note-on received, which a note-off does
  NOT clear.** `UI::PollTranspose()` reads that instead of the newest held key.
- 🔑 **Every note-on latches, on any MIDI channel.** The per-channel filter stays in
  `UI::PollTranspose()`, because `MidiInChannel` is a per-channel field.
- ✅ **The held-key stack is KEPT.** It still serves note entry and it is still the diagnostic that
  `n` prints. ⚠️ It no longer drives the transposition.
- 🔑🔑 **THE WAY BACK TO THE ORIGINAL NOTES IS TO PLAY THE REFERENCE NOTE**, because the offset is
  then 0. That needs no extra control, and `n` now prints a **`ref`** column so the operator can
  read which note that is for each channel. ⚠️ The `ref` column is read **live**: the machine
  latched its own copy when the note arrived, so an edit to the first active step since then makes
  the column name the **next** reference, not the one in force. The `offset` column is what plays.
- ⚠️ **A latched note survives a stop, a reset and a machine change.** It is a setting now.
- ⚠️ **The old escape is no longer an escape, it is the normal state.** A note-on whose note-off
  goes missing used to latch the transposition by accident. Now every note latches by design, so
  **`N`** is the deliberate way to drop it.
- ❓ **No panel control drops the latch.** Only the reference note or the serial command `N` does.
  **Not decided.**

#### 🔑🔑 THE MODULE READ ITS OWN OUTPUT BACK, AND THE LATCH MADE IT COMPOUND — ✅ FIXED AND VALIDATED 2026-12-28

**The symptom the human reported:** with the latch fitted, *"each round the note goes one (half?)
step down"*.

✅✅ **THE LOOP WAS REAL AND THE GUARD FIXED IT, confirmed on hardware the same day.** 🔑 **The human
asked the question that found it: "is the usb devices' return messages being seen as valid midi
notes?"** The answer was yes, and reading the two code paths proved it in one step.

🔑🔑 **`SendNoteOn()` sends every note to EVERY USB host slot, and `PollUsb()` reads note-ons back
from every USB host slot into the held-key stack. There was NO filter of any kind.** A USB device
with soft thru on, or a synth that re-transmits, returns the module's own notes. ✅ **Both halves of
that path are read from the source, not inferred.**

**Why the latch is what exposed it:**

> `offset_new = offset_old + (the last note of the lap − the reference note)`

The last note-on of a lap becomes the transpose source, so the next lap starts from the pitch the
last lap ended on. The offset then **walks by that difference once per lap**.

🔑 **Under the momentary rule it was harmless**, because the echoed note-off emptied the held-key
stack and the offset returned to 0. ⚠️ **The latch did not create the loop. It made it compound.**

✅ **The human's own numbers fit the size:** the first step holds A3 (57) and the last step holds
A♯3 (58), a difference of **one semitone**, which is the "one (half?) step" per lap that was heard.
⚠️⚠️ **THE DIRECTION DOES NOT FIT AND IS NOT RESOLVED.** With the reference at 57 and the last note
at 58 the model predicts the pitch walks **UP**, not down. A downward walk needs the reference at 58
and the last note of the lap at 57 — which happens when **step 1 is not active**, because
`FirstActiveNote()` skips inactive steps. ❓ **Not established. Read the `ref` column of `n`.**

**The fix — a self-echo guard in `MidiController`:**

- Each note the module sends is recorded with a time stamp. A matching note-on that arrives within
  **30 ms**, on the same channel and the same pitch, is dropped. A match is **consumed**, so one
  sent note suppresses one echo. 16 slots, because a drum channel sends 8 notes at once.
- ✅ **It drops the echo from note entry too**, or an echo could write a note into a held step.
- ⚠️ **THE COST:** a real key struck inside the window, on the same channel and the same pitch the
  module just sent, is ignored. The window is short to keep that rare.
- ⚠️ **A note-OFF is NOT guarded.** An echoed note-off can still pop a real key from the held stack.
  That no longer moves the pitch, because the **latch** drives the transposition.
- ✅ **`n` prints `own notes dropped as an echo`.** 🔑 **A number that climbs with no key touched
  PROVES the loop.** A 0 means the module's output does not reach its own input.
- ❓ **A cleaner rule was NOT taken and is not decided: let only the DIN input drive the latch.**
  The keyboard is on DIN and the synths are on USB host. ⚠️ It would stop a USB keyboard
  transposing, which this document records as working.

**Serial:** **`n`** prints the latched note, the echo count, the held-key stack, and every channel's machine, mode,
`MidiInChannel`, reference, live offset and whether it follows. **`N`** drops the latch and releases
every held key. ✅ **`T` latches a TEST note with no keyboard** — it steps through 60, 64, 52, 57 and
then off, on MIDI channel 1, and 57 is the sequencer's own default NOTE 1, so on a channel whose
reference is 57 it gives an offset of 0. 🔑 **`T` takes the same path as a real note-on, so it proves
`UI::PollTranspose()` and the machines.** ⚠️ **It does NOT prove the MIDI input port** — a keyboard
is still the only test of the opto, the parser and the held-key stack.

⚠️ **One consequence to keep in mind:** with `MidiInChannel = 0` on several channels, one key
transposes all of them, **and** a channel in Edit mode with a step held takes that same key as note
entry. One key can transpose fifteen channels and write a note into the sixteenth.

---

## Control Link — serial from the Song Manager

**Revised 2026-10-03.** This module sits in Case 2 and reaches the master over an **asynchronous serial link plus ground**, not over I2C. The I2C slave address 11 proposed by earlier revisions of this document is moot, and the capacitance and ground-offset reasoning that ruled out an inter-case I2C bus is in [`inter-case-interconnect.md`](inter-case-interconnect.md#why-the-control-link-is-not-raw-i2c).

⚠️ **The protocol is not specified, and must not be invented during implementation.** What follows is the *semantics* the link has to carry — the instruction set below is settled behaviour, inherited from the existing I2C convention. How those instructions are framed, addressed, acknowledged and error-checked on a UART is an open planning decision (open question 2). The serial medium provides no hardware error detection, unlike the CAN alternative that was considered, so error detection has to be designed in rather than assumed.

What the hardware gives, verified from the main-board netlist:

- The bus pair on `J30` is **Teensy pins 16/17**, which are both **Wire1** and **Serial4 (RX4/TX4)** — so I2C or UART is a firmware choice, with no board change.
- **Serial4 is free on the Song Manager too**, so both ends can use the same port. Both are 3.3 V Teensys, so no level shifting.
- ⚠️ `J33`, silkscreened SERIAL-BUS, has **only its GND pin connected** on the boards as ordered. Confirm before making up a cable.

### Instruction semantics

✅ **The semantics are inherited from the I2C bus wholesale** *(confirmed 2026-10-06)* — the same instruction set, the same meanings. Only the carriage changes.

⚠️ **Correction against the source, 2026-10-06.** This document stated the first byte as
`(instruction << 4) | (partIndex & 0x0F)`. The code is
`(static_cast<uint8_t>(instruction) & 0xF0) | (partIndex & 0x0F)`
(`KosmoMasterI2CService.h:27`) — **no shift**, because the `Instruction` enum values are already in the
high nibble (`SetPartIndex = 0x10`, `SetParts = 0x20`, … `Reset = 0xF0`, `Common.h:50`). Shifting `0x10`
left by four would send `0x00`. The artifact is the fact; the second byte is the chunk index as stated.

⚠️ **This byte layout is now historical for this link, not a specification of it.** With
[newline-delimited text framing](#open-questions) (OQ 2a) the opcode travels as text, so what carries
over is the *instruction set and its behaviours*, not the nibble packing.

| Instruction | Opcode | Expected behavior |
|-------------|--------|-------------------|
| SetPartIndex | 0x10 | Change active part; load its data (applied at a safe point, as the Drum Sequencer does) |
| SetParts | 0x20 | Receive chunked part data |
| Start | 0x30 | Begin playback |
| Stop | 0x40 | Stop playback — **must flush all note-offs** |
| SetAutomation | 0x70 | Per-track parameter automation (e.g. enable/disable a track, change a divider) |
| Reset | 0xF0 | All tracks to step 0 |

#### What actually crosses the link — and what does not

✅ **Only song structure travels** *(confirmed 2026-10-06)*: **song index and part index**, plus transport.
This is the dividend of local SD storage, and it is worth stating as an exclusion because it removes the
largest instruction in the set:

| Instruction | Crosses? | Why |
|---|---|---|
| `SetPartIndex` 0x10 | ✅ Yes | The part index *is* the runtime traffic |
| `Start` 0x30 / `Stop` 0x40 / `Reset` 0xF0 | ✅ Yes | Transport. `Stop` must still flush note-offs |
| `InitPart` 0x50 / `InitParts` 0x60 | ✅ Yes | Small, index-only |
| **`SetParts` 0x20** | ❌ **No** | ⚠️ **The chunked part payload never crosses.** ≈ 32.9 KB per part is exactly what local storage exists to avoid — see [Storage](#storage-local-sd-card--decided) |
| `SetAutomation` 0x70 | ❓ **Undecided** | See below |

⚠️ **Two instructions the manual needs and the I2C set does not have.** The manual requires this module
to *"load data for a requested song"* and *"save data for the current song"* — neither has an opcode,
because on the I2C bus the master holds the song and the slaves never load or save anything. So the
inherited set covers the runtime traffic but **not** the storage traffic, and the link needs **LoadSong**
and **SaveSong** (song index 1–99, plus the *"not on this card"* reply from
[Keeping the two cards in step](#keeping-the-two-cards-in-step--decided)). That is new protocol surface,
not inherited, and it belongs in OQ 2c.

❓ **Automation may cross, and it does not survive the trip unchanged.** `Automation` is
`{ slaveAddress, target, value }` with sequences of `{ startStep, interval, automations[] }`
(`Models.h:45`, `:87`), resolved on the master by `AutomationController` and emitted as `SetAutomation`
at the right step. Three things break if that is forwarded as-is:

| Problem | |
|---|---|
| **`slaveAddress` has no meaning here** | This module is not on the I2C bus and address 11 is moot. It needs a node id or must be reinterpreted — which is [OQ 2b](#open-questions) (addressing) arriving from an unexpected direction |
| **The `target` space is undefined** | On an I2C slave `target` is an opaque parameter id. For a 16-channel module a target has to name *which channel* **and** *which parameter*, so one byte is unlikely to be enough |
| **It is runtime traffic** | Automation fires on a step boundary, so it competes with transport and possibly clock for the wire — [OQ 2f](#open-questions) |

Automation is therefore recorded as **"probably, but unspecified"** rather than as a settled part of the
message set.

### Storage: local SD card — decided

Part data is **stored on this module's own SD card**, not streamed across the link at playback time. The reason it cannot be streamed: a part is ≈ 32.9 KB, which at 100 kHz in 30-byte chunks is ≈ 1,175 chunks (≈ 4 s) per part and ≈ 18,800 chunks (over a minute) for a 16-part song load — against 48 transmissions for a whole song today.

*The move to serial does not reopen this.* A UART is faster than 100 kHz I2C, but not by the order of magnitude that would make streaming 32.9 KB per part change viable, and the whole point of local storage is that a part change is instant. Local SD stands.

So at run time the Song Manager sends only **song index, part index, and transport**, and this module supplies the part itself. ⚠️ **A part change is not an SD read.** The whole song is already in PSRAM by then, so a part change is a 32.1 KiB PSRAM→RAM copy and the card is not touched at all — the card sees only LoadSong and SaveSong. That is what makes part changes instant and chaining work. See [Memory Model](#memory-model--decided).

**This makes the Teensy 4.1's built-in SD slot a hard requirement of the schematic** (and rules out the Teensy 4.0).

#### Keeping the two cards in step — decided

✅ **The Song Manager dictates the song number, in the read and write commands themselves** *(decided
2026-10-06)*. There is no synchronisation protocol and no handshake to design: this module has no notion
of a "current song" of its own that could drift. Every load and every save carries the song index from the
master, and this module reads or writes `song_<index>` on its own card accordingly.

| Consequence | |
|---|---|
| **No mismatch state exists** | The two cards cannot disagree about *which* song is loaded, because only one of them has an opinion |
| **File naming follows from it** | Files are keyed by the master's song index, 1–99, mirroring the Song Manager's own `song_[index].dat` convention |
| **A missing file is the only failure left** | The master asks for song 42 and this module has no `song_42` — so the link needs a *"nothing here"* reply, which is a message in [open question 2](#open-questions)'s set rather than a separate problem |
| **Local editing stays legal** | Panel edits change this module's copy; the next save writes it under whatever index the master names |

✅ **Writes to the card are master-commanded only** *(decided 2026-10-09)*. Nothing local triggers an SD
write — not edit-mode exit, not a part change. With no master connected the module sits on song 1, part 0
and never writes the card, so there is no path by which a save lands under a stale or guessed index. See
[Memory Model](#memory-model--decided).

⚠️ **The one thing this does not cover is a save that never happened.** If panel edits are not saved
before the master selects another song, they are lost without warning — the master has no way to know the
module has unsaved work, and the manual's save/discard gestures are per *channel*, not per song. ✅ **Ownership
of that gap is settled** *(2026-10-09)*: only the Song Manager switches song, so only the Song Manager decides
whether a switch saves first — this module holds no unsaved state and needs no dirty-tracking. ❓ Which way the
master goes is a **link protocol** item, not a local policy one; see
[open question 34](#raised-by-the-manuals-2026-10-06-revision).

### Programming over the link — new protocol requirement

Because the sequencer owns its own song files, there must be a way to write them without pulling the SD card out of a module buried in the case. **The Song Manager's serial CLI is extended to program the sequencer across the link**: commands typed at the master are forwarded to this module, which parses them and writes its SD card.

*Serial changes the economics here in the right direction* — a UART is a far better fit for forwarding ASCII than chunked I2C was, and the bulk-transfer concern below gets smaller. But it is **the same open protocol question**, not a separate one: forwarded CLI traffic and runtime transport share one link and have to be distinguishable on it.

This needs a new instruction, since the existing opcodes are all fixed-format part data:

| Instruction | Opcode | Purpose |
|-------------|--------|---------|
| **CliCommand** | `0x80` *(proposed — 0x80/0x90/0xA0 are unused in `Common.h`)* | Chunked ASCII command from the master's CLI, terminated and then executed |

Design points to settle:

- **Responses.** A CLI is useless without output. ✅ *Serial makes this easier than it was* — the link is inherently bidirectional, so replies need no equivalent of `Wire.requestFrom()` and no master-polled read protocol. What remains is interleaving: reply text and runtime transport share one wire.
- **Command set.** Simplest is to reuse this module's own serial CLI grammar verbatim, so the same commands work over USB serial and forwarded across the link, with one parser.
- **Timing.** SD writes must never happen while the sequencer is playing, or they will stall step output. Programming should be confined to a stopped or programming state.
- **Bulk transfer.** Writing a whole 32.9 KB part as ASCII CLI commands is slower than the binary path it replaces. Acceptable for editing, but a full song upload will take a while — worth measuring before relying on it for anything time-critical.

⚠️ **Song data now lives in two places.** The Song Manager's SD card holds the song; this module's SD card holds its own copy of the sequencer parts. They can drift. Worth deciding how they are kept in step — e.g. the sequencer's files keyed by song index so a mismatch is at least detectable.

---

## Hardware (Planned)

Not yet designed — pin assignments TBD. Known constraints:

- **Teensy 4.1**, 3.3 V logic. The link to the Song Manager is Teensy-to-Teensy at 3.3 V, so **no level shifting is needed on it**. *(Earlier revisions required shifters for a 5 V I2C bus; that requirement went with the serial decision. The board as fabbed has no shifter on that pair, which is now correct rather than a defect — see the hardware doc.)*
- **SD card slot — required.** Part data lives on this module's own card (see Storage). The Teensy 4.1's built-in slot satisfies this; keep it accessible when planning the internal mechanical layout, since a card swap otherwise means opening the case.
- 8 MB PSRAM mounted, for part storage in `EXTMEM`.
- **160 buttons + 12 encoder switches + 24 encoder quadrature signals** to read. The physical grid (16 columns × 10 rows) maps naturally onto a matrix.
- **480 LED elements** (160 RGB LEDs) and **42 seven-segment digits** to drive. MAX7219 is the established choice in this system (the NTS-1 module daisy-chains three): 48 elements fit exactly one chip per row board — **8 SEG × 6 DIG, 1/6 duty**, because the LEDs are common anode — so 10 chips in matrix mode, plus 6 in 7-segment mode for the digits. 16 total.
- **MIDI DIN:** opto-isolated input (H11L1 or 6N138). The two DIN outputs are duplicates, so they share **one** UART's TX through two independent series-resistor buffers — one UART, not two.
- CLOCK IN and RESET jack input conditioning, matching the other modules.

### USB Host Wiring — Internal Only

No panel connector. The host port feeds an **internally mounted hub**, which the internal synths connect to with ordinary USB cables inside the case.

**Buy a hub module first — revised 2026-09-17.** An earlier decision went straight to a custom PCB and recorded "off-the-shelf module: rejected". Reversed, because the two things that actually gate this design — reliable enumeration, and whether `myusb.Task()` disturbs step timing — are answered on the bench with a £2 module, not by fabbing a board. What buying costs is mechanical integration and long-term sourcing, and neither is knowable until the instrument is assembled.

⚠️ **Buy one with an external 5 V input.** That single criterion removes the VHST question below instead of answering it. A custom board remains stage 2, built only if stage 1 shows a reason, and if built it stays off the ~300 mm master board — a 4-port hub means a high-speed hub IC, a crystal and five differential pairs. Buying criteria, chips to prefer and avoid, cabling and the two bench checks are in [`16-channel-sequencer-hardware.md`](16-channel-sequencer-hardware.md#stage-1--buy-a-hub-module); the stage-2 circuit follows it there.

#### ✅ The hub is chosen — Goobay GB-74456 *(2026-10-11)*

| | |
|---|---|
| Part | **Goobay GB-74456**, "4-port USB hub slim med kabel (USB-A)" — [av-connection.dk](https://www.av-connection.dk/?PNo=GB-74456) |
| Downstream | **4 ports** — 1× USB 3.2 Gen 1 (5 Gbit/s) + 3× USB 2.0 (480 Mbit/s) |
| Upstream | USB-A plug on a **captive integrated cable** |
| Power | **External PSU, 5 V 4 A** *(stated by the human, 2026-10-11)* |
| Enclosure | Aluminium shell, slim consumer form factor |
| Hub IC | ❓ **Not published** |

✅ **It satisfies the one criterion that mattered** — it is externally powered, so the Teensy's VHST pin
stays unconnected and [the VHST question below](#-vusb--vin-and-the-kosmo-5-v-rail) stays closed rather
than becoming a blocking bench measurement.

⚠️ **But it diverges from two of this project's own recorded buying criteria**, both of which sit in the
*avoid* column of the [stage-1 table](16-channel-sequencer-hardware.md#stage-1--buy-a-hub-module). Neither
is likely fatal; both are now bring-up checks rather than settled facts:

| Divergence | Why it was on the avoid list | What it means now |
|---|---|---|
| **It is a USB 3.x hub** | "Two logical hubs in one package, no benefit at MIDI rates" | A SuperSpeed hub exposes a **separate USB 2.0 hub** to a non-SuperSpeed host, and the Teensy 4.1 host is USB 2.0 — so only the 2.0 path should enumerate and the `Device_t`/`Pipe_t` budget is unchanged. ✅ **VALIDATED 2026-12-16 — it enumerates and passes a device through.** A KeyStep Pro reached slot 1 through it. The USB 3.x divergence is not fatal |
| **It is a consumer hub in a shell** | "The PCB is not designed to be mounted" | Mechanical integration is unsolved: an aluminium shell and a captive cable, inside the case. ❓ Mounting method not specified |
| **Hub IC unknown** | FE1.1s / GL850G / CH334F were preferred as proven | Cannot be checked against a datasheet in advance. Read the VID:PID off it once powered — `USBHost_t36` will print it |

✅ **One genuine and substantial gain, which was not the reason for buying it.** Because the hub runs from
its own 5 V 4 A brick, **the Kosmo 40 A rail no longer reaches the USB connectors at all** — see
[USB Power](#usb-power--devices-self-power-but-vbus-must-still-be-present) below. That dissolves the
hazard that made a 500 mA polyfuse mandatory, and it dissolves it properly rather than mitigating it.

Confirmed from the official Teensy 4.1 schematic:

- The host port is a **5-pin header** carrying **VHST, D−, D+, GND, GND**. *The project's symbol and footprint agree on this order, but both derive from the same schematic, so neither confirms physical order.* **Use PJRC's own Teensy 4.1 host cable and this stops mattering** — the adapter comes from the vendor who defines the order, and it terminates in a USB-A socket. The continuity check (two adjacent GNDs against a known GND pin) is only needed if a board with its own header footprint is ever fabbed.
- **`U5` = TPD3S014** on the Teensy already provides the current-limited power switch and ESD protection for the host port, with **`C33` = 100 µF** of bulk capacitance on VHST for inrush. **No external power-switch IC is needed.**
- **`F1` = a 500 mA polyfuse** sits in the USB input path — the ceiling for anything drawn through the Teensy.

Because the port is internal and permanently wired, D+/D− can be a short cable or board trace pair. Still route them as a **90 Ω differential pair** of matched length; USB full-speed is tolerant but the PRO-800 and K-2 will negotiate at 12 Mbit and a sloppy pair invites intermittent enumeration failures that are miserable to debug later.

### USB Power — devices self-power, but VBUS must still be present

The internal synths are mains-powered and draw no operating current from the host port. **That does not mean VBUS can be left unconnected.** A self-powered USB device is required to monitor VBUS and only assert its D+ pull-up when it sees host power — that is how it knows a host is attached. With VHST unconnected, the synths will simply never enumerate.

✅ **Decision, revised 2026-10-11: the hub runs from its own external 5 V 4 A PSU.** This **supersedes**
the earlier decision that "the hub's VBUS comes from the Kosmo 5 V bus". The chosen
[Goobay GB-74456](#-the-hub-is-chosen--goobay-gb-74456-2026-10-11) ships with its own brick, which powers
the hub and presents 5 V on the downstream ports so the synths detect a host and enumerate.

#### ⚠️⚠️ SUPERSEDED BY THE AS-BUILT — the hub is BUS-POWERED *(2026-12-16)*

🔑🔑 **The decision below is wrong about the as-built module, and the bench is the fact.**
The human reports, and the bench confirms: **`J20` pad 1 IS wired. It feeds the hub's upstream
+5 V from the module's own external 4 A PSU, through a 500 mA fuse.** The hub has **no brick of
its own** — the four photos in `kosmo 16 channel sequencer/hardware/usb-splitter/` show an
aluminium shell with one captive cable and **no DC input jack**.

🔑 **So the "external 5 V 4 A PSU" recorded on 2026-10-11 was the MODULE's 4 A PSU, not the
hub's.** The two were conflated, and every consequence drawn from a self-powered hub falls with
it. What is true of the as-built:

- ❗ **`J20` pad 1 is wired, not left open.** The "leave `J20.1` unwired" build rule is **void**.
- ✅ **The 500 mA fuse is fitted** and it is the whole mitigation, exactly as the earlier
  bus-powered branch of this document required. ⚠️ 500 mA is now the ceiling for the hub **and**
  for anything bus-powered on all four ports together. It holds while every synth stays
  mains-powered, which all three are.
- ✅ **The upstream VBUS detect question does not bite.** A self-powered USB device asserts its
  D+ pull-up only when it sees host power — and the hub is a device on its upstream side. With
  pad 1 live it sees 5 V. ⚠️ Had pad 1 been left open as the rule below demanded, the hub might
  never have enumerated. That gap was never written down on the upstream side.
- ⚠️ **The rail that reaches the USB sockets is the module's 4 A supply, not a 40 A one.** The
  40 A figure in the hazard sections below belongs to Case 1. It is still 4 A behind four
  sockets, so the fuse earns its place.

✅ **Validated on hardware 2026-12-16** — see
[the bring-up result](#-usb-host-validated-on-hardware-2026-12-16) below.

The original decision follows, kept because its reasoning about VHST still stands.

---

Wiring, and the one thing not to get wrong:

- **Teensy host header → hub: D−, D+ and GND only.** ⚠️ **SUPERSEDED — the as-built wires four,
  including +5 V on `J20` pad 1.**
- ✅ **Hub 5 V input → its own PSU.** ⚠️ **SUPERSEDED — there is no hub PSU.** **Not** the Kosmo
  rail. The 500 mA polyfuse that the previous decision made mandatory is **no longer required**,
  because the rail is no longer in the path.
- ⚠️ **This holds only if the host header's +5 V leg is left unconnected.** ⚠️ **SUPERSEDED — it
  is connected, behind a 500 mA fuse.** The schematic's `J20` is a
  4-pin header with a `+5V` pin tied to the same net as the sixteen MAX7219s — i.e. the 40 A rail. With an
  externally-powered hub that pin must be **left unpopulated / not wired**. If someone wires it anyway,
  the 40 A hazard returns in full and the polyfuse becomes mandatory again. See
  [the hardware doc](16-channel-sequencer-hardware.md#-a-40-a-rail-reaching-usb-connectors).
- ⚠️ **Leave the Teensy's VHST pin unconnected.** Do *not* tie any 5 V source to VHST — that would
  back-feed the output of the TPD3S014 power switch on the Teensy.
- **GND must still be common** between the Teensy host header and the hub — it is the signal reference for
  D+/D−, not optional. This is also what creates the ground loop discussed below.
- Current drawn from the brick is small: hub logic plus VBUS sensing, not device operating current. The
  [hardware doc's budget](16-channel-sequencer-hardware.md#power-budget) put this at **~0.15 A typical**,
  so **4 A is roughly 25× what the load needs**.

#### ✅✅ USB host — VALIDATED ON HARDWARE *(2026-12-16)*

**The whole host path works. An Arturia KeyStep Pro enumerated through the hub and its sequencer
streamed MIDI into the module.**

```
USB HOST slot 1: device found  VID:PID 1C75:0218  "KeyStep Pro"
USB1 cable 0 90 note on   ch 1  d1 60  d2 100
USB1 cable 0 F8 clock
```

3,870 messages in the first run and 2,202 after a reset, with note-on, note-off and 24 PPQN
clock all parsed correctly.

🔑🔑 **ENUMERATION IS THE TEST, NOT THE NOTES.** A device that appears in a slot has completed
control transfers on D+ and D− **in both directions**, so enumeration alone proves the data
pair. ⚠️ **Power on the device proves ONLY the +5 V wire** — a hub puts 5 V on every downstream
port whether or not D+ and D− are connected at all. Do not read a lit device as a working link.

✅ **This closes three open items at once:**

| Item | Result |
|---|---|
| ❓ Does the USB 3.x hub enumerate under `USBHost_t36` at all — *"the first thing to check on the bench"* | ✅ **YES.** The GB-74456 enumerates and passes a device through. The USB 3.x divergence from the buying criteria is **not fatal** |
| ❓ Is the `J20` wiring right | ✅ **YES**, all four wires, no D+/D− swap needed |
| ❓ Does `myusb.Task()` disturb step timing — bench check (b) | ✅ **Not with one device.** See below |

🔑 **The timing measurement, and the confound it caught.** `Clock`'s largest backlog read **7**
while the serial monitor printed 3,135 lines, and **1** — the floor — with the monitor off and
the same USB traffic flowing. **So the backlog came from `Serial.print`, not from
`usbHost.Task()`.** The board was reset between the two readings, because the backlog is a
high-water mark that never falls. ⚠️ **This is ONE device, not three synths streaming**, so
bench check (b) is answered only in part.

⚠️ **Still owed:** USB MIDI **output** into a synth, three synths streaming together, and
❓ whether the hub has per-port current limiting.

⚠️ **The keyboard is a bench aid, not a fitted part.** It is not one of the three internal
synths and it was removed after the test.

🔑 **The wire colours were never identified from the photos, and they did not need to be.** Six
insulated wires plus a bare drain is not the four-wire USB 2.0 code, so the colours could not be
trusted. The method that worked: wire the four, then let enumeration judge it. **A D+/D− swap
causes no damage**, so one retry with pads 2 and 3 exchanged costs nothing. The bare drain stays
**unconnected at the Teensy end** — it is already bonded to the hub shell, and bonding both ends
builds the loop that the MIDI IN shield rule exists to avoid.

⚠️ **The 40 A hazard is replaced by a 4 A one, not eliminated.** Four unprotected USB-A sockets now sit
behind a 4 A supply instead of a 40 A one. That is a very large improvement and it is the right trade, but
a pinched cable inside the case is still a short with 4 A behind it, and **the brick's own internal
protection is now the entire mitigation** — this hub is not known to have per-port current limiting.
❓ **Unverified:** whether the GB-74456 has per-port limiting or a single shared supply rail. Worth
establishing, because it decides whether one bad cable takes down one port or all four.

❗ **A third mains supply enters the instrument, and the hum log makes that worth checking.** Case 2 now
has the Kosmo PSU, the three synths' own inlets, **and** the hub brick. ⚠️ **Do not assume it adds no
earth path** — most small 5 V bricks are Class II (double-insulated, two-pin, no protective earth), which
would add none, but that is a property of the specific unit and has **not been verified** here. Check for
an earth pin before assuming. This matters because an
[audio hum is already logged against Case 1](README.md) and the USB ground path below is one of the
candidate loops.

❓ **Where the brick's mains comes from is unspecified.** [`power-distribution.md`](power-distribution.md)
covers the AC-01 fused IEC inlet and the 5 V rail; it does not account for a second mains-powered supply
inside the enclosure. Needs settling before the case is wired — internal IEC distribution block, or a
second external inlet.

⚠️ **Commoning the grounds is also what creates a ground loop.** Each synth is mains-earthed through its own inlet *and* reaches the mixer on its audio ground; tying its USB ground to the sequencer adds a second path to the Kosmo chassis bolt. That loop shows up as hum — which is precisely what opto-isolated MIDI DIN exists to prevent, and what moving to USB gives up.

⚠️ **The external brick changes this picture slightly, and not only for the better** *(2026-10-11)*. The loop no longer sits beside the 40 A supply, which helps. But the hub's ground is now referenced to **its own PSU** as well as to the Teensy header, so the number of ground paths meeting at the hub went **up**, not down. Whether that matters depends on the brick being Class II, which is [not yet verified](#usb-power--devices-self-power-but-vbus-must-still-be-present).

**Decision: run without isolation, and if hum appears fit an inline full-speed USB isolator dongle** upstream of the hub (~£30–60, a finished product, no board work). An earlier version of this decision required laying out a split ground plane and a DNP isolator *now*, on the grounds that a split plane cannot be retrofitted. That is true of a board you fab, but it is not an argument for fabbing one — with a bought module the retrofit is buying a second bought thing. The in-case loop area is small and the hum already logged against this system more likely comes from the external Pi/UMC1820 path, so clear that first. See [the isolation barrier](16-channel-sequencer-hardware.md#the-isolation-barrier--build-it-in-populate-it-later).

This arrangement still sidesteps the VUSB/VIN question below entirely — the hub is fed from its own PSU and never depends on VHST, so it works whether or not those pads are cut.

### ⚠️ VUSB / VIN and the Kosmo 5 V Rail

The module is powered from the Kosmo 5 V bus **and** will have a USB cable plugged into the Teensy whenever it is programmed or debugged over the serial CLI. PJRC is explicit that power must not be applied to VIN while a USB cable is in use, unless the **pair of pads on the underside of the Teensy is cut** to separate VUSB from VIN. **Cutting those pads is mandatory here** — record it as an assembly note on the schematic rather than leaving it as tribal knowledge.

*Cutting the pads is still mandatory for the reason above (external power + a USB cable), but it does not affect USB host operation — the hub is fed from its own 5 V 4 A PSU and never relies on VHST, so no bench measurement is needed.*

❓ **The question this avoids, recorded in case it ever matters:** after the pads are cut, is VHST still live with no USB cable attached? It depends on which side of the cut the host power switch sits, and `F1` being described as in "the USB input path" hints at the VUSB side but does not settle it. **Buying a hub with an external 5 V input means never needing the answer** — which is the point. A bus-powered module would make this a blocking measurement, because the failure mode is synths that enumerate on the bench and go silent in performance.

✅ **Satisfied by the chosen part** *(2026-10-11)*. The [Goobay GB-74456](#-the-hub-is-chosen--goobay-gb-74456-2026-10-11) has an external 5 V 4 A PSU, so this question stays closed and no measurement is needed. ⚠️ It reopens as a **blocking** measurement if the hub is ever swapped for a bus-powered one.

A full hardware architecture pass — I/O budget, board split, and KiCad hierarchical sheet structure — follows this document.

---

## Firmware

Location: `firmware/v1/16-channel-midi-sequencer/`, in the module's own git repo.

**Status: In progress.** ✅ Steps 2 to 6 of the manual's first sequence were validated on
hardware on 2026-12-07. ⚠️ **The 2026-12-08 restructure moved every button handler, the mode,
the mute state and the two control-row LEDs into `UI`, so that validation is owed again.**
Everything else is unwritten or untested.

| File | Contents |
|---|---|
| `16-channel-midi-sequencer.ino` | The sketch. It owns the 16 `Models::Channel` structs and 16 `SequencerMachine` instances, and it wires one machine to each channel. Commands: `i`, `s`, `d`, `c`, `l`, `e`, `+`, `-` at 115200 baud |
| `src/PanelTypes.h` | `ButtonType`, `PressedButton`, `PressedButtons`, the seven `Colour` codes, `SEG_BIT` and `UiMonitor`. It includes neither `UI.h` nor any machine, so a machine declares its handlers without `UI.h` |
| `src/UI.h` | **`class UI`** — the panel and the panel logic. The 160 buttons, the 160 RGB LEDs, the 74HC165 chain, the debounce, the long press, the selected channel, the mode of each channel, the mute state of each channel, the two control-row LEDs, the 16 machine pointers and the call into the machine of the selected channel |
| `src/MidiController.h` | `Midi::MidiController` — a singleton. It sends every MIDI message to the DIN pair and to the USB host devices |
| `src/models/Step.h` | `Models::Step`. 16 bytes, as the Data Model section specifies. Data only |
| `src/models/Channel.h` | `Models::Channel`. 128 steps and 8 channel bytes, 2,056 bytes in all. Data only |
| `src/ChannelHelper.h` | `ChannelHelper` — the helper class that sets the default values. `ResetStep()`, `Reset()` and `ResetAll()`. The model structs hold no functions |
| `src/machines/Machine.h` | `Machines::Machine` — the abstract base. `Type`, `Mode`, `Create()`, `Pulse()`, `Run()`, `Colour()`, `Repaint()`, `ChannelData()` and the two step handlers |
| `src/machines/SequencerMachine.h` | `Machines::SequencerMachine`. The three step gestures and the step-LED paint. `Pulse()` is empty |

⚠️ **There is no `Shell` class.** `src/Shell.h` is deleted. The LED compositor, the encoders,
the step-settings panel, the clock and the control link do not exist.

### UI is an object, and UI owns the logic

✅ **`UI` is a class, and the sketch injects one instance into each machine**
*(from the human, 2026-12-07)*.

✅ **`UI` handles every button and it calls the machine of the selected channel directly**
*(from the human, 2026-12-08)*. There is no listener interface on the machine and there is no
intermediate class. The earlier design had the handler bodies in three places — the
`UiListener` interface, a `Shell::Adapter` that only forwarded, and the `Shell` itself — and a
single button release passed through three dispatch tables before anything acted.

| `UI` owns | Rule |
|---|---|
| The 16 machine pointers | `AttachMachine(i, machine)`. The sketch owns the machine objects and calls `Create()` on each one first |
| The selected channel | A short press of a yellow button selects that channel. `SelectChannel()` |
| The mode of each channel | A **long press** of a yellow button changes that channel between Play and Edit, and it selects the channel. `ToggleMode()` |
| The mute state of each channel | A **press** of a green button inverts `Channel.Mute`, **on any channel**. `ToggleMute()` |
| The channel select LED | Solid in the machine colour when the channel is selected and in Play. Blinks between the machine colour and red in Edit. Dark when the channel is in Play and not selected, because that LED is the MIDI activity indicator and there is no clock |
| The channel state LED | Green when the output of the channel is enabled |
| The used-modifier rule | Each held button of a gesture gives no event on its release |
| Nothing on the step rows | `UI` sends each step event to the machine of the selected channel and calls `Run(now)` on that machine. The machine paints all 128 step LEDs |

The sketch owns the 16 `Models::Channel` structs, 32,896 bytes in on-chip RAM. A channel
outlives its machine, because the machine type of a channel is selectable, so the channel data
cannot live inside the machine object.

The four rules that `UI` applies before a machine sees anything are in the
[machines doc](16-channel-sequencer-machines.md#what-ui-decides-before-a-machine-sees-anything).
Two of them are new on 2026-12-08:

- ✅ **A step button reaches a machine only when a channel is selected** *(from the human)*.
- ✅ **A new selection ends an edit session** *(from the human)*. Channel X returns to Play mode
  when the operator selects channel Y. ⚠️ The code ends the session and **keeps** the steps
  that the operator wrote, because there is no snapshot and no undo. ❓ Not decided.

⚠️ **`UI` does not own the clock.** When the clock arrives, something must call `Pulse()` on
**every** machine, because a channel sends MIDI also when it is not the selected channel. The
human put the clock out of scope on 2026-12-07.

✅ **ANSWERED. `UI::Pulse()` owns the fan-out** *(2026-12-08)*, and `Clock` on the CLOCK IN jack
drives it *(2026-12-13)*. The paragraph above records the open question as it stood.

#### What a green release means

❓ **Open.** The machines doc says **single click** of the green button, but it gives no rule to
separate that click from the release of a green button that was a held modifier. Press and hold
green, press a step button to set the length, then release green: the release looks exactly
like a single click, and the channel output would change state.

`UI` marks **every** held button of a gesture as used when it delivers that gesture. A used
button gives no event on its release. This is the same mechanism that the long press uses, and
it covers the copy-a-step gesture as well as the length gesture. ⚠️ **This rule is my decision,
not a planning decision.** The human must confirm it or replace it.

### Your first sequence, steps 2 to 6

The sketch runs steps 2 to 6 of
[Your first sequence](16-channel-sequencer-user-manual.md). ⚠️ **Step 1 and the clock are out
of scope**, which the human decided on 2026-12-07. Nothing starts and nothing plays.

⚠️ **Status: executed — awaiting validation.** The human ran these five steps on the panel on
2026-12-07, against the earlier `Shell` code. The 2026-12-08 restructure rewrote the path that
steps 2, 3 and 6 take, so **the run must be repeated**.

| Step | The manual | The code |
|---|---|---|
| 2 | Long press the yellow button of channel 1. The channel select LED blinks between yellow and red | `UI` fires the long press at 2000 ms. `UI::Dispatch()` calls `ToggleMode(0)`, which sets `Mode` to `Edit`, then `SelectChannel(0)`. `UI::PaintControlRows()` blinks yellow against red at 250 ms per half |
| 3 | Press the green button of channel 1. The channel state LED shows green | `UI::Dispatch()` calls `ToggleMute(0)`, which clears `Channel.Mute`. `UI::PaintControlRows()` paints green. ✅ This now works on **any** channel, selected or not |
| 4 | The first 16 step LEDs show white | `SequencerMachine::Run()` paints step 1 to step `LastStep` white when the step is off. `ChannelHelper::Reset()` sets `LastStep` to 16, which the manual requires |
| 5 | Press a step button. That step LED changes from white to yellow | `SequencerMachine::OnStepButtonPressed()` inverts `Step.State` and writes NOTE 1 = 57. `Run()` then paints that LED yellow |
| 6 | Long press the yellow button of channel 1. The LED shows solid yellow | The same path as step 2 sets `Mode` back to `Play`. The LED is solid because channel 1 is still the selected channel |

✅ **All 160 buttons load.** The human repaired net `/165_SH{slash}LD` on 2026-12-07 with patch
wires from the main board to the 74HC165 chips of slots 5 to 8. ⚠️ **Two single buttons stay
dead: `row4` STEP 6 and `row7` STEP 9.** Step 5 works on every other step button.

The two other channel rows are dark at the start, which is correct. A channel select LED in
Play mode and without the selection is the **MIDI activity indicator**, and there is no clock.

### The panel index range

A panel index is `row x 16 + column`. Column 0 is at the left of the panel. Row 0 is slot 1.
The three button roles then fill three continuous blocks:

| Panel index | Panel rows | Role | What `UI` does |
|---|---|---|---|
| 0 to 15 | 1 | Channel select, yellow | `UI` selects the channel, or changes its mode on a long press |
| 16 to 31 | 2 | Channel state, green | `UI` inverts the mute state of that channel |
| 32 to 159 | 3 to 10 | Step, black | `UI` calls `OnStepButtonPressed(stepIndex, pressed)` on the machine of the selected channel |

`UI` corrects two hardware reversals, so no caller sees them. The row order needs no
correction. The main-board copper gives slot 1 to read position 0. The column order is the
opposite of the reference designators. Panel column `c` is `/BTN_(15-c)` and LED `D(16-c)`.
No net name shows this.

### Long press

✅ **Implemented 2026-12-07** to the rules that the
[machines doc](16-channel-sequencer-machines.md) already fixes in its generic layer.

| Rule | Value |
|---|---|
| Threshold | **2000 ms** — `UI::LONG_PRESS_MS`. ✅ *Raised from 1000 ms to 3000 ms on 2026-12-07, then lowered to **2000 ms** on 2026-12-12, both by the human* |
| When it fires | **Once**, at the threshold, while the button is still down |
| On the release | That button emits **no press**. The long press consumed it |
| Held form | A **continuous bitmap**, not enter and exit events |

The doc asks for long press as two different things, so `UI` gives two forms:

- **As an event** — `UI` acts on the long press itself for the yellow row, and it calls
  `Machine::OnStepButtonLongPressed()` for a step. Use this for a gesture that acts one time,
  such as the yellow button that enters programming mode. A long press of a green button does
  nothing, and ❓ no document gives it a meaning.
- **As a held modifier** — `IsLongPressed(index)` and `LongPressedRow(row)`. Read them each
  pass. Use these for a momentary layer, such as the ALT layer of a step. The machines doc
  argues against enter and exit callbacks here, because they force per-machine mutable state
  that must be kept in step with the panel.

`pressed` means the same thing in a long press as in a release: the **other** held buttons.
`UI` leaves the long-pressed button out of that list, although it is still down.

**A long press of the yellow button also selects the channel**, which the manual requires.

⚠️ **The LED blink is not in a compositor.** The manual asks for a blink between the machine
colour and red in programming mode. The machines doc gives all LED timing to one frame
compositor with a global wall-clock phase, and **no module owns that compositor yet**.
`UI::PaintControlRows()` blinks the LED itself, at `UI::BLINK_MS` of 250 ms per half, so that
you can see the gesture work. That rate is a placeholder — see the open questions below.

### A handler runs on the release

The held buttons give a gesture its meaning. An example is the `lastStep` gesture: hold the
green button, then press a step button. The set of held buttons is complete only when the
operator lifts the last finger. Therefore each gesture acts on the release, and it gets a
`PressedButtons` list of the buttons that the operator still holds. `UI` removes the released
button first. The list holds a maximum of ten buttons.

### Differences from the UI diagrams

❓ marks a difference that the human must settle.

| File | The diagram | The code, and the reason |
|---|---|---|
| `UI.h` | `StepButtonPressed` names `rowIndex` (0-7) and `columnIndex` (0-15). The call in the same diagram passes one `index-32` | The code follows the call. One `stepIndex`, 0 to 127. This matches the step numbers in the user manual. `stepRowOf()` and `stepColumnOf()` give the other form. ❓ |
| `UI.h` | `byte _selectedChannelIndex = -1` | A `byte` cannot hold −1, and the diagram needs the −1 value. The code uses an `int8_t`. A value of −1 means that no channel is selected, and no step button reaches a machine in that state |
| `UI.h` | A `UiListener` interface, and a machine that registers itself | ✅ **Removed 2026-12-08 by the human.** `UI` calls the machine of the selected channel directly. `UiMonitor` remains, for the serial event log only. It reads the events and it changes nothing |
| `UI.h` | The MAX7219 code sets `SCANLIMIT` to `0x07` | The code sets `0x05`. Only `DIG_0` to `DIG_5` are wired. Eight digits waste 25% of the duty cycle. The RGB comment in the same code asks for `0x05`, and `row_board_button_test` sets `0x05` |
| `UI.h` | `PressedButtons` has `any` and `single` | The code adds `count()` and `at(i)`. They read the same list. Gestures that use three fingers need them |
| `Channel.h` | `Machine: IMachine` | ✅ **The pointer is removed 2026-12-08.** `UI` holds the 16 machine pointers, so nothing read the field. `sizeof(Channel)` is now exactly the 2,056 saved bytes. ❓ **The save file still needs a `machineType` byte**, which would make a channel 2,057 bytes |
| `Channel.h` | `LastStep` **and** `Length` | The Data Model states that `lastStep` **is** the panel LENGTH control, and that both names mean one field. The code keeps both. ❓ **`Length` has no use in the code** |
| `Channel.h` | `Mute: ON/OFF` | ✅ **The `OnOff` enum is removed 2026-12-08 by the human.** `Mute` is a `bool`, and `true` means no MIDI output. `Step.State` is a `bool`, and `true` means an active step. The Data Model gives an `enabled` byte, which has the opposite sense to `Mute` |
| `Channel.h` | — | ✅ **The model structs hold no functions, 2026-12-08 by the human.** `ChannelHelper` sets every default value. ⚠️ Nothing is initialised until `ChannelHelper::ResetAll()` runs, which `setup()` does first |
| `Machine.h` | `Mode: play,` | The list is incomplete. The Modes section gives two modes, Play and Edit. The code uses those two. The sequencer example writes `step-edit`, which the code reads as Edit |
| `Machine.h` | "the machine only ever read values (except LED states)" | ✅ **Settled 2026-12-07.** The note was about memory, and a reference already gives that saving: a machine keeps a 4-byte pointer, where a copy of a channel is 2,056 bytes and 16 copies are about 33 KB. `const` costs no RAM, so it is not part of the saving. The gestures write, so the reference is not `const` |
| `Machine.h` | — | The code adds `Colour()`, `Repaint()` and `ChannelData()`. None is on the diagram. `UI` composes the channel select LED, so it must ask the machine for its colour. A machine cannot see the selection, so it cannot know that its step LEDs now belong to another channel. `UI` reads the mute state through `ChannelData()` |
| `SequencerMachine.h` | `OnStepButtonPressed = ui.StepButtonPressed` | C++ cannot assign a method of one object to another object. `UI` calls the method on the machine of the selected channel |
| `SequencerMachine.h` | `channel.lastStep = stepIndex` | ✅ **Settled 2026-12-07.** `LastStep` is 1-indexed and its maximum is 128. It is a **count**, like the length of an array, so code that iterates the steps subtracts 1. The code writes `stepIndex + 1` |
| `SequencerMachine.h` | Green-hold plus a step sets `lastStep` | ✅ **Settled 2026-12-07: the MACHINE owns this gesture**, because its result differs by machine type. A drone machine has no last step, so green plus a step does nothing there. ⚠️ **This supersedes the precedence table of the [machines doc](16-channel-sequencer-machines.md)** |
| `SequencerMachine.h` | `channel.steps[stepIndex].state != channel.steps[stepIndex].state` | `!=` compares. The manual asks for a toggle, so the code toggles the state |
| `SequencerMachine.h` | The copy block writes `channel.steps[index]` | `index` has no declaration. The code writes `stepIndex`. One struct assignment copies all 16 bytes, so the field list is not needed |
| `SequencerMachine.h` | A step press only toggles the state | The manual gives two more results: an active step gets **NOTE 1 = A3**, and the press **selects the step for the encoders**. The code does both. The selected step is run-time state on the machine |
| `SequencerMachine.h` | — | ✅ **Settled 2026-12-07: use the normal MIDI note range.** The code uses note **57**, which is A3 when middle C is 60 |
| `MidiController.h` | `Pause` | ✅ **Settled 2026-12-07.** A pause is a stop that keeps the current step. MIDI has no pause message, so `Pause()` sends Stop, `0xFC`. ✅ **`Start()` then sends Continue, `0xFB`, when the transport is paused**, because Start `0xFA` makes external gear return to its own first step. `MidiController` keeps the paused state, and `IsPaused()` reports it. ✅ A pause and a stop both flush the notes with `SendAllNotesOff()`, which sends CC123 on all 16 channels. ⚠️ Some synths ignore CC123, and the docs name a tracked note-off list first, so the scheduler must still keep that list for the gate lengths |

⚠️ **These differences change the save-file format.** `Step` is still 16 bytes. A `Channel` is
**2,056 saved bytes**, not the 2,055 that the Data Model specifies, and `sizeof(Channel)` now
equals that number exactly. A part becomes 32,896 bytes and a song becomes 526,336 bytes. If
the `machineType` byte comes back, a `Channel` becomes 2,057 bytes. `Channel.h` holds the
arithmetic and a `static_assert`.

### The clock stub and the playhead *(2026-12-08)*

⚠️⚠️ **SUPERSEDED on 2026-12-13 for the clock. The jack is implemented.** Read
[The CLOCK IN jack](#-the-clock-in-jack-is-implemented-and-validated-2026-12-13) first. `src/Clock.h`
still holds the software clock described below, but it is now the **second** source and the CLOCK IN
jack on Teensy pin 15 is the default. The playhead notes below stand unchanged.

**The software clock, kept as a bench aid.** It generates its own pulses at a fixed tempo, so the
sequencer runs with no jack connected. Send `j` to select it.

- `PPQN` is 24. `DEFAULT_BPM` is 120. The period is `60000000 / (bpm * 24)`, which is
  20,833 microseconds at 120 BPM.
- `MIN_BPM` is 20. `MAX_BPM` is 300. `MAX_CATCHUP` is 4 pulses. The clock drops a larger
  backlog.
- `Clock::Update()` emits each pulse that is due. `EmitPulse()` sends MIDI clock `0xF8` and
  then calls `UI::Pulse()`.
- 🔑 **`UI::Pulse()` owns the fan-out to all 16 machines.** This answers the open question of
  2026-12-08. The `Shell` is gone, so `UI` took the job.
- `UI::PulseIntervalMicros()` measures the real gap between two pulses. The machines use it
  to compute gate lengths. The guard accepts a gap between 2,000 and 200,000 microseconds,
  which is 12 BPM to 1,250 BPM.

**Serial commands for the clock:** `p` starts and stops. `u` pauses. `x` resets. `[` and `]`
change the tempo by 5 BPM. `k` turns the MIDI clock output on and off.

**Step colours in `SequencerMachine`:**

| Constant | Value | Meaning |
|---|---|---|
| `COL_STEP_INACTIVE` | `COL_WHITE` | A step inside the loop that holds no note |
| `COL_STEP_ACTIVE` | `COL_YELLOW` | A step inside the loop that holds a note |
| `COL_STEP_PLAYHEAD` | `COL_RED` | The step that plays now. ⚠️ **Changed from `COL_GREEN` to `COL_RED` by the human.** The change sat uncommitted on disk before the 2026-12-12 session, and that session carried it into a commit. ❓ Confirm that red is the colour you want |

**The selected step blinks** *(the human's request, 2026-12-28)*. In **Edit mode** the step
that the encoders edit blinks between **its own colour** and **black**, at `UI::BLINK_MS`,
which is 250 ms. The same rule runs on the sequencer machine, the chord machine and the drum
machine, because all three hold a `_selectedStepIndex` and all three take the sequencer's step
gestures. The drone machine has no step sequence, so it has no selected step.

- 🔑 **The blink reads the same constant as the channel select LED**, so the two blinks stay
  in step from one value. `Run()` already receives `millis()`, so the blink needed no timer.
- 🔑🔑 **THE LIT PHASE KEEPS THE STEP'S OWN COLOUR.** It first used the **machine colour**, and the
  human changed it the same day, once the press rule began to read the active state. **That state
  has to stay readable:** an active sequencer step blinks **yellow** against black and an inactive
  one blinks **white** against black, so the operator can see what the next press will do. See
  [A step press takes three paths](#-a-step-press-takes-three-paths-2026-12-28).
- ⚠️ **The blink OVERRIDES the playhead** on its dark phase. On the lit phase the playhead colour
  is the step's own colour, so a playhead sitting on the selected step now blinks **red** against
  black.
- 🔑 **A step PAST `LastStep` falls back to the MACHINE COLOUR**, because it has no colour of its
  own and would otherwise blink black against black and vanish. A press selects any step, so the
  encoders can edit a step outside the loop, and the operator must be able to see it.
- ⚠️ **On the drum machine nothing edits the selected step yet**, because that machine
  implements no encoder. The blink marks the step that the last press selected.
- ⚠️ **No document asks for this blink.** It is the human's call of 2026-12-28.
- ⚠️ **Executed — awaiting validation.** It is not run on hardware.

⚠️ **The playhead colour is not a free choice on this panel.** The MAX7219 intensity register
covers one whole fin of 16 steps, so no code can dim one LED. Colour is the only control.
White uses 3 dies, yellow uses 2 and green uses 1, so a 1-die playhead reads clearly against
white. ⚠️⚠️ **The fin in slot 3 has an intermittent fault, and no playhead colour avoids it.**
Read `docs/16-channel-sequencer-hardware.md` → "The green plane and the LOAD pin".

### ✅✅ The CLOCK IN jack is implemented and validated *(2026-12-13)*

✅✅ **VALIDATED ON HARDWARE 2026-12-13.** The human connected an external clock source and
reported *"it works"*. ⚠️ **What that covers is the pulse path: an edge on the jack reaches the
module and the module plays.** These are **not** exercised and stay owed: the clock-loss stop,
the measured BPM read against the source's own display, the phantom rejection count staying at
0, the largest backlog, and `j` in both directions.


`src/Clock.h` now has **two sources** and it starts on the external one.

| Source | What it is |
|---|---|
| `SOURCE_EXTERNAL` | The CLOCK IN jack. An interrupt on the **rising edge of Teensy pin 15**. The default |
| `SOURCE_INTERNAL` | The software clock of 2026-12-08. It stays, as a bench aid with no jack connected |

**The pin comes from the netlist, not from a pin table.** `docs/16-channel-sequencer-hardware.md`
→ "Clock — a hardware pass-through" records the built path: `J21` CLOCK IN → `D20` → `R68` 1 K /
`R69` 100 K → `U12` gate C → gate D → `U12` pin 8 → `R70` 2K2 / `R71` 3K3 divider → `/CLOCK_IN` →
**pad 37 = pin 15**. The divider presents 3.00 V at a 5 V rail.

🔑 **The pin takes `pinMode` `INPUT`, never `INPUT_PULLUP`.** The internal pull-up would fight the
3.3 kΩ lower leg of the divider. `R69`, the 100 kΩ to ground on the 5 V node, already holds the pin
low with nothing patched.

🔑 **The interrupt does no work.** `clockIsr()` counts the edge, stores `micros()` and returns.
`Clock::Update()` does everything else, from `loop()`. A pulse handled inside the interrupt would
corrupt a panel frame, because `SendToMaxChain()` holds `noInterrupts()` for about 350 µs and the
MIDI sends block.

🔑 **A pending edge is not lost while interrupts are off.** The pin latches it and the handler runs
when interrupts return. Only a **second** edge inside that window merges with the first. The
shortest period the module accepts is 8,333 µs, at 300 BPM, against ~350 µs of blocking.

**Six readings had no document behind them. Each one is a gap in the plan, not a decision.**

1. ⚠️ **The external clock is the transport.** The jack carries no start, stop or continue, and the
   panel has no transport button. The user manual says *"When you start the clock, midi notes will
   be sent"*, so **the first edge of a run starts the transport** and sends MIDI Start `0xFA`.
   ❓ Open question 2 still owns the real transport, and the control link may yet take this job.
2. ⚠️ **The clock-loss timeout is 2,000 ms, copied from the Drum Sequencer.** The spec asks for this
   to be confirmed and it is still **not** confirmed. On a loss the clock calls `Stop()`, which sends
   the note-offs and returns every track to step 1, and the sketch prints `CLOCK LOST`.
   ❓ Whether a loss should **stop** (step 1) or **pause** (keep the counters) is not decided. The
   code stops, because the Drum Sequencer resets.
3. ⚠️ **The external source has no catch-up cap.** `MAX_CATCHUP` of 4 pulses still guards the
   internal clock, but `UpdateExternal()` emits **every** edge the jack delivered. Dropping one would
   put every step counter behind the master clock for ever. `BacklogHighWater()` records the largest
   backlog that one `Update()` ever took, and `i` prints it.
4. **A phantom-edge guard of 1,000 µs sits in the handler**, as the hardware doc asks for alongside
   the Schmitt trigger. An edge inside 1,000 µs of the last one is counted as rejected and dropped.
   1,000 µs at 24 PPQN is 2,500 BPM, so no real source reaches it. `i` prints the rejected count.
5. **`p` arms and disarms on the external source.** It no longer starts and stops. An armed module
   plays whenever the jack pulses. A disarmed module counts each edge and drops it, which silences
   the bench without unplugging the clock. On the internal source `p` keeps its old meaning.
6. **The measured tempo is taken over one whole quarter note**, 24 pulses, so one jittery edge does
   not move it. `MeasuredBpm()` reads 0 until 24 pulses have arrived. `Bpm()` keeps its old meaning
   and now describes the **internal** clock only, as do `[` and `]`.

**One behaviour changed on both sources.** `Start()` now sets `ppqn` to 0 unless the module is
paused, so a fresh start takes its beat phase from pulse 1. A continue keeps the phase, which is
what `Pause()` is for.

**New and changed serial commands:**

| Key | What it does |
|---|---|
| `j` | Changes the clock source between the CLOCK IN jack and the internal clock. It stops the transport first, so no note hangs across the change |
| `p` | Arms or disarms on the external source. Starts or stops on the internal source |
| `i` | Now prints the source, the armed state, whether a signal is present on the jack, the measured BPM, the edges received, the edges rejected as phantom, the largest backlog and the milliseconds since the last edge |

🔑 **`i` names the fault when no edge has ever arrived.** It prints a four-item check: the source
runs at +5 V and 24 PPQN, the cable is in CLOCK IN and not CLOCK OUT, `U12` the 74HCT14 is fitted,
and `j` runs the internal clock to prove the firmware. ⚠️ **Item 3 earns its place from this rig's
own record** — MIDI IN was silent for a whole session because `U11`, the 6N138, was not in its
socket. **Confirm every socketed chip is in its socket before you trace a net.**

⚠️ **The RESET jack is NOT implemented.** `J19` reaches **Teensy pin 14** with `R24`, a 10 kΩ
pull-up to `/TEENSY_3V3`, so it is active LOW. The hardware doc records `D19` as **fitted
backwards, which makes the pin unable to pull low**, and the fix list deletes `D19`. ❓ Nobody has
recorded whether that rework was done on the arrived board. The spec asks RESET to return every
track to step 0 with `ppqnCounter` at 0, which `UI::ResetSequences()` already does, so the work is
one pin and a debounce once the diode question is answered.

⚠️ **Not exercised, and these are what a bench pass must cover:** an edge on the jack at all, the
auto-start, the clock-loss stop, the measured BPM against the source's own display, the phantom
rejection count staying at 0, and `j` in both directions.

### The channel select LED shows note activity *(2026-12-08)*

`UI::PaintControlRows()` paints the select row in four states, in this order:

1. The channel is in Edit mode. The LED blinks between red and the machine colour at
   `BLINK_MS`, 250 ms.
2. The channel is selected. The LED holds the machine colour.
3. `Machine::NoteFlashActive()` is true. The LED holds the machine colour for
   `NOTE_FLASH_MICROS`, 60 ms, after each note-on.
4. No condition above is true. The LED is dark.

🔑 State 3 needs no transport state. A muted channel never reaches its note-ons, and a
stopped clock sends none, so both go dark with no test for them.

### MIDI note entry from the DIN input *(2026-12-08)*

The operator holds a step button and plays a key. The step takes up to four notes.

- `UI::PollNoteEntry()` runs in each `Update()`. It needs all three of these at the same
  time: a channel is selected, that channel is in Edit mode, and one step button is held.
- ✅ Edit mode is required. The user manual puts "Change notes via external midi keyboard"
  under "Changing the sequence", which opens with "Changes are only possible while the
  channel is in edit mode".
- `Machine::OnNoteEntry(stepIndex, note, velocity)` writes the note. It fills NOTE 1 to
  NOTE 4 in order. When all four hold a note, the list shifts and the new note takes NOTE 4.
- The velocity writes `Step.Volume`. The step then sets `State` to true.
- 🔑 `UI` marks the held step button as used, so its release gives no event. Without that
  rule the release toggles the step off again and overwrites NOTE 1.
- ❓ The gesture does not capture LENGTH. It does not filter on `Channel.MidiInChannel`.
  **Neither point is decided.**

#### ✅ The DIN input works — the opto-coupler was missing *(2026-12-09)*

**`U11`, the 6N138 opto-coupler, was not fitted.** The human inserted it on 2026-12-09. The
input received MIDI at once. The silence had one cause, and it was an empty socket.

🔑🔑 **A missing chip and a mis-wired net give the same symptom.** Both give total silence
and no damage. **So confirm that every socketed chip sits in its socket before you trace a
net.** The 2026-12-08 session ran a net-level diagnosis against a part that was not there.

- `Midi::MidiController::PollDin()` parses Serial2. It handles running status. It treats a
  note-on with velocity 0 as a note-off. ✅ Proven by the received notes.
- Serial command **`m`** prints every received byte as hex, and prints a decoded line for
  each note-on. `i` prints the total byte count.
- ✅ The firmware port is correct. The netlist gives Teensy pin 7 as `/MIDI_IN_POST_OPTO`,
  which is Serial2 RX2, fed from `U11` pin 6 and `R20`.
- ✅ The `J13` socket wiring is correct as built. That excludes the reverse-biased-LED
  theory for this fault. ⚠️ The silk difference between the three headers is still real —
  MIDI IN reads `D4, D5` and both OUTs read `GND, D5, D4` — so read the silk per socket on
  any future cable.
- ⚠️ A working MIDI OUT still proves nothing about the input. OUT uses Teensy pin 8 through
  `U12`, with no opto-isolator.
- ⚠️ `SendToMaxChain()` and `SendToMaxChainPerChip()` hold `noInterrupts()` across a whole
  20-byte shift. One DIN byte takes 320 microseconds at 31250 baud. ❓ **The interrupt-off
  window is still not measured.** It is no longer tied to an observed fault.
#### ✅ The firmware was never at fault — the opto was *(2026-12-09)*

Note entry wrote no step. The cause was hardware, and it was outside this firmware: `U11`
was a 6N138 salvaged from a ten-year-old system, and its output edges were too slow.
**A transmitted `0x90` arrived as `0x80`** — one lost bit — and `0x80` is a note-off, which
`PollDin()` drops by design. No note-on ever reached the gesture. Full bench narrative, the
bit-level signature and the three reusable tests:
[hardware doc](16-channel-sequencer-hardware.md#-the-received-bytes-were-corrupt--the-opto-was-a-tired-salvaged-part-2026-12-09).

**Three firmware changes came out of the session, and they stay.**

1. ⚠️⚠️ **`src/UI.h` carried a stray `kosmo` appended to a code line** — `SelectChannel()`,
   at `if (channelIndex >= CHANNELS) return;kosmo`. **This is the second time this corruption
   has hit this firmware.** The first hit a comment in `src/MidiController.h` on 2026-12-08
   and reached a commit. This one is on a code line, so **the sketch could not compile**, and
   the binary on the Teensy was older than the file on disk. ✅ Fixed. 🔑 **Grep a file for
   `kosmo` and `tobyd` before you trust any compile result.**
2. ✅ **The serial command `m` prints the reason a note reaches no step.** The gesture needs
   three conditions at one time, and it failed silently before. The monitor now prints one
   of: `NO CHANNEL IS SELECTED`, `channel n is in PLAY mode`, `NO STEP BUTTON IS HELD` with
   the held count, or the write itself as `note nn vel vv -> channel c step s`. 🔑 That trace
   is what proved the firmware path end to end while the hardware was still broken.
3. ⚠️ **A serial command `b` switched the DIN baud between 31250 and 3125. It did its job and
   it was REMOVED the same day, 2026-12-09, at the human's request.** `i` still prints the
   rate, now as the constant. To repeat the test, change `MIDI_BAUD` in `src/MidiController.h`
   and patch MIDI OUT A into MIDI IN. A comment at that constant says so.

🔑 **The signature of a rejected gesture**, kept because it is still true: the step turns
**on** with NOTE 1 = **57**, A3. `UI` marks the held step button as used only after a
successful write, so a rejected gesture leaves the plain release-toggle to run, and that
writes the default note.

✅✅ **VALIDATED on hardware 2026-12-09.** The human connected the MIDI keyboard and wrote
notes into steps. The gesture works: a channel in Edit mode, one step button held, a key
struck. ⚠️ **What validation covered is one keyboard writing notes.** These are not exercised:
the fifth note that shifts the list down, note entry on a channel other than 1, and note
entry while the transport runs.

❓ The gesture captures **no LENGTH** and does **not** filter on `Channel.MidiInChannel`.
Neither point is decided.

### The chord machine *(2026-12-13)*

**Status: Executed — awaiting validation.** ⚠️ **Nothing here has run on hardware.**
`src/machines/ChordMachine.h` is the **third machine of the five**. The machine colour is
**cyan**. `src/Scale.h` is new and it carries the four scale masks that this machine needs.

The manual: *"Variant of the sequencer with focus on playing chords. Each step is a 3 note
triade with optional 2 additional notes and a single bass note. A total of 6 notes can be
played per step. Default channel divider is 4 (every step is a 1/4 note)."*

#### 🔑🔑 The four NOTE bytes do not hold four MIDI notes

This is the clearest case of machine-owned meaning in the whole module, and it is the one
place where reading a byte the wrong way produces a plausible, wrong result.

| Byte | Meaning on the chord machine | Range |
|---|---|---|
| NOTE 1 | **The root**, as a MIDI note. The triad adds a major third and a fifth, each snapped into the scale | 0–127 |
| NOTE 2 | **The 4th note of the chord**, as a scale **degree** above the root | 1–48 |
| NOTE 3 | **The 5th note of the chord**, as a scale **degree** above the root | 1–48 |
| NOTE 4 | **The bass note**, as a count of **octaves below the root** | 1–3 |

The chord is built in this order: the root, the two triad notes, NOTE 2, NOTE 3, then the
bass note. **A duplicate note is dropped**, because two note-ons of one note share one sound
and the first note-off would cut it short. A value outside the range above is ignored, and a
step with no root sends no notes at all — it still sends its program change and its CCs.

⚠️⚠️ **A SWAP FROM THE SEQUENCER REINTERPRETS NOTE 2, NOTE 3 and NOTE 4.** A sequencer step
holding MIDI note 60 in NOTE 2 becomes degree 60 here, which this machine drops as out of
range. A sequencer NOTE 2 of 40 is a **valid degree** and plays an absurdly high note. The
machine **keeps** the bytes, because clearing them would destroy the chord on a swap back.
❓ **Whether a swap should clear those three bytes is NOT decided.** `ApplyChordDefaults()`
therefore does **not** touch the step data, which is the opposite of
`ApplyDroneDefaults()`.

#### 🔑🔑 The triad is a major triad snapped into the scale *(corrected on the bench, 2026-12-13)*

⚠️⚠️ **THE FIRST VERSION OF THIS MACHINE WAS WRONG, AND THE HUMAN FOUND IT ON THE BENCH THE
SAME DAY.** It read the triad as **scale degrees 0, 2 and 4**. On the chromatic default that
plays the root plus 2 and plus 4 **semitones**, so a root of 62 gave notes **62, 64 and 66**.
The human named the expected result: **a D major, notes 62, 66 and 69.**

✅ **The rule now: the triad is the root, plus a major third and a fifth — `+4` and `+7`
semitones — each SNAPPED to the nearest note of the scale, and to the LOWER note on a tie.**

🔑 **The manual supports this and not the degree reading.** It gives a degree count only for
NOTE 2 and NOTE 3 — *"the 4th note (1-48) relative to the root and scale"*. For the triad it
says only *"Scale determines the next 2 notes of the base chord"*, with **no degree count at
all**. The degree reading was my invention.

🔑 **The snap rule was already settled** *(2026-10-06)*: nearest note in the scale, and the
lower note on a tie. `Music::Snap()` in `src/Scale.h` implements it, and testing the low side
first at each distance **is** the tie rule. ⚠️ No machine applies the scale as a note **lock**
on its output yet, so open question 10 still stands for that.

🔑 **Chromatic needs no special case.** Every note is in the chromatic scale, so `+4` and `+7`
pass through unchanged and the default gives a major triad.

| Index | Scale | Semitones | Mask | The triad above the root | Quality |
|---|---|---|---|---|---|
| 0 | Chromatic *(default)* | all 12 | `0xFFF` | +0, **+4, +7** | **major** |
| 1 | Pentatonic Major | 0 2 4 7 9 | `0x295` | +0, **+4, +7** | **major** |
| 2 | Pentatonic Minor | 0 3 5 7 10 | `0x4A9` | +0, **+3, +7** | **minor** |
| 3 | Blues | 0 3 5 6 7 10 | `0x4E9` | +0, **+3, +7** | **minor** |

On pentatonic minor and on blues the third snaps **down** from +4 to +3, because 3 and 5 sit
at equal distance and the tie goes to the lower note. That is the documented rule producing a
minor triad, not a special case.

⚠️ **NOTE 2 and NOTE 3 are still scale DEGREES**, 1–48 above the root, which is what the manual
states for them. Only the triad changed.

#### 🔑 `src/Scale.h` is new

A scale is a **12-bit pitch-class mask**, bit *n* = semitone *n* **above the root**. 🔑 **The
mask is relative to the root, not to a key** — there is no track-level key field in the data
model, and this machine takes its root from NOTE 1 of the step. So the root is in the scale by
definition, and every other note is measured from it.

⚠️⚠️ **THE SCALE INDEX ORDER IS A READING, NOT A DECISION.** The documents fix only index 0 as
Chromatic. `src/Scale.h` follows the order of the four-scale table, but the fourteen-scale
roadmap table lists them in a **different** order. **A channel `Scale` value is a saved byte**,
so these indexes must be pinned again before the set grows.

✅ **`a` reads and changes the scale** *(the human's request, 2026-12-13)*. It moves the
selected channel to the next of the four and prints the new scale, the notes per octave, the
triad it builds, the quality of that triad, a worked example on root 62, and the whole table
with the current scale marked. It works on any machine, because `Scale` is a channel field —
and it says so when the channel does not run the chord machine, since nothing else reads the
scale yet.

#### ⚠️ Five more readings that no document gives

1. **The grid is the sequencer's 128-step line**, 8 rows of 16, every step visible, no pages.
   The machines doc records this grid as undefined and names that as the obvious reading.
2. **The step colours are read across from the sequencer** — inactive **white**, active
   **cyan**, playhead **red**, and nothing past `LastStep`. The machines doc records what the
   step LEDs show as undefined. ⚠️ Cyan is two dies and white is three, the **same one-die
   difference** that makes the sequencer's yellow hard to find against white. A bring-up item
   already asks whether cyan reads apart from blue and from white.
3. **The step gestures are read across from the sequencer** — a plain press toggles the step
   and gives it the default root, green plus a step sets the loop length, and step plus step
   copies all 16 bytes. The machines doc records the step gestures and the ALT layer as
   undefined.
4. 🔑 **A MIDI key sets the ROOT, and only the root.** Every key of one hold **replaces** it, so
   the last key wins. ⚠️ **That differs from the sequencer**, where a second key adds a note.
   It has to: NOTE 2, NOTE 3 and NOTE 4 are not MIDI notes here, so a four-key chord would
   otherwise write degrees 60, 64 and 67, which are nonsense. ❓ No document gives a note entry
   gesture for this machine.
5. **A new active step takes root 57, A3** — the sequencer's own default.

#### 🔑 The channel LENGTH is the gate, and its unit is a guess

The manual gives this machine a channel-level LENGTH: *"Set the gate length of all steps in
the chords. This is a shortcut to set all step lengths in one operation. Changes will be
stored on channel level and override the length of any steps."* So `Channel.Length` overrides
`Step.Length` on this machine, and the step field is not read at all.

⚠️⚠️ **`Channel.Length` HAS NO DOCUMENTED UNIT.** The code reads it as **tenths of one step
interval**, the same unit `Step.Length` uses. But `ChannelHelper::Reset()` writes **16** to
that field, which reads as a copy of `LastStep` rather than as a gate — and 16 tenths is 1.6
step intervals, so **every chord would swallow the chord after it** under the manual's own
rule that a gate running into the next active step suppresses its note-ons.
`ApplyChordDefaults()` therefore writes **8 tenths** while the field still holds that 16.
❓ **Confirm the unit, and confirm the default.**

#### What `ApplyChordDefaults()` writes

It writes each field **only while that field still holds the value `Reset()` wrote**, so a
value the operator set survives a second create. That is the same rule the drone uses for its
CC numbers.

| Field | Written | Why |
|---|---|---|
| `Divider` | 4, while it is 1 | ✅ The manual: *"Default channel divider is 4"* |
| `Length` | 8, while it is 16 | ⚠️ Undocumented. See above |
| The step data | **nothing** | The chord machine shares the sequencer's grid |

#### Serial commands

| Key | What it does |
|---|---|
| `t` | Now cycles **sequencer → chord → drone**, and the panel gesture cycles with it |
| `6` | A chord bench fixture: it puts the chord machine on the selected channel, sets Pentatonic Major, divider 4 and a 0.8 gate, writes four chords at steps 1, 5, 9 and 13 with a bass note each, and enables the output |
| `d` | Prints the scale, the gate length and **the derived MIDI notes of every active step**, so the bench reads the same notes the wire carries |
| `a` | Reads and changes the scale of the selected channel, and prints the triad it builds |
| `9` `8` | Now refuse a chord channel, as they already refuse a drone channel |

#### ⚠️ What this machine does not do

- **No transposition.** The manual gives the chord machine play-mode transposition of the
  root from MIDI IN. No machine implements transposition.
- **No envelope, no trigger condition, no program-change editing** — the same gaps the
  sequencer machine has.
- **No panel control of the scale, of NOTE 2 to NOTE 4, or of the channel LENGTH.** There is
  no encoder code in this firmware on any machine, so those values reach a channel only
  through the `6` fixture or a MIDI key.

⚠️ **Not exercised:** every item above, plus the cyan step colour against white, a swap from a
sequencer pattern, and a chord of six notes against the twelve sounding slots.

### The drum machine *(2026-12-13)*

**Status: Executed — awaiting validation.** ⚠️ **Nothing here has run on hardware.**
`src/machines/DrumMachine.h` is the **fourth machine of the five**. The machine colour is
**blue**. It is the first machine that reads the grid as a **2-D lane map** rather than a step
line, which is what makes `gridRows` / `gridCols` load-bearing.

The manual: *"The drum machine arranges the channel in 8 individual tracks where Note 1
defines how the track maps to the external midi device. Step 1, 17, 33, 49, 65, 81, 97 and 113
acts as track edit buttons as well as the first step in each track."*

#### 🔑 The lane head numbers fix the mapping

Steps 1, 17, 33 … 113 are the first column of each row, so **lane *L* column *C* is
`Steps[L × 16 + C]`**, and the 128 steps of a channel map exactly onto 8 lanes of 16. The
mapping is read from the manual, not chosen.

#### 🔑 A lane's settings are its first step's fields

Confirmed 2026-10-05: the drum machine needs no new storage.

| Lane-head field | What it means on this machine |
|---|---|
| `Note1` | The MIDI note that addresses that drum voice |
| `Length` | ⚠️ **The lane's step COUNT**, not a gate length |
| `Volume` | The note-on velocity of every hit on that lane |
| `CC1`–`CC3`, `Program` | The lane's CC messages and program change |
| `Trigger` | The lane's trigger condition. ⚠️ **Not implemented on any machine** |

⚠️⚠️ **`Length` on a lane head means something different from every other machine.** Every
other machine reads `Step.Length` as a gate, in tenths of a step interval. Here the machines
doc maps the manual's *"Set track length - min 1 max 64 steps"* onto that same field, so on a
lane head it is a count of steps. The code follows the machines doc.

#### ⚠️⚠️⚠️ A lane cannot be longer than 16 steps — a storage conflict in the plan

**This is not a shortcut. The plan asks for something that does not fit.**

- The documents ask for **1 to 64 steps for each lane**, which is 8 × 64 = **512 step slots**.
- A channel holds **128** steps, and the 8 × 16 mapping that the lane-head numbers fix uses
  **all 128 of them**.
- So pages 2, 3 and 4 of a lane have **nowhere to live**, and the manual's own paging question
  — *"We need some way to page through the pages (1-4) if any track has a length longer than
  16. TBD"* — has no answer either.

The machine therefore **clamps a lane to 16 steps**. ❓ **The human must settle this, and it
changes the save-file format.** Three directions, none chosen: give a drum channel more step
storage; pack a drum step as one bit, since a drum step needs only on or off and 8 × 64 bits
is 64 bytes; or ratify 16 as the real maximum and correct both documents.

#### 🔑 Each lane keeps its own column

`Divider` stays channel-wide, confirmed 2026-10-05, because it is not one of the per-lane
settings. All 8 lanes advance on the same step, so there is no polyrhythm inside one drum
channel — but lanes of different **lengths** drift against each other, which is polymeter.

🔑 **A single shared counter would be wrong.** A counter that wraps at 16 repeats a column on
every lane whose length does not divide 16: a lane of 5 would play column 1 twice when the
shared counter wrapped. Each lane therefore counts for itself and wraps on its own length.

#### ⚠️ Seven readings that no document gives

✅ **Item 1 is no longer a reading. The human settled the eight voice notes on 2026-12-13.**
The other six still stand as readings.

1. ✅✅ **The eight default voice notes are SETTLED — the human chose them on 2026-12-13.**
   They are **36, 38, 41, 42, 43, 45, 46, 47**, one unbroken run, and the human gave the
   reason: they are **the eight most useful pads of an Ableton Live drum rack**. In the
   General MIDI percussion map the same eight read 36 kick, 38 snare, 41 low floor tom, 42
   closed hat, 43 high floor tom, 45 low tom, 46 open hat and 47 low-mid tom. The manual
   says only that NOTE 1 maps the track to the device, and without a note a lane is silent,
   so a new drum channel needs some map.
   🔑🔑 **THE HUMAN NAMED THE OCTAVE "1" AND THIS FIRMWARE CALLS IT "2". THE NUMBER ON THE
   WIRE IS THE SAME NUMBER.** The human's words were "row1=C1, row2=D1, row3=F1, row4=F#1,
   row5=G1, row6=A1, row7=A#1, row8=B1". Ableton Live labels MIDI note 36 as C1. This
   firmware uses **C4 = 60**, which the sequencer machine's own A3 = 57 default fixes, so it
   prints MIDI note 36 as **C2**. ⚠️ **Do not "correct" either label. Read the NUMBER.**
   🔑 **Because of that, a lane print now gives three things: the number, this firmware's
   note name and the General MIDI voice name.** `Music::PercussionName()` in `src/Scale.h`
   holds the names for notes 35 to 51. A voice name cannot be read two ways, so `36 (C2,
   kick)` settles the question that `C1` against `C2` opens.
   ⚠️ **A SUPERSEDED SET:** the first version used 36, 38, 42, 46, 39, 45, 48, 49. That set
   put the two hats on rows 3 and 4 and a clap on row 5.
   ⚠️ **The `5` bench fixture moved its closed hat from lane 3 to lane 4**, because lane 3
   now holds 41, a tom. The fixture also **reads the three notes back from the lane heads**
   instead of printing a literal, which is the rule a 2026-12-09 fault earned.
   ❓ **Still not decided: whether a drum channel should also move its MIDI OUT to channel
   10, the General MIDI drum channel. The code does NOT move it.**
2. **The hit gate is a fixed 20 ms.** A drum voice needs a trigger rather than a held note, and
   the lane-head `Length` field is spent on the step count, so no gate field is left to read.
3. **The grid colours** — a hit is **blue**, a step inside the lane length that holds no hit is
   **white**, a step past the lane length is **dark**, and each lane's playhead is **red**.
   ❓ The machines doc leaves what a lane-head LED shows explicitly open, because a lane head
   carries two meanings. This machine paints it like any other step, showing its own hit state.
4. **Green plus a step sets the LANE length** of the lane that holds that step, read across
   from the sequencer's loop-length gesture. ⚠️ `Channel.LastStep` is **not used** on this
   machine.
5. 🔑 **A long press on a lane head prints that lane's settings on the serial port.** The
   documented gesture opens the lane's settings, and this firmware has no encoders, so there is
   no editor to open. ⚠️ **It must do something:** `UI` gives no release event to a button that
   reached the long-press time, so a handler that does nothing **discards** the press — the
   trap that made the drone's gate row look dead. **A long press on any other step does the
   same as a press**, for the same reason.
6. 🔑 **A MIDI key sets the VOICE NOTE of the lane that holds the held step**, and the velocity
   sets that lane's volume. NOTE 1 on a lane head is a device mapping, not a pitch — which is
   why the main doc has a drum channel ignore play-mode transposition. The held step also
   becomes a hit, so one gesture both maps the voice and writes a trigger. ❓ No document gives
   a note entry gesture for this machine.
7. **A lane's CC messages and program change go out when that lane reaches its own column 1**,
   once for each cycle of the lane, whether or not column 1 holds a hit. ❓ No document gives a
   send point for a lane CC. The sequencer sends per-step CCs on every step, but a lane CC is
   one value for the whole lane, so repeating it on each hit would fill the DIN port with the
   same byte.

⚠️ **A copy onto a lane head overwrites that lane's note, length, volume and CCs**, because
those are the lane-head step's own fields. The copy gesture is unchanged from the sequencer.

⚠️ **A swap to the drum machine keeps the step pattern** and reinterprets it, like the chord
machine and unlike the drone. A sequencer NOTE 1 that happens to sit on a lane head becomes
that lane's voice note. ❓ Whether a swap should clear the lane heads is not decided.

#### Serial commands

| Key | What it does |
|---|---|
| `t` | Now cycles **sequencer → chord → drone → drum**, and the panel gesture cycles with it |
| `5` | A drum bench fixture: divider 1, a kick on columns 1, 5, 9 and 13, a snare on 5 and 13, and a closed hat on every other column |
| `d` | Prints the channel fields and all eight lanes, each with its note, length, velocity, CCs and a 16-character pattern map |
| `9` `8` | Now refuse a drum channel |

#### The USB host monitor — `h` *(2026-12-16)*

✅ **`h` turns the USB host monitor on and off, and prints every slot** with its VID:PID and its
product name. `i` gained a `--- usb host ---` block that prints the slot list, the device count,
the message count and, when no device is present, the check order: hub power, then swap `J20`
pads 2 and 3, then common GND, then whether the device is MIDI class at all.

🔑 **`PollUsb()` now drains every slot's receive queue on every pass, and that is not optional —
a queue that fills stalls the device.** The firmware previously called `usbHost.Task()` and never
read a single slot, so **no USB MIDI input could be observed at all**, however good the wiring.

⚠️⚠️ **This is DIAGNOSTIC ONLY. USB host still feeds no step and no clock.** A key played on a
USB keyboard changes nothing, exactly as `src/MidiController.h` specifies: *"The USB host devices
are NOT read for note entry. Only DIN IN is."* ❓ **Whether a USB keyboard should become a
note-entry source is NOT decided** — it is a plan change, not a fix.

⚠️ **The name string arrives asynchronously**, so it can print empty on the first line.
⚠️ A device enumerates a few seconds after reset, so an `i` sent at boot shows four empty slots
and the arrival line follows it.

Compiles at FLASH **62,712** / RAM1 variables **88,672**.

#### ⚠️ What this machine does not do

- **No paging**, so no lane longer than 16 steps. See the storage conflict above.
- **No per-lane editor.** The long press prints instead of opening one.
- **No trigger conditions**, the same gap every machine has.
- **No scale and no transposition**, which is correct — the manual says *"Drum machine: not
  effect"* for incoming MIDI notes in play mode.

⚠️ **Not exercised:** every item above, plus eight lanes firing on one step against the twelve
sounding slots, and two lanes that address the same voice note.

### ✅✅ The arpeggio machine — the FIFTH and last machine *(2026-12-28)*

`src/machines/ArpeggioMachine.h`. The colour is **MAGENTA**. ⚠️⚠️ **NOTHING HERE HAS RUN ON
HARDWARE — status is Executed, awaiting validation.**

🔑🔑 **THE OPERATOR ENTERS CHORDS AND THE MACHINE BREAKS THEM INTO NOTES.** An active step that
holds notes sets the **pool**. The selected algorithm then runs on that pool **until another active
step holds different notes**, or until keys arrive on MIDI IN.

✅✅ **The human specified this on 2026-12-28, after reading a first version on the bench:**

> *"it uses the notes define on the step and runs the selected algorithm on those until a step with
> other notes is active or incoming midi notes - also it should not restart at the end of the grid -
> the grid is only to indicate that the playhead is moving"*

#### ⚠️⚠️ This SUPERSEDES two decisions taken earlier the same day

The first version **generated** the notes from one seed note and **wrote them into the step data**,
and its grid was **read-only**. Both are gone:

| Superseded | Now |
|---|---|
| The step data is an **output**. The machine fills NOTE 1 of every step | 🔑 **The step data is an INPUT.** Nothing is written into it. A swap to the arpeggio **keeps** the step pattern and reads it as chords, like the chord machine and unlike the drone |
| The grid is **read-only**; a press only selects | **The grid takes the sequencer's step gestures**, because the operator must be able to place a chord. Inactive → activate and select; active, not selected → select only; active and selected → deactivate |
| The pattern is a **channel** value, in step 1's `Envelope` byte | 🔑🔑 **The pattern is a PER-STEP value**, in that step's own `Envelope` byte, which the manual itself points at: *"uses the ENV to decide patterns"*. Each chord can carry its own algorithm, and the ENV encoder edits the selected step exactly as on the sequencer |
| A seed note plus the scale is the note source | 🔑 **"The 4 NOTES and the scale will be the foundation"** — which is the manual's own sentence. The machines doc's *"NOTE 1 of step 1 seeds it"* was narrower than the manual, and **the manual has precedence** |

🔑 **I filled a planning gap with a confident guess and it reached the bench.** The manual named four
notes and I built one seed, because the machines doc's narrower reading was easier to see. That is
the same failure the chord machine's triad had on 2026-12-13.

#### 🔑🔑 The arpeggio position is continuous

**The grid loop does not reset it.** A 16-step run with a 22-note cycle keeps walking across the
loop point. That is the human's own rule, and it is what separates this version from the first,
where the phrase was cut at the loop point and six notes of a chromatic cycle were never heard.

⚠️ **A new chord DOES restart the pattern at position 0.** The human's rule covers the **end of the
grid**, not a chord change, and a new chord that began in the middle of the old pattern would be
hard to read. ⚠️ **That is a reading.**

🔑 **The pool changes only on a DIFFERENT note set.** The human's words are *"until a step with other
notes is active"*, so an active step holding the **same** chord changes nothing and the arpeggio
keeps walking. A step that merely repeats the chord does not restart it.

⚠️ `Reset()` — a transport stop or the RESET jack — **does** restart the arpeggio. A stop is not the
grid wrapping.

#### The pattern list

✅ **Four directions at four octave ranges, 16 entries**, chosen by the human. `code = direction × 4
+ (octaves − 1)`:

| Code | Name | What it does |
|---|---|---|
| 0–3 | `Up1`–`Up4` | Climb the ladder, then start again at the bottom |
| 4–7 | `dn1`–`dn4` | Descend the ladder, then start again at the top |
| 8–11 | `Ud1`–`Ud4` | Up then down. Neither end repeats. The manual's `ud1` |
| 12–15 | `dU1`–`dU4` | Down then up. Neither end repeats |

**The ladder** is the pool, then the pool one octave up, and so on — four notes across four octaves
is sixteen rungs. The up-down cycle is **`2 × (rungs − 1)`**, which is the arithmetic the manual's
worked example fixes.

⚠️ **READING — the display text.** A 7-segment digit cannot form a capital D, so `dn` and `dU` are
lowercase, the rule this firmware already uses for the note names D and D sharp.

⚠️ **A swap from the sequencer reinterprets the `Envelope` byte.** A sequencer step set to `Ra2`
holds 2, which reads as `Up3` here. The machine **keeps** the byte, as the chord machine keeps
NOTE 2–4. ❓ **Whether a swap should clear it is not decided.**

#### The scale

✅ **The human chose the snap on 2026-12-28:** each note of the chord moves to the **nearest note of
the scale, ties to the lower note**. That is the snap rule settled on 2026-10-06 and used by the
chord machine. With the default **Chromatic** scale the snap is a no-op, so a chord plays as entered.

⚠️ **READING — the ROOT of the snap is NOTE 1 of that step.** A scale mask is relative to a root and
a step has no root field, so NOTE 1 serves, which is what the chord machine does.

🔑 **The pool is SORTED from the lowest note up**, so the ladder climbs whatever order the operator
entered the notes in. Duplicates are dropped, because two equal rungs would repeat one note.

#### ⚠️⚠️ A real defect found while building this — `Music::Snap()` cannot take a negative offset

🔑🔑 **`Music::Snap()` guards the low side with `low >= 0`, so a negative offset only ever snaps
UPWARD**, and `(uint8_t)(negative % 12)` reads the wrong pitch class. Every caller until now passed a
positive offset — the chord machine's `+4` and `+7`, and its scale degrees of 1 and up — so the
limit had never bitten.

🔑 **A chord on this machine can hold a note BELOW NOTE 1**, which is exactly the case that breaks.
`ArpeggioMachine::SnapKeepingOctave()` splits the offset into whole octaves plus a pitch class of
0–11, snaps the pitch class and puts the octaves back, which also **keeps each note in its own
octave**.

⚠️ **`Music::Snap()` itself is NOT changed**, because its other callers depend on what it does today.
A warning now sits on the function. ❓ **Whether to fix it there instead is not decided.**

#### MIDI IN sets the pool, so it no longer transposes

🔑🔑 **ON THIS MACHINE A KEY SETS THE POOL, SO IT CANNOT ALSO TRANSPOSE.** The human asked for *"or
incoming midi notes"* as a pool source, and a note cannot carry both meanings. ⚠️⚠️ **This supersedes
the transposition table row that said the arpeggio follows**, written earlier the same day.
`SetTransposeSource()` is overridden to do nothing and `TransposeReference()` returns −1.

⚠️ **READING — the keys are HELD, not latched.** While any key is down the held keys are the pool.
Releasing every key returns the pool to the grid, and the chord that is already playing keeps
playing until the next active step with a different chord. ⚠️ **Note the inconsistency: the module's
transposition is LATCHED and this input is momentary.** ❓ **Not decided.**

⚠️ Keys are read **only in Play mode**. In Edit mode they go to note entry, which writes the chord of
the held step. ⚠️ It does **not** filter on `MidiInChannel`, which matches note entry and differs
from the transposition. ❓ **Not decided.**

#### The controls

| Gesture | What it does |
|---|---|
| Press a step | The sequencer's three-path rule. Edit mode only |
| **Green + step** | Sets `LastStep`, the grid length |
| Step + step | **Copies** the step. One assignment copies the chord **and** its pattern |
| Step **long press** | 🔑 **The same as a press.** It MUST do something — UI gives no release event to a button that reached `LONG_PRESS_MS`, so an empty handler DISCARDS the press. That trap made the drone's gate row look dead on 2026-12-12. ⚠️ This machine has no ALT layer, unlike the sequencer |
| Hold a step, play keys | Writes the chord of that step, up to four notes. The first key of one hold **clears** it, so the gesture **sets** the chord. The velocity writes the step volume |
| NOTE 1–4 encoders | The four notes of the chord, one semitone per detent |
| **ENV encoder** | The **pattern** of the selected step, wrapping through all 16 |
| LENGTH, VOLUME, PROGRAM | The selected step's gate, velocity and program change |
| Track layer (green held) | The same six windows the sequencer paints — MIDI CH IN, MIDI CH OUT, DIVIDER, LENGTH, VOLUME, SCALE |

⚠️ **The three CC encoders and TRIGGER do nothing on this machine, and that is a GAP, not a
decision.** Those bytes **do still play** — `FireStep()` sends them from the step under the playhead
— but there is no panel path to set them on an arpeggio channel. ❓ Whether to carry the sequencer's
CC pair handling across is **not decided**.

#### What else is a reading, and what is unresolved

- ⚠️ **One arpeggio note per step interval.** No document gives the arpeggio rate. The grid advances
  at the same rate, which is what makes the human's *"the grid indicates that the playhead is
  moving"* true.
- 🔑 **The CCs and the program change come from the step the PLAYHEAD is on.** The **note** comes from
  the pool, which another step may have set. The **gate and the velocity come from the step that set
  the pool**, so a chord carries its own note length.
- ⚠️ `ApplyArpeggioDefaults()` writes **one note and nothing else** — A3 into step 1, and only while
  step 1 holds no note at all. Without one chord a new arpeggio channel would be silent.
- ⚠️ **The universal overlap rule applies here too**, so a gate longer than one step silences the
  notes it covers. The default gate is **0.5 of a step**.
- ⚠️ **A step holds four notes, so the manual's exact five-note Pentatonic Minor run is NOT reachable
  from one step.** ❓ Whether that matters is the human's call.
- ❓ **`Channel.Length` versus `LastStep` is still ambiguous across the docs.** This machine reads
  `LastStep` for the grid length and the **step's** LENGTH for the gate, while the chord machine
  reads `Channel.Length` as a gate. **Confirm.**

**Serial:** **`4`** is a bench fixture — Pentatonic Minor, divider 1, a `Ud1` chord of C3 D♯3 F3 G3
on step 1 and a second `Ud1` chord of G3 A♯3 C4 on step 9, so the pool change can be heard. **`d`**
prints the pool, its source, the pattern, the rungs, the cycle, the live position, **the next eight
notes read from that position**, and every chord on the grid with the pool each one would set —
all read back through the machine's own functions rather than from a literal list. **`t`** cycles
**sequencer → chord → drone → arpeggio → drum**, the documented order, with all five entries for the
first time. `9` and `8` refuse an arpeggio channel.

Compiles at FLASH **79,864** / RAM1 variables **101,184**. The 16 arpeggio objects cost about 4 kB
of RAM1.


### 🔑 Three bench findings on the drum machine, and one fixed defect *(2026-12-13)*

The human ran the drum machine on the bench and reported three things. One was a real
firmware defect, one is answered, and one needs a measurement that only the bench can take.

#### ✅ 1. The bass drum default is already C2

**No change needed.** 🔑 **This firmware's octave convention is C4 = 60**, which is scientific
pitch notation, and the sequencer's own default proves it: `STEP_DEFAULT_NOTE_1` is 57 and its
comment calls that A3, which holds only when 60 is C4. Under that convention **MIDI 36 is C2**,
and 36 is also General MIDI "Bass Drum 1". The eight defaults are the standard General MIDI
percussion map.

| Lane | Note | Name | General MIDI voice |
|---|---|---|---|
| 1 | 36 | **C2** | Bass Drum 1 |
| 2 | 38 | D2 | Acoustic Snare |
| 3 | 42 | F#2 | Closed Hi-Hat |
| 4 | 46 | A#2 | Open Hi-Hat |
| 5 | 39 | D#2 | Hand Clap |
| 6 | 45 | A2 | Low Tom |
| 7 | 48 | C3 | Hi-Mid Tom |
| 8 | 49 | C#3 | Crash Cymbal 1 |

⚠️ **Some instruments label MIDI 36 as C1 and some as C3.** The number on the wire is the same.
✅ **`Music::NoteName()` is new**, and `d` now prints each lane's note as `36 (C2)`, so the
panel and the bench read the same name. **Read the number, not the label, when the two
disagree.**

#### ✅ 2. The buttons stopped responding — one real defect fixed, one hardware candidate open

✅ **A real firmware defect, now fixed: `UI::SetLedRGB()` sent a whole frame for every LED
plane that changed.** One `MaxFlushDigit()` is a 20-byte frame to all ten fins, pushed by
`shiftOut` with **`noInterrupts()` held**, and `SetLedRGB()` called it up to three times for
each LED.

🔑 **The drum machine is the first machine that moves eight playheads on one step.** That is 16
LED changes against the sequencer's 2, so one step cost up to **48 frames**, and a full repaint
of 128 LEDs cost up to **384**.

✅ **The fix: `SetLedRGB()` now marks a dirty digit, and `Update()` flushes once per pass.**
There are only six digit registers, so **six frames carry every change of one pass**, however
many LEDs moved — a worst case 64× better. ⚠️ Any code that paints outside `Update()` must now
call `FlushDirtyDigits()` itself.

⚠️ **That defect explains sluggish and missed presses. It does not explain a stop that builds
over minutes.** `UI`'s own bitmaps were audited and they are clean: `OnButtonRelease()` clears
both `_longPressed` and `_consumed` before it returns, so a long press cannot leave a button
permanently dead.

🔑🔑 **The standing candidate is CURRENT, and this rig has it on record.** The drum machine is
also the first machine that lights **the whole panel**: every lane defaults to 16 steps, so all
8 lane rows show **white** — 3 dies on each of 128 LEDs. A sequencer channel lights only its 16
steps. `docs/16-channel-sequencer-hardware.md` records all-white on ten fins at **~1.8 A**, a
degradation that appears **after minutes**, and rail sag that drops a MAX7219 below POR.
❓ **This is an inference from the recorded fault and the symptom shape. It is NOT measured.**

**Three bench steps, cheapest first:**

1. 🔑 **With the symptom present, press and HOLD one button and send `s`.** A held button shows
   in the static `raw=0x....` dump with no capture window. **If `s` shows the button while the
   panel ignores it, the fault is above the button chain. If `s` shows nothing, the chain
   itself has stopped.** ⚠️ Press a known-good control button in the **same** reading, because
   an empty reading and a dead button are indistinguishable.
2. **Press `-` a few times to drop the LED intensity.** If the buttons come back, it is current.
3. **Read the supply CURRENT**, with a drum channel selected and then with a sequencer channel
   selected. The hardware doc's own rule for this rig: read the current, not the voltage.

❓ **One firmware lever is available and it is the human's call:** paint an unused drum step
**dark** instead of white. That would cut the lit LED count by about 8×. ⚠️ The human ratified
white for an inactive step on the sequencer machine, so this is not a change to make quietly.

#### ✅ 3. The measured tempo is half the source tempo — RESOLVED 2026-12-16, by elimination

✅✅ **The CLOCK IN path is correct at 24 PPQN, validated on hardware 2026-12-16.** The source
showed **161 BPM** and the module measured **161 BPM** — an exact match, over a 15,526 µs pulse
interval, with **0 edges rejected as phantom**.

🔑🔑 **That eliminates the second reading below. A chain that drops every other edge cannot read
any source exactly.** The jack, the cable, the `U12` 74HCT14 conditioning and `MeasureTempo()`
all read this source with no error at all, so they did not halve the earlier one either.
**The 2026-12-13 reading was the SOURCE sending 12 PPQN.**

⚠️ **This holds only while the cable and the jack are the same as on 2026-12-13.** If either was
swapped between the two sessions, the elimination does not apply and the item reopens.
⚠️ **The earlier source device is still a suspect object, not a cleared one** — it may still sit
at 12 PPQN, in which case it plays this module at half speed again. Check the PPQN setting on
that device before you use it as a clock master.

✅ **Also cleared by the same reading: the 1,000 µs phantom-edge guard does not eat edges.**
3,299 edges arrived and 0 were rejected.

The original entry is kept below, because the method that settled it is reusable.

---

The source showed **172 BPM** and the module measured **86**. ⚠️ **The measurement code was
audited and it is correct:** `MeasureTempo()` times a window of exactly 24 pulses and computes
`60e6 / elapsed`, which is 172 for a 14,535 µs pulse period. A reading of 86 means the gap
between counted pulses is **29,070 µs — exactly twice the period 24 PPQN at 172 BPM needs.**

🔑 **So the module counts half as many edges per quarter note as it expects.** Two readings, and
the bench can split them:

| Reading | What it means |
|---|---|
| **The source sends 12 PPQN** | The wire carries 12 pulses for each quarter note. The manual specifies **24**, so the source is out of spec for this input |
| **Half the edges never arrive** | The source sends 24 and the conditioning chain, the cable or the jack drops every other one |

⚠️⚠️ **Either way the module plays at half speed, not only the display.** The step counters run
on the same pulses, so a 16th note lasts an 8th note. **This is not a display bug.**

✅ **`i` now prints a PPQN table** — the measured pulse interval, and the BPM that 12, 24 and 48
PPQN would each imply at that interval. **Find the number your source shows and the table names
the PPQN on the wire.** `i` also prints `rejected as phantom`: 🔑 **if that count is near the
edge count, the 1,000 µs guard is eating edges; if it is 0 and the interval is still 29,070 µs,
the wire really carries 12 pulses for each quarter note.**

⚠️ **The module has NO input divider or multiplier.** Adding one is a decision, not a fix —
the manual specifies a 24 PPQN input. ❓ **The human must say whether this module should accept
other rates.**

### The drone machine *(2026-12-12)*

✅ **`src/machines/DroneMachine.h` is implemented.** It is the second machine of the five.
The sketch compiles at FLASH **45,048** and RAM1 variables **76,352**.
⚠️ **Status: Executed — awaiting validation.** Nothing in this section has run on hardware.

**What the machine does.** It holds a cluster of up to four notes for as long as the channel
is enabled. It has no step sequence. It reads the 128 step buttons as three row classes.

| Row | Meaning | Default | Press behaviour |
|---|---|---|---|
| 1 | The gate pattern, 16 columns | All 16 on | A press toggles that column |
| 2 to 5 | Not used | Dark | A press does nothing |
| 6 | The CC1 modulation speed | 0, off | A bar. A press on column *n* lights 1 to *n* |
| 7 | The CC2 modulation speed | 0, off | A bar |
| 8 | The CC3 modulation speed | 0, off | A bar |

Column 1 of a bar row carries the second meaning that the manual gives it. When it is the
only lit column, a press on it clears the row to 0, which is no modulation.

**The gate is a level rule, not an edge rule.** At each column boundary the machine reads the
gate of the new column:

| The gate of the new column | A note sounds | What the machine sends |
|---|---|---|
| on | no | Note-on for each cluster note |
| on | yes | Nothing. Successive active columns never retrigger |
| off | yes | Note-off for each sounding note |
| off | no | Nothing |

That rule gives the transition table of both documents. It also gives the documented result
of an enable inside an off column: the note sounds at once, and the next column boundary cuts
it.

**The enable rule is separate.** The machine samples `Mute` on each pulse. On the first pulse
at which it sees the channel enabled it sends the note-on at once, whatever column the
counter has reached. A drone that is already enabled when the transport starts therefore
sounds from the first pulse. The column counter runs while the channel is muted, so a
re-enable returns the gate in phase with every other channel.

**What the machine uses from the channel:** `Divider`, `Volume`, `Mute` and `MidiOutChannel`.
It does **not** use `LastStep`, because a drone has no sequence length. Green plus a step
therefore does nothing.

🔑🔑 **A long press of a step does the same as a press on this machine** *(2026-12-12)*, and
that is a bug fix, not a nicety. Both documents say a long press does nothing here, because
the machine has no ALT layer. ⚠️ **But `UI` gives no release event to a button that reached
`LONG_PRESS_MS`.** A handler that did nothing therefore **threw away every press that the
operator held for two seconds** — which is what an operator does while watching an LED to see
whether it changed. The gate row and the three bar rows both looked dead at the bench, and
note entry still worked, because that gesture acts while the button is **held** rather than on
its release. ✅ The human found this on 2026-12-12. ⚠️ **The sequencer machine must not copy
this rule.** Its long press owns the ALT layer and the copy gesture.

🔑 **One guard goes with it, in `UI::ScanLongPress()`: a button that a gesture already used
gives no long press.** Note entry is the case that needs it. The operator holds step 1 and
plays a chord, which takes longer than 2000 ms, and without the guard that hold would fire
the long press as well and toggle the gate column under the finger. ⚠️ The guard does not
help a hold that reaches 2000 ms **before** the first key, which still toggles column 1 once.

**Serial commands.** `t` changes the machine of the selected channel. `7` is a bench fixture:
it puts the drone on the selected channel, it writes an Am7 cluster, it sets CC1 to one cycle
for each bar, it sets the divider to 4 and it enables the output. `d` prints the drone state —
the cluster, the gate row, the column and the three modulators.

#### ⚠️ Nine readings that no document gives

Each item below was needed to write the code. Each one is a gap in the plan, not a decision.

1. **One gate column takes 6 × `Divider` pulses**, so one bar of 16 columns takes 96 ×
   `Divider` pulses, and that bar is the period of all three modulators. Both documents say
   "one bar of 16 per divider period" and neither gives the pulse count. At a divider of 1 a
   column is a 16th note and the bar is one 4/4 bar. At a divider of 64 the bar is 64 bars.
2. **The four cluster notes and the three CC numbers live in the 16 bytes of step 1.** They
   are channel values, and `Channel` has no field for them. `Channel` is fixed at 2,056 bytes
   by a `static_assert`, so a new field would change the save-file format. `Step` already
   means different things on different machines, so the drone reads step 1 as its own header.
   ❓ **The save-file format does not record this.**
3. **`ChannelHelper::ApplyDroneDefaults()` writes the step data when the machine is created.**
   The gate row goes all on and the three bar rows go to 0. ⚠️ **A swap to the drone machine
   therefore discards the step pattern of the machine that ran before.** The cluster notes
   survive, so a swap away and back keeps them. ❓ Open question 35 asks whether `validate()`
   clears or clamps the step data. This is the first machine that must answer it, and it
   clears.
4. **A new drone channel takes NOTE 1 = 57, which is A3** — the same default that an active
   sequencer step takes. Without one note the channel is silent and the operator sees nothing.
5. **A note entry gesture writes the cluster notes.** Main doc open question 32 asks whether
   an incoming note sets one of the four cluster notes or is ignored, and leaves it open. The
   code sets the cluster, because the panel has no encoders, so a MIDI key is the only way to
   set a note. ✅ **The human asked for this gesture on 2026-12-12**, and the rules below are
   its answer to open question 32.

   **Hold STEP 1 and play up to four keys.** The channel must be in Edit mode.

   | Rule | What the code does |
   |---|---|
   | The button | ⚠️ **STEP 1 only.** The four notes are one channel value, so one button owns them. A hold of any other step refuses the note and keeps its own meaning. ❓ Whether the whole gate row should open note entry is **not decided** |
   | The first key of a hold | 🔑 **It clears the cluster** and takes NOTE 1 |
   | Each later key of the same hold | It fills NOTE 2, NOTE 3, then NOTE 4. A fifth key drops the first and the list shifts down |
   | A sounding cluster | ⚠️ **It is cut.** The level rule starts the new notes at the next column boundary, so the change is audible within one column. **That is not in any document** |
   | The velocity | ⚠️ **Not stored.** `Volume` is a channel value here |

   🔑 **The clear is what makes the gesture *set* the notes rather than add to them.** Without
   it the A3 that a new drone channel carries can never be removed, and a four-note cluster
   can never become a three-note cluster.

   🔑 **`Machine::OnNoteEntry()` now returns a `bool` and takes a `firstOfHold` flag.** A
   machine sees no press event, so it cannot tell a new hold from the next key of one hold.
   `UI` reads that from its own used-button bitmap, because it marks the button used after a
   successful write. The return value fixes a real wart: `UI` used to mark the button used
   even when the machine ignored the note, which swallowed that button's release.
6. **The machine sends a CC only when the 7-bit value changes.** No document gives a send
   rate. This rule caps one CC at 24 messages for each quarter note, and a slow sweep sends
   far fewer. The sweep is `0.5 - 0.5 × cos(2π × speed × phase)`, so it starts at 0 and
   returns to 0 at the end of each cycle.
7. **A CC with no value set sweeps up to 127.** A CC with no number set sends nothing.
   ✅ **Superseded in part on 2026-12-12: a new drone channel now carries three CC numbers
   and three values**, which `ChannelHelper` holds. The 127 fallback only applies to a byte
   that is still empty.

   | Modulator | CC number | Value |
   |---|---|---|
   | CC1 | **1**, modulation | **0** |
   | CC2 | **74**, filter frequency | **0** |
   | CC3 | **10**, pan | **64**, the centre |

   ⚠️⚠️ **These values and the documented sweep disagree, and the disagreement is open.**
   Both documents define the modulator as a sine that sweeps the CC "from 0 up to the value
   set on that CC's encoder", so the value is the **top** of the sweep. Under that rule:

   - A top of **0 produces no movement**, so CC1 and CC2 send one value of 0 and then nothing,
     whatever the bar on their row says. ⚠️ **The two modulators the human named first are
     therefore silent on a new channel.** The `7` fixture overrides the CC1 top to 127, so a
     bench pass still hears movement.
   - A top of **64 on pan sweeps from hard left to the centre**. It does not rest at the
     centre.

   Read as **resting** values, which is what 0, 0 and 64 are on a synth, the three numbers
   make sense at once. That reading needs the bar to be a **depth** around the value, and
   neither document says that. ❓ **The human must settle which model the value follows.** The
   code follows the documents, so the value is the top of the sweep.
8. **The grid colours.** An active gate column is **green**, the machine colour. An inactive
   gate column is **white**, as an inactive step is on the sequencer machine. The playhead is
   **red**. A lit bar column is **green** and an unlit one is **off**, not white, because a
   white column on a bar row would light the whole row and the bar could not be read.
   ⚠️ **The inactive gate column changed twice on 2026-12-12, and it ended where it started.**
   The human called for dark after a bench symptom, and the channel select LED had
   mis-attributed that symptom to this machine. The human then called for white. White stands.
9. **A pause costs up to one column.** `Clock::Pause()` calls `UI::FlushAllNotes()`, which
   stops the cluster, and the level rule restores it at the next column boundary. At a divider
   of 4 that is one quarter note of silence after the resume.

#### ⚠️ Three things this machine does not do

- **The scale lock is not implemented.** Both documents lock the four notes to the channel
  scale. This firmware holds no scale table, on any machine. A channel with `Scale` 0, which
  is Chromatic, needs no lock, and 0 is the default.
- ✅ **The panel gesture that changes a machine IS implemented** *(2026-12-12)*. Hold a green
  button, then press a yellow button. See
  [the machine gesture](#the-machine-gesture-is-implemented-2026-12-12). The serial command
  `t` still works and does the same thing on the selected channel.
- ✅✅ **ALL FIVE MACHINES NOW EXIST.** The chord machine and the drum machine *(2026-12-13)*, and the **arpeggio machine** *(2026-12-28)* — see [The chord machine](#the-chord-machine-2026-12-13), [The drum machine](#the-drum-machine-2026-12-13) and [The arpeggio machine](#-the-arpeggio-machine--the-fifth-and-last-machine-2026-12-28).

#### ✅ The machine gesture is implemented *(2026-12-12)*

**Hold a green channel state button, then press a yellow channel select button.** Each press
puts the next machine type on the channel of that yellow button, and it selects that channel,
so the step grid shows the new machine at once.

`UI` finds the gesture in `Dispatch()`. It cannot create a machine, because the sketch owns
the machine objects, so it calls the new `MachineCycler` interface in `src/PanelTypes.h`. The
sketch implements it as `MachineSwitcher`, which calls `setMachine()`. ✅ The held green button
changes no mute state, because `UI` already marks every held button of a gesture as used.

| Point | What the code does |
|---|---|
| The cycle order | ✅ **Sequencer, chord, drone, arpeggio, drum, and back.** ALL FIVE entries as of 2026-12-28, which is the documented order. `nextMachineType()` in the sketch is the whole order |
| When it commits | ⚠️ **On each press.** ✅ The human asked for this on 2026-12-12 |
| A long press of yellow | It cycles **one time** and it does **not** change the mode |
| The channel | ❓ The channel of the **yellow** button |
| The mode | It survives the change. An edit session continues on the new machine |
| The step data | ⚠️ A change **to** the drone rewrites the step rows. See reading 3 above |

⚠️⚠️ **This supersedes two parts of the specified gesture.** The specification says that the
LED previews an *uncommitted* machine while green is held, and that **the release of green
creates the machine**. The human asked for a commit on each press, so there is no pending
value and no preview state. The compositor note about showing a candidate machine no longer
applies to this build.

⚠️ **A long press of yellow with green held does not change the mode.** Without that rule, a
press held past `LONG_PRESS_MS` of 2000 ms would change the mode instead of the machine, and
the operator would get the wrong result from a slow press. The long press cycles one time, and
so does a short press, so the count is the same either way.

❓ **No document says which channel acts when the two buttons sit in different columns.** The
code takes the channel of the yellow button, because a yellow press names a channel everywhere
else on this panel. ⚠️ Note that the green-hold length gesture on `SequencerMachine` reads the
**selected** channel instead, so the two gestures resolve the modifier differently.

🔑 **There is no LED feedback for this gesture, and that is a hardware fault, not a gap.**
Slot 1 has no red, so sequencer yellow and drone green both read as green on the select row.
`MachineSwitcher` therefore prints each change on the serial port.

#### 🔑🔑 A known hardware fault makes the select LED lie about the machine *(2026-12-12)*

⚠️⚠️ **The channel select LED cannot tell you which machine a channel runs.** The select row is
`_ledFb[0]`, which is **slot 1**, and **slot 1 has no red** — see the hardware doc. So:

| The machine | The colour the firmware asks for | What slot 1 shows |
|---|---|---|
| Sequencer | **Yellow**, which is red + green | **Green** |
| Drone | **Green** | **Green** |

🔑 **Both machines read green on this panel.** The one colour that separates them is the one
colour that row cannot make. **Send `i` to read the machine of every channel.** That is the
only reliable indicator until the red plane of slot 1 is repaired.

🔑 **This cost a round of wrong diagnosis on 2026-12-12.** Two symptoms came off the bench —
a step LED on the first step row that would not go dark, and no bar fill on fin rows 8, 9 and
10. Both were reported against the drone machine, because the select LED was green. Both are
**exactly what a sequencer channel does**: an inactive step is white and an active step is
yellow, which are 3 dies against 2 dies, and steps 81 to 128 sit past `LastStep` of 16, where
the sequencer paints nothing at all.

⚠️ **This is an inference from the recorded fault and the symptom shape. It is not confirmed
on the bench.** The drone bar path was read end to end and no defect was found in it. To
settle it in one pass: send `i` and read the `machine=` field, then send `l` and press one
button on fin row 8. A press that logs but lights nothing on a drone channel is a paint
fault. `d` now prints the gate row and all three bar rows as 16-character maps, so it shows
whether a press reached the data.

#### ⚠️ The sequencer playhead is red on disk, and this document said green

`SequencerMachine::COL_STEP_PLAYHEAD` reads `COL_RED`. The change from `COL_GREEN` to
`COL_RED` sat uncommitted on disk before the 2026-12-12 session, so the human made it, and
that session carried it into a commit. The step colour table above is corrected to match the
code. ❓ **Confirm that red is the colour you want**, because the drone machine takes
green for an active gate column and red for its playhead.


### ⚠️ OPEN — a drum channel's select LED does not show Edit mode (2026-12-13)

**Status: Open. Not diagnosed. The human chose to leave it for another day.**

**What the human reports.** A long press on the yellow channel select button does not put a
**drum** channel into Edit mode. A short press selects the channel correctly. The select LED
of that channel does not go to the blue/red blink. ✅ **The select LED of every other machine
type works.**

**🔑 What the code says, and it does not explain the fault.** The yellow long-press path holds
**no machine-specific code**:

```
UI::ScanLongPress()  →  UI::Dispatch(ButtonType::ChannelSelectButton, longPress = true)
                     →  UI::ToggleMode(local)  →  machine->Mode = Edit
                     →  UI::SelectChannel(local)
```

It never reads the machine type. `src/machines/DrumMachine.h` has no part in it. Two places
in that path do read the machine, and both only REPORT:

- `UI::PaintControlRows()` blinks the select LED between `COL_RED` and `machine->Colour()`.
  The drum colour is `COL_BLUE`.
- `Machine::Run()` paints the step rows, and **no machine reads `Mode` in `Run()`**, so a
  drum channel's grid looks the same in Play mode and in Edit mode.

**⚠️ A second recorded fault sits on the same LED and it is not excluded.** The select row is
`_ledFb[0]`, which is **slot 1, the fin with no red**. Under that fault the Edit blink is
*dark against the machine colour* on every machine, not *red against the machine colour*. So
"the blink is wrong" is expected on all five machines, and it does not by itself separate a
drum-only fault from the slot 1 red fault. ❓ **Whether blue also fails on that row is not
established.** If blue failed, a selected drum channel would read DARK in both modes.

**✅ ONE CANDIDATE IS EXCLUDED: THE TEENSY IS NOT RUNNING AN OLDER BINARY.** The human states
that they upload every time, and they validated the chord triad fix on the bench the same day,
which only a fresh upload can do.

⚠️⚠️ **AN EARLIER DRAFT OF THIS ENTRY NAMED A STALE BINARY AS A CANDIDATE. THAT WAS AN
INFERENCE WRITTEN AS A FACT, WITH NO EVIDENCE BEHIND IT, AND IT IS WITHDRAWN.** It came from
two places, and neither was checked: I had not run an upload myself, and a 2026-12-09 note
recorded two print-only fixes as unuploaded. 🔑 **A note that the disk is ahead of the Teensy
goes stale the moment the human uploads, and only the human knows when that was. Do not carry
one forward. Ask, or read a version the firmware prints.**

🔑 **The consequence for this fault: the `UI::SetLedRGB()` flush-batching fix of 2026-12-13 WAS
in the binary when the fault appeared, so the frame flood does not explain it.** The eight
playheads of a drum step now cost six frames for the whole pass, not up to 48.

**The test order when this is picked up again.** Read the state, never the LED:

1. Select a drum channel and send **`d`**. It prints `mode=Edit` or `mode=Play`.
2. Send **`l`** to turn the button log on, then long-press the yellow button. The line reads
   **`LONG  select n`** or **`PRESS select n`**. `LONG` proves the gesture fires and sends the
   search to the LED. `PRESS` proves the scan never reached `LONG_PRESS_MS`.
3. Send `d` again and compare.
4. If the answer is `LONG`, the gesture works and the fault is in the LED. Then set the drum
   channel to Edit with the serial port, and press each of the 16 yellow buttons one at a
   time to read whether blue lights on the select row at all.

### Open questions

1. ✅ **Long press — answered 2026-12-07.** See [Long press](#long-press) above.
2. ✅ **Default values — answered 2026-12-08.** `ChannelHelper` holds every default.
   The model structs stay plain, so the layout stays byte-exact. ⚠️ A channel holds no valid
   value until `ResetAll()` or the load code runs.
3. ❓ **`Pulse()` is empty on every machine.** Five items are owed, and `SequencerMachine.h`
   lists them: the divider, the step counter, the message order, the note-off after LENGTH,
   and the LED update. ❓ **Nothing owns the fan-out either.** With no `Shell`, the 16-wide
   `Pulse()` loop has no home. `UI` or the sketch must take it.
4. ❓ **The LED functions write through to the chain.** Each call sends a maximum of three
   frames. This is correct for touch feedback. A repaint of all 160 LEDs needs a maximum of
   480 frames. The playhead animation needs the frame compositor that the
   [machines doc](16-channel-sequencer-machines.md) specifies. No module owns that compositor.
5. ⚠️ **Validation is owed again.** Steps 2 to 6 ran on the panel on 2026-12-07, against the
   `Shell` code. The 2026-12-08 restructure rewrote the path of steps 2, 3 and 6. The button
   read, the debounce, the long press, the panel index map, the two hardware reversals and the
   LED colours are unchanged and stay proven. ⚠️ **Two single buttons stay dead** (`row4`
   STEP 6, `row7` STEP 9), and these gestures are **not** exercised yet: copy a step, the
   green-hold length gesture, a selection change between two channels, muting a channel that
   is not selected, and every machine except channel 1.
6. ❓ **No document gives the blink rate** of the programming-mode LED, or the phase source it
   should follow. `UI::BLINK_MS` is 250 ms, which gives 2 Hz. The machines doc says the
   compositor needs one global wall-clock phase for blink, fastblink and burst, so the rate
   belongs there. `UI` holds it until that compositor exists.
7. ❓ **Does copy-a-step need the source step to be long-pressed?** The user manual says
   "long press one step and press another step button to copy". The code tests only
   `pressed.single()`, so **any** held step copies, with no hold time. `UI::IsLongPressed()`
   exists, so the machine can test the hold if that is what you want.
8. ❓ **What does "you lose the changes" mean** when the operator selects another channel
   during an edit session? The code ends the session and keeps the steps. A true discard needs
   a 2,056-byte snapshot for each channel in Edit mode.

### ⚠️⚠️ The 7-segment displays need a SOFTWARE font and a PER-DISPLAY segment map — BCD decode mode is unusable as built *(measured 2026-12-18)*

✅ **Measured on the rev2 step-settings board, and the count is validated on hardware by the human.** `U28` drives `U14` (3 digits) and `U19` (2 digits). The test sketch is `kosmo 16 channel sequencer/tests/step_settings_7seg_test/`. Full bench narrative, the wiring and the digit map: `docs/16-channel-sequencer-hardware.md` → [Bring-up — the U28 display count test](16-channel-sequencer-hardware.md).

🔑🔑 **THE TWO DISPLAYS ON ONE CHIP DO NOT SHARE A SEGMENT MAP.** The MAX7219's eight `SEG` lines are one shared bus, so each line reaches every display on that chip — but **each display has its segment pins on DIFFERENT lines of that bus**. The measured result, with A=top, B=top-right, C=bottom-right, D=bottom, E=bottom-left, F=top-left, G=middle:

| Segment | `U14` data bit | `U19` data bit |
|---|---|---|
| A top | 4 | 0 |
| B top-right | 0 | 7 |
| C bottom-right | 1 | 6 |
| D bottom | 5 | 1 |
| E bottom-left | 6 | 5 |
| F top-left | 3 | 4 |
| G middle | 2 | 3 |
| DP dot | 7 | 2 |

✅ Both columns are a complete permutation of all eight bits, with no bar repeated and none missing, so **every segment line on both displays is good** — no bridge and no open joint.

⚠️⚠️ **THIS BREAKS THE "BCD decode mode" ENTRY IN THE HARDWARE DOC'S STEP-SETTINGS INVENTORY.** Decode mode renders the chip's own font onto the `SEG` lines as the datasheet names them. With the segment pins permuted, that font arrives scrambled, and **no register setting can correct it**. So the firmware must:

1. Run these chips in **no-decode mode** and write raw segment bytes.
2. Carry its **own numeral and letter font**, indexed by logical segment A to G.
3. Hold a **segment map for each display**, not one map for each chip, and compose the byte through that map.

🔑 **This also removes the decode-mode argument against the renderable-alphabet problem.** A software font is needed anyway, so the [eight scale codes that a 7-segment digit cannot form](#-eight-of-the-fourteen-display-codes-cannot-be-rendered-on-a-7-segment-digit) are unaffected either way — that problem is the digit's geometry, not the chip's font.

✅ **THE SCALE OF THE WORK IS SETTLED — the human decided on 2026-12-18 that the maps generalise by DISPLAY TYPE.** Every 3-digit window wires like `U14` and every 2-digit window wires like `U19`, because the rework used one method for each display type. So the firmware needs **three segment maps, not fifteen** — one per display type — and the two measured maps already cover **13 of the 15 windows** (8 three-digit, 5 two-digit).

⚠️ **This is a decision, not a measurement, and the code should hold the map per display type rather than per window** so that one exception stays cheap to express.

✅ **THE 4-DIGIT MAP IS MEASURED — it equals the 3-digit map.** The human measured it on `U31` driving `U15` on 2026-12-19, so **all three display types now have a map**. ✅✅ **AND THE "ENV versus GATE" QUESTION IS RESOLVED: BOTH NAMES ARE REAL.** The two 4-digit windows carry the **display text** `GATE` and `TRIGGER`, while the **encoder nets** are `/ENV_A`, `/ENV_B`, `/ENV_BTN`. `SW38` carries `/ENV_A` and sits beside `U15`, the GATE window, so they are one control named twice on the same schematic. The same holds for `PC` and `PROGRAM`. ❓ **Which name the firmware should use is still the human's call.** Full fifteen-window table, chain order, labels and digit registers: `docs/16-channel-sequencer-hardware.md` → "all six chips and thirteen of fifteen windows".

⚠️ **The digit map, by contrast, came out as the design draws it** — `U14` on digit registers 0, 1 and 2, `U19` on 3 and 4. ❓ **The `d0` to `d7` walk was not run.** The order is accepted because the count reads correctly left to right, which a wrong order would break. So **which three registers are unused is confirmed by inference, not by measurement.**

🔑 **Scan limit.** The test sketch scans **8 digits** so that a digit on any register still lights. ⚠️ That is a bring-up choice, not the firmware's. Open item [`SCANLIMIT`](#open-questions) still asks for `0x05` on the **row boards**, where only `DIG_0` to `DIG_5` are wired. ✅ **The display chips now need 8 digits (`0x07`), and that is no longer a choice.** `U20` CC1 PARAMETER is fitted and sits on registers 5, 6 and 7, and `U18` NOTE 4 sits on registers 6 and 7. A digit above the scan limit never lights at all. ⚠️ `U30` and `U29` use 6 registers and `U31` and `U32` use 7, but the limit goes to every chip in one frame, so **8 is the figure for the whole chain.**

---

### The step settings board is in the firmware *(2026-12-26)*

**Status: ✅ the board reads and paints on hardware — the human reports "seems to work", 2026-12-26.**
⚠️ **That covers the display path and the fact that the board came alive. The list below is still
owed:** each of the twelve encoders in both directions, each of the twelve shaft switches, the
`U10` ground-bit chain test, the track layer, the NOTE 1 long-press reset, and the CC pair toggle.

The board is mounted in the module. The firmware drives it for the **sequencer machine only**.

`src/StepSettings.h` is new. It owns the hardware and the font, and it decides nothing about
meaning — the machines doc makes encoder meaning and display formatting machine-owned, so
`Machines::Machine` gained four virtual functions and `SequencerMachine` implements them. Every
other machine inherits the empty default, so the board goes dark on a chord, drone or drum channel.

#### What the class owns

| Part | Count | Bus |
|---|---|---|
| MAX7219 display chips | 6 | `/MAX_DIN` pin 11 + `/MAX_CLK` pin 13, **shared with the fins**, and `/MAX_LOAD_STEP_SETTINGS` **pin 9, its own** |
| Rotary encoders | 12 | `/165_ENC_QH` pin 1, `/165_ENC_CLK` pin 27, `/165_ENC_SH{slash}LD` pin 2 — its own chain, 3 bytes |
| Encoder push switches | 12 | ⚠️ **the TAIL of the 160-button fin chain** — no bus of their own |

🔑🔑 **THE TWO MAX7219 CHAINS SHARE DIN AND CLK, SO ONLY THE LOAD LINE CHOOSES WHICH ONE LATCHES.**
A shift for one chain scrambles the other chain's shift registers and latches nothing there, which is
correct. `UI::Update()` flushes the fins first and the displays second, in one thread, so the two
never interleave. ⚠️ Any future code that writes either chain from an interrupt would break this.

⚠️⚠️ **THE TWELVE SHAFT SWITCHES ARRIVE AFTER THE 160 FIN BITS, AND THAT IS NOT VERIFIED ON
HARDWARE.** `J16` pad 7 ties `U10`'s serial input to ground, so `U10` is the far end and the read
order is row 1 … row 10, then `U9`, then `U10`. `UI::ReadButtonsRaw()` now clocks 176 bits instead of
160 and returns the last two bytes. 🔑 The extra 16 pulses **cannot** disturb the fins, because the
fin bits come out first. ⚠️ The test sketch read these two chips on a separate hand-wired bus, so
nothing yet proves the chain link through `J16`. The 2026-12-13 fin 6 finding shows that a chain link
can be open while the board otherwise works. ✅ **There is a free integrity test and the `w` command
prints it:** `U10` inputs D4 to D7 are tied to ground in copper, so the top nibble of that byte must
read `0`.

#### The sequencer machine's two encoder layers

**Base layer — the step.** The panel was silkscreened for this machine, so no encoder is
reinterpreted. The target step is **the held step button, or the step that the last press selected**.
🔑 **The held step is what makes the documented gesture work at all**, because UI selects a step on
its *release*: without it, "press and hold the step button and rotate the NOTE 1 encoder" would edit
the step before it. ✅ A machine that uses the held step tells UI, and UI then marks that button used
so its release does not toggle the step off again — the same rule note entry already uses.

✅✅ **VALIDATED ON HARDWARE 2026-12-28 — the human reports "it looks good", tested from 30 to 240
BPM.** 🔑 That range matters: it is what proves the hold-on-the-last-active-step rule reads correctly
at both ends, where following every step would have strobed at 240 and crawled at 30. ⚠️ **It covers
the display only. The play-mode transposition in the same build is NOT exercised by it.**

**Base layer in PLAY mode — the board follows the PLAYHEAD** *(the human, 2026-12-28)*. The windows
show the step that is sounding, so the operator can watch a running sequence. The board is
**read-only** there, because `OnEncoder()` refuses a channel that is not in Edit mode, which is the
manual's own rule. 🔑 **It holds on the LAST ACTIVE STEP**, not on every step the playhead crosses — the human settled
that the same day. An inactive step has nothing worth reading, and following every one of them
strobed the windows for no gain, so the board now changes once for each note the channel plays.
🔑 **It is set before the mute test, so a muted channel still shows its steps.** The display follows
the sequence, not the MIDI output. ⚠️ **A stopped playhead falls back
to the held or selected step**, or the board would go to dashes the moment the transport stops.
⚠️ Only `SequencerMachine` paints this board at all, so a chord, drone or drum channel stays dark.
⚠️ **Executed — awaiting validation.**

**Track layer — the channel, reached by holding a green button.** ✅ **SIX windows carry a green
silkscreen label since 2026-12-28**: **NOTE 1 → MIDI CH IN** (0 to 16, where **0 means ALL
CHANNELS**), **NOTE 2 → MIDI CH OUT** (1 to 16, no "all"), **NOTE 4 → DIVIDER**, **LENGTH → channel
LENGTH**, **VOLUME → channel VOLUME**, **TRIGGER → SCALE**. The other nine slots read blank, which is what the machines doc asks
for. ✅ **A turn in this layer marks the held green button used**, so its release does not change the
mute state — the rule that already protects the green button of a length gesture. ⚠️ A green press
with *no* turn still enables or disables the output.

#### ⚠️ Seven readings with no document behind them

1. ⚠️⚠️ **THE SCALE IS NOT APPLIED TO A NOTE, SO A NOTE ENCODER STEPS ONE SEMITONE.** The manual says
   "You can set the note to any note within the channel *Scale*", but a scale mask is relative to a
   **root** and this machine has none — the data model holds no track key field and NOTE 1 is per
   step. This is [open question 10](#open-questions), unimplemented on every machine, and the code
   does not change that here.
2. ⚠️ **ONE DETENT BELOW THE FLOOR RETURNS A FIELD TO EMPTY**, and one detent up from empty writes a
   base value. No document gives a way to clear a field, and without this rule a NOTE 2 could never
   be removed once it was set.
3. ⚠️ **A STEP WHOSE VOLUME IS EMPTY READS AS DASHES**, not as the channel volume that `FireStep()`
   would actually use. The field is empty, and the channel value is one green hold away.
4. ⚠️ **AN EMPTY CC NUMBER TAKES 1, which is modulation**, on its first detent.
5. ⚠️⚠️ **SUPERSEDED 2026-12-28 — A NOTE ENCODER NOW ACTIVATES THE STEP.** This code first read the
   manual as *"an encoder edit on a held step does not activate that step"*, because the manual puts
   the encoder gesture under a step that has already been added. 🔑🔑 **THAT READING MADE A SILENT,
   INVISIBLE STEP, AND THE HUMAN REPORTED IT AS A BUG:** the operator dialled NOTE 1, read the value
   in the NOTE 1 window, and heard nothing, because `FireStep()` returns on `!step.State` before it
   sends any note. Nothing said why. ⚠️ **An inactive step is WHITE and an active step is YELLOW, 3
   dies against 2**, which the source comment already calls hard to see, and ⚠️ **`d` printed only
   active steps**, so neither the panel nor the serial port stated the fact.
   - ✅ **The rule now:** a turn of a NOTE 1 to NOTE 4 encoder that leaves the step holding at least
     one note sets `State` true. `IsNoteControl()` and `AnyNoteSet()` in `SequencerMachine` are the
     test.
   - ⚠️ **Clearing every note does NOT deactivate the step.** A press is the way to switch a step
     off, and the manual gives that its own section. An active step with no note still sends its
     program change and its CC messages, which is what `FireStep()` has always done.
   - ✅ **`d` now prints an inactive step that holds a note, marked `(OFF, SILENT)`.** A step with no
     note and no state is still omitted.
   - ⚠️ **Executed — awaiting validation.** The fix is not run on hardware.
   - ⚠️ **A SECOND CAUSE OF A SILENT STEP IS NOT EXCLUDED and it was not touched:** `FireStep()`
     returns on `AnyNoteSounding()`, so **a gate that overruns swallows the whole of the next step**.
     The default gate is 5 tenths, which is half a step, but the LENGTH encoder reaches 25.5 steps.
     ❓ **If a step still falls silent with `d` showing it active, read its LENGTH first.**
   - ❓ **ADJACENT AND NOT PERFORMED:** `OnStepButtonPressed()` writes `NOTE 1 = 57` whenever a press
     turns a step on, which **overwrites a NOTE 1 that the operator dialled**. Switching a step off
     and on again therefore loses its note. Writing 57 only into an empty NOTE 1 would keep both
     behaviours. **Not changed — it is a separate decision.**
6. ⚠️ **A SHORT PRESS AND A LONG PRESS BOTH FIRE FOR ONE HOLD OF A SHAFT.** 🔑 This is **not** the rule
   of the step buttons, where UI gives no release event to a button that reached `LONG_PRESS_MS`. It
   is safe here because no shaft carries two actions that collide: the three CC shafts act on the
   press and have no long press, and NOTE 1 does nothing on the press and resets the step on the long
   press.
7. ⚠️ **A 3-DIGIT WINDOW SHOWS `  7`, NOT `007`.** No document says which.

#### ⚠️ Three things the code deliberately does not do

- ⚠️⚠️ **THE CHANNEL LENGTH THAT THE TRACK LAYER WRITES CHANGES NOTHING ON PLAYBACK.** The manual says
  it "override[s] the length of any steps", but the field is **never empty** — `Reset()` writes 16 —
  so an unconditional override would make the per-step LENGTH unreachable, and the per-step LENGTH is
  itself a documented step parameter. ❓ **The human must settle which one wins.** `GateMicros()`
  still reads the step field only, so turning this knob is currently silent.
- ⚠️ **THE TRIGGER BYTE IS WRITTEN AND SHOWN BUT NEVER ENFORCED.** `src/StepSettings.h` is the **first
  place that gives `Step.Trigger` a byte encoding** — the ratio family `1.1`–`1.8` at 0 to 7 and the
  six position values at 8 to 13. ❓ **That encoding is a reading, and a `Trigger` byte is a SAVED
  byte. Pin it before a song file exists.**
- ⚠️ **ONE DETENT MOVES A VALUE BY ONE, AND NOTHING ELSE.** The encoder step size is still the open UI
  decision this document already records: velocity scaling, or push-and-turn for a coarse step. ⚠️ So
  a 0–127 field takes **6.4 full turns** end to end. ❓ Neither answer is decided, so neither is built.

#### What is implemented and correct by the documents

- ✅ **The font is software and the segment map is per display type**, which is what the 2026-12-18
  measurement and the human's generalisation ask for. Three maps cover fifteen windows.
- ✅ **A note reads letter + octave with the decimal point as the sharp.** D and D♯ use the lowercase
  `d`, which the document's own `d.3` example shows, because a 7-segment digit cannot form a D.
  ⚠️ A second point on the octave digit, as a flat, was built and reverted on 2026-12-26 — see
  [Note](#note).
- ✅ **A velocity is stored 0–127 and shown 0–99.** 🔑 The shaft works in **display** units and writes
  the velocity back, which is the arithmetic this document describes ("an encoder detent moves
  velocity by 1 or 2"). The second conversion is exact, so the first turn puts an off-grid velocity —
  such as the 103 a MIDI keyboard writes — onto the grid and nothing drifts after that.
- ✅ **CC7 is skipped in the direction of travel.** The manual reserves it outright for the envelope,
  so letting the operator select it would be a silent dead value.
- ✅ **A long press of the NOTE 1 shaft resets the step.** ⚠️ It **keeps** the active state and gives an
  active step NOTE 1 = A3, because switching a step off has its own section in the manual, so a reset
  is read here as a reset of the *values*.
- ✅ **A press of a CC shaft changes which of its two windows the knob edits**, and that window carries
  a decimal point. ⚠️ **NOT VERIFIED** that data bit 7 reaches the decimal point on these reworked
  displays. A point that never lights hides the marker and nothing else.
- ✅ **With no step selected every window reads dashes.** A dashed window says "empty" *and* proves the
  window is alive. A blank window and a dead chip look the same.

#### ⚠️ Current, and two windows that cannot light

⚠️ `R18`, `R25`, `R26`, `R27`, `R28` and `R29` are all 33 kΩ, so each chip gives ~22.5 mA per segment
and reaches ~180 mA with all eight on. **Six chips reach ~1.08 A at full intensity**, on top of the
fins' ~1.8 A all-white, against a 4 A supply. The firmware starts at intensity `0x04`, and `<` and `>`
change it. ⚠️ **None of these figures is measured on this board.**

⚠️ **`U26` and `U27` are NOT FITTED**, so chip `U32` drives nothing and the **PROGRAM** and **TRIGGER**
windows stay dark. The firmware still writes them, because the frame length must match the chain.

#### The bench order, cheapest first

1. Send **`w`**. It prints the two switch bytes, the held shafts, the bad-transition counts and **the
   digit registers as they went to the chips**. 🔑 It does *not* re-render what a window "should" show
   — the `benchPattern()` fault of 2026-12-09 is exactly that trap.
2. Read the top nibble of the `U10` byte. A set bit there is a chain fault and **no switch can be
   trusted**, because copper ties those four inputs to ground.
3. Press one shaft and send `w` again. A shaft that appears proves the chain link through `J16`.
4. Select channel 1, long-press its yellow button to reach Edit mode, press one step button, then
   read the panel. Thirteen windows must leave dashes and show that step.
5. Turn NOTE 1 one click and read the window. ⚠️ Then send `w` and read the **bad transition count**.
   A rising count means the poll rate is too slow or a contact bounces.
6. Hold a green button and turn NOTE 4. Six windows must light: MIDI CH IN, MIDI CH OUT, DIVIDER, LENGTH, VOLUME and SCALE. Release green and confirm the
   channel output did **not** change.

---
### ✅✅ The USB host start is DEFERRED, and USB output plays *(2026-12-27)*

**Status: Validated on hardware.** The full bench narrative, the 2.97 V back-feed measurement and the
device table are in [`16-channel-sequencer-hardware.md`](16-channel-sequencer-hardware.md#-bring-up-result--the-hub-works-and-the-power-on-order-was-the-fault-2026-12-27).
This section is the firmware.

#### 🔑🔑 `usbHost.begin()` can never return, so `setup()` must not call it

`USBHost_t36/ehci.cpp` line 107 holds two loops with **no time limit** — one waits for the USB2 PLL to
lock, one waits for the EHCI reset. Powered synths on the hub at boot stopped the sketch inside that
call, for ever. The module printed **no banner** and answered **no serial command**.

⚠️⚠️ **A live COM port proved nothing.** The Teensy USB **device** stack starts before `setup()` runs,
so the port enumerates and stays stable while the sketch is dead. A reset did not help either, because
it reran the same code into the same bus.

#### The split

| Call | Where | What it does |
|---|---|---|
| `MidiController::Begin()` | `setup()` | Opens Serial2 only. 5-pin DIN MIDI works from boot. |
| `MidiController::BeginUsbHost()` | `loop()` | Calls `usbHost.begin()`. Can stall for ever. |
| `serviceUsbHostStart()` | `loop()` | Schedules it, prints each attempt, counts them. |

✅ **DECIDED 2026-12-27 by the human:** a **2000 ms** delay and a maximum of **5 attempts**.

🔑 **`Update()` now guards `usbHost.Task()`**, which must never run before `begin()` has returned —
the controller and its memory pools do not exist until then. `PollDin()` runs from the first pass,
because the DIN input is independent.

🔑 The sketch prints a warning line and **flushes it** immediately before the call. A stall after that
point leaves no other evidence.

✅ `i` now prints `host started=` and `start attempts=n of 5`.

#### 🔑🔑 The retry guards ONE fault, and it is NOT the stall

**A retry of a call that never returns is unreachable code.** The counter is never reached. The retry
therefore guards the *other* fault only: `begin()` returns and no device binds, which is the
`devices=0 of 4` symptom. A second call is made **only while no device has bound**, which is the one
moment at which no pool entry is in use — `begin()` re-runs `init_Device_Pipe_Transfer_memory()`, and
that function is not written to be called twice.

⚠️ **Two choices in the code are mine, not the human's and not a document's.** `USB_HOST_RETRY_MS` is
**3000 ms** — the gap must exceed one enumeration, or a retry fires while a device is still binding,
and no enumeration time has been measured. **If slots appear and then vanish, raise it.** And the
module **stops after the last attempt** rather than retrying for ever, because an endless retry masks
a real fault — the same trap as the `h` auto-config command on the fin chain.

#### ⚠️⚠️ A USB device that does not drain FREEZES THE WHOLE INSTRUMENT

`MIDIDeviceBase::write_packed()`, `USBHost_t36/midi.cpp` line 292, spins in a bare `while (1)` when
both transmit buffers fill. The library author's own comment there reads `// TODO: call yield() ??`.
🔑 An **empty** slot is harmless, because the function opens with `if (!txpipe) return;`.

**The K-2 (`1397:121C`) triggers this. The PRO 800 (`1397:125F`) and the Neutron (`26A0:0040`) do not.**

🔑🔑 **The indicator is `messages read` in `i`.** PRO 800 49, Neutron 1,786, **K-2 zero in every
reading**. A device that talks back services its endpoints, and so it also drains the host's output.

⚠️ A freeze takes down the panel, the DIN output and the transport at once. **Only the reset button
recovers it.** Our firmware cannot detect it, because the block happens inside the library before any
of our code runs.

⚠️⚠️ **SHARPENED THE SAME DAY: POWERING THE K-2 ON HALTS THE SYSTEM ALMOST AT ONCE.** The human
reports that the module stops as soon as the K-2 is switched on, not after a period of playing. So
the first writes to a newly bound K-2 block, rather than the transmit buffers filling gradually.

✅ **RESOLVED the same day by the human: the transport WAS running.** So the block is the first
note-on written to the newly bound slot, not the traffic around enumeration. 🔑 That means a firmware
guard is possible in principle, but only by proving a device drains BEFORE it is trusted with a note —
the block happens inside the library on the first write, so nothing can be recovered after it.

🔑🔑 **CONSEQUENCE — THE K-2 CANNOT SHARE THE USB HUB AT ALL.** In a case where everything powers on
together, the K-2 would halt the module on every power-up. So moving the K-2 to the 5-pin DIN output
is **required for operation**, not a preference.

#### ❓ Open

- ❓ **Whether to guard the blocking loop in firmware.** It can be done, but not cleanly.
- 🔑 **The recommended split, NOT yet adopted: PRO 800 and Neutron on USB, K-2 on the 5-pin DIN
  output.** No hardware change and no firmware change.
- ❓ **Whether the K-2 has a USB-versus-DIN mode setting.** Not checked against its manual.
- ⚠️ **Untested: everything switched on together** on one feed, which is the shipped condition.
- ⚠️ **Note entry is still DIN only.** USB host remains a diagnostic input path. It feeds no step and
  no clock.

---
## Decisions Made

| Topic | Decision |
|-------|----------|
| Controller | Teensy 4.1 |
| Parameter layers | Three layers by gesture: base (per-step), ALT via **black long-press** (per-step, 12 slots undefined), channel via **green hold** (DIVIDER, LENGTH, VOLUME, SCALE). ⚠️ Layers are machine-interpreted — a machine with no step data has no ALT layer |
| Envelopes | Volume-modulating envelopes use a **CC7 ramp**; ratchets are repeated note-ons |
| MIDI clock | Forwarded — 0xF8/0xFA/0xFC to DIN and internal synths, 1:1 from the 24 PPQN input |
| Message order | Program change → CC → note-on |
| Step display | Unlit past the channel length, **white** within it and inactive, **yellow** when active |
| MIDI IN | Note entry only — notes, length, velocity, by holding a step **or** by live recording. Not a clock source, not a thru |
| DIN OUT A/B | Duplicated output for patching convenience — one logical port, one UART |
| USB MIDI | **Host only**, for internally mounted synths (Behringer K-2, PRO-800, + spare). No panel socket; external gear uses DIN |
| MIDI routing | ✅ **No per-track port** *(2026-10-11)* — every message goes to **USB, MIDI OUT 1 and MIDI OUT 2 alike**; a channel is addressed by MIDI channel number only. `midiPort` removed from the struct. ⚠️ **16 destinations in total, not 16 per output**, and the [DIN bandwidth ceiling](#envelope) now applies to every track with no USB escape hatch |
| USB device count | Minimum 3 slots (declare 4 — spare slots cost nothing) |
| USB power | ✅ **Revised 2026-10-11** — devices self-powered; **the hub runs from its own external 5 V 4 A PSU**, not the Kosmo rail. Teensy VHST stays unconnected, and the `J20` **+5 V leg must be left unwired**. ✅ The 500 mA polyfuse is **no longer required**, because the 40 A rail no longer reaches the USB connectors. ⚠️ Four sockets still sit behind 4 A; ❓ per-port limiting in the GB-74456 unverified; ❓ the brick's mains feed is unspecified in [`power-distribution.md`](power-distribution.md) |
| USB hub form | ✅ **Chosen 2026-10-11 — Goobay GB-74456**, 4-port (1× USB 3.2 + 3× USB 2.0), aluminium shell, captive USB-A cable, **external 5 V 4 A PSU**. ✅ Meets the one criterion that mattered (external 5 V). ⚠️ **Diverges from two recorded criteria** — it is a **USB 3.x** hub and a **consumer-shell** unit, both in the stage-1 *avoid* column, and its **hub IC is not published**. All three become bring-up checks; see [the hub](#-the-hub-is-chosen--goobay-gb-74456-2026-10-11). A custom PCB remains stage 2 |
| USB ground isolation | **None built in** *(revised 2026-09-17)* — if hum appears, fit an inline full-speed USB isolator dongle upstream of the hub. The earlier "split plane now, it cannot be retrofitted" argument applies to a fabbed board, and was not a reason to fab one |
| Part storage | **Local SD card** on this module. Master sends song index, part index and transport only. ⚠️ The card is read and written **only** on LoadSong / SaveSong — never on a part change |
| Memory model | **Three tiers** *(2026-10-09, revised 2026-10-11)*. SD on load/save **and discard**; **PSRAM holds the song once** — the working song only, **513.8 KiB**; **one 32.1 KiB part resident in on-chip RAM** is what the clock path reads. All 16 parts in RAM is not an option: 513.8 KiB exceeds the whole of RAM2. Exact sizes: `Step` 16 B, `Channel` **2,055 B**, `Part` **32,880 B**, song **526,080 B**. ✅ PSRAM validated 2026-10-09 — full memtest pass, 8 MB at 105.6 MHz. ❗ **The baseline copy was dropped, which leaves the discard gesture reading from SD and possibly with no source at all** — see [What dropping the baseline costs](#-what-dropping-the-baseline-costs) and [OQ 38](#raised-by-the-humans-2026-10-11-inputs). See [Memory Model](#memory-model--decided) |
| SD write policy | **Master-commanded only** *(2026-10-09)*. The card is written solely on the master's `SaveSong`, under the index that command carries; edit-mode exit and part changes write back to **PSRAM only**. With no Song Manager connected the module sits on **song 1, part 0** and never writes the card. ⚠️ Standalone edits therefore cannot be persisted at all — accepted, to remove any chance of a save landing under a stale index |
| Control link | **Asynchronous serial + ground** to the Song Manager *(2026-10-03)*. Not on Case 1's I2C bus; address 11 moot. Both ends Teensy 4.1 at 3.3 V, so no level shifting. ⚠️ Protocol still unspecified, but see the three rows below |
| Link semantics | **Inherited from the I2C instruction set unchanged** *(2026-10-06)*. ⚠️ Except load song / save song, which that set has no opcode for |
| Link framing | **Serialized text, one packet per line, newline-terminated** *(2026-10-06)* — the same idiom as the song files and both CLIs. Resync is "discard to the next newline" |
| Link error detection | **A software checksum appended to the line as printable hex** *(2026-10-06)*. ⚠️ Algorithm open — XOR-8, sum-8 or CRC-8 |
| What crosses the link | **Song index, part index, transport** — and possibly automation. ⚠️ **Not** `SetParts` chunked part data; that is what local SD exists to avoid |
| Programming | Song Manager's serial CLI **extended to program this module across the link** (a `CliCommand` equivalent) |
| Trigger conditions | **Ratio `1.m` (m = 1–8)** and first/last 1–3 occurrences — 14 values. **Probability removed** 2026-10-05: nothing in this module plays at random |
| Divider | Mathematically consistent doubling: 1 = 1/16 … 32 = 2/1, **and 64 = 4/1** *(added by the manual 2026-10-06)*. ✅ The manual was corrected to match 2026-10-05 |
| Envelope span | One step interval (divider-dependent), not a literal 16th |
| Volume envelope | CC7 ramp, **10 points per step**, envelope wins over a step's own CC7 slot |
| ALT layer | Momentary — active only while the step button is held |
| Step button | Press activates / deactivates the step and sets NOTE 1 to A3. Long-press then press another step **copies** it. Inactive steps send nothing but retain their parameters |
| Note display | Letter + octave, decimal point = sharp |
| Disabled track | Advances silently, stays in phase |
| Panel SVG | Complete as drawn — no USB cutout needed |
| Source of truth | ⚠️ The **[user manual](16-channel-sequencer-user-manual.md)** as of 2026-10-05. This document is the implementation spec beneath it |
| Machines | **Ratified** — five machines: sequencer, chord, drone, arpeggio, drum. Each owns grid geometry, encoder meaning and display formatting |
| Mode LED | **Colour = machine, blink = edit mode, blink partner = red** *(manual, 2026-10-06)*. Red means recording, so red is **not** available as a machine colour. Sequencer is yellow. In **play** mode the LED goes **dark while the channel sends no MIDI** |
| Editing modes | **Two, not three** *(manual, 2026-10-06)* — play and edit. Edit mode **is** the recording mode; realtime-edit is not a separate state. `TrackMode` is `PLAY \| EDIT` |
| Live recording | Notes from an external keyboard, **in edit mode, with the clock running, quantised to the closest step**. No step button held. ⚠️ Write rules undecided — see [Live recording](#live-recording) |
| Channel length | Track LENGTH **is** `lastStep` — 1–128, set on the LENGTH encoder under green-hold |
| MIDI channel default | Channel *n* → MIDI channel *n*, editable per channel |
| CC7 | **Reserved outright** by the envelope — a step's CC slot targeting CC7 is ignored |
| Step overlap | A long step suppresses following active steps' note-ons; their CCs and program change still send |
| Step reset | Long-press the **NOTE 1 encoder** to return a step to defaults |
| Scales | **Four first** — `CHr` `PMa` `PMI` `BLU` — then more. Pinned until the first four work |
| Fractional gates | **Retained**, `0.1`–`0.9` of a step interval. This is what makes the scheduler time-based rather than pulse-counting |
| Drum lanes | 8 lanes × 16, up to 64 steps each. **A lane's settings are its first step's**, via long-press on the lane head. `divider` channel-wide |
| Arpeggio pattern | On the **ENV encoder** — direction pattern and octave range in one predefined value. No channel pattern field |
| Machine selection | **Green held + yellow pressed** — each press cycles to the next machine, the LED previews its colour, release of green creates it |
| Machine colours | Sequencer **yellow**, chord **cyan**, drone **green**, arpeggio **magenta**, drum **blue** *(2026-10-06)*. Cycle order is that order, wrapping. Red (edit blink) and white (inactive step) are not machine colours |
| Play-mode select LED | **Selection overrides activity** *(2026-10-06)* — selected channel solid; others lit for a note's length, and 100 ms max per non-note message |
| Edit mode, no clock | **Step editing** *(2026-10-06)* — incoming notes go to the held step; with no step held and no clock they are discarded |
| Live recording | Recorded notes **activate** the step and **merge** with its notes (fifth replaces first); ties round to the **next** step; past the last step it **wraps to step 1** *(2026-10-06)*. Recording adds only — it never removes |
| MIDI IN by mode | **Play** = transpose the channel; **edit** = record (quantised) or write to the held step *(manual + 2026-10-06)* |
| Scale snap | **Nearest scale note, ties to the lower note** *(2026-10-06)* — one rule for entry, recording and transposition |
| Transposition | **Per channel, from MIDI IN in play mode** *(manual)*. Sequencer transposes the sequence, chord the root, drum not at all |
| VOLUME display | **Store 0–127, display 0–99 scaled** *(2026-10-06)*. The editor keeps the 0–127 value and never round-trips through the display |
| Clock source | **From Case 1, through a 6N138 opto board** *(2026-10-06)* — tapped from Case 1's clock splitter, barrier at the Case 2 end, output diode-OR'd onto the CLOCK IN jack terminal internally. No main-board or firmware change. ⚠️ A patch cable between cases stays prohibited, and the cable shield grounds at **one end only** |
| Song identity | **The Song Manager dictates the song number** in its read/write commands *(2026-10-06)*. This module has no current-song state of its own to drift |
| Drone re-enable | **Picks up the running counter** *(2026-10-06)* — the module's in-phase rule wins over "starts when enabled" |
| Machines | **Stateless — 5 singletons, no per-channel instance state** *(ratified 2026-10-06)*. Persisted state in `Channel` (`EXTMEM`), runtime state in `ChannelRuntime[16]` (RAM2, out of the clock path's PSRAM). `pulse()` takes `const Channel&`, so **playback cannot mutate the song** |
| Machine swap | `machineType = x; validate(ch); reset(rt)` — nothing constructed, no second copy, **no undo** *(2026-10-06)*. ⚠️ Whether `validate()` clears or clamps the step data is still open |

## Open Questions

**The hardware is committed** — schematics drawn and PCBs ordered. What remains is firmware-level, plus one planning decision that gates the firmware.

1. ✅ **What counts as an "occurrence"** for the `FSt`/`LSt` trigger conditions — **answered: the repeats from the Song Manager**, which makes "last" knowable in advance. See Trigger.
2. ⚠️ **The control link protocol — still the live blocker, now partly specified.** **No firmware at either end until it is written down** — see [Ways of Working](ways-of-working.md#the-first-real-test). Three things are settled as of 2026-10-06: the **semantics are inherited from the I2C bus** unchanged, **only song structure crosses** (song index, part index, transport — not the ≈ 32.9 KB of part data, which is what local SD is for), and the **framing is newline-delimited text** with a **software checksum**. See [What actually crosses the link](#what-actually-crosses-the-link--and-what-does-not).

   ⚠️ **Two gaps the inherited set does not cover:** the manual's **load song / save song** have no I2C opcode (on that bus the master holds the song), and **automation** carries a `slaveAddress` and an opaque `target` that mean nothing on a module with 16 channels and no bus address. Both are new protocol surface rather than inherited behaviour.

   Nine decisions, each answerable on its own:

   | | Decision | Why it cannot be left to implementation |
   |---|---|---|
   | **2a** | ✅ **Answered 2026-10-06: serialized text, one packet per line, newline-terminated.** It matches the rest of the system — the song files are text, both CLIs are text — so one parser family serves everything. ⚠️ Three things it obliges: **no raw binary** in a payload (nothing may contain `0x0A`, which is free since only indices travel); a **line-length cap** with a stated overflow rule, because the receiver's buffer is fixed; and **CRLF tolerance**, since a terminal on either end may append `\r`. ✅ Its one real virtue: **resync is free** — on a bad line, discard to the next newline, which is exactly the desync failure the other framings need machinery to survive |
   | **2b** | **Addressing** — whether a frame carries a device address at all | Two nodes today; the manual says the link "can be shifted to CAN BUS when/if more cases are added", and CAN is addressed. One spare byte now costs nothing and saves a flag day later |
   | **2c** | **Message set and payloads** — the text keyword for each behaviour and the fields it carries. ⚠️ Three items are **not** inherited and have to be invented here: **`LoadSong` / `SaveSong`** (song index 1–99), the *"song not on this card"* reply that [Keeping the two cards in step](#keeping-the-two-cards-in-step--decided) needs, and — if automation crosses — a **target naming scheme** that says *which channel* and *which parameter*, since the I2C `target` byte assumes a single-purpose slave. ⚠️ **Plus an ordering rule, added 2026-10-09:** whether the master must emit **`SaveSong` before any `LoadSong`**, since Case 2 holds no unsaved state of its own and cannot save unprompted — see [OQ 34](#raised-by-the-manuals-2026-10-06-revision) | The behaviours are settled; their encoding is not |
   | **2d** | **Acknowledgement** — per-message ack, timeout and retry count, or fire-and-forget | Decides whether the Song Manager can know a part load succeeded. The I2C convention it inherits from had ACK in hardware; a UART has none |
   | **2e** | ✅ **Direction set 2026-10-06: a software checksum, computed in firmware and appended to the line as printable hex.** ❓ The algorithm is still open, and the three candidates differ more than they look: **XOR-8** (one line of code, catches a single flipped byte, blind to transposed bytes), **sum-8** (as cheap, slightly better spread), **CRC-8** (a dozen lines or a 256-byte table; detects all 1- and 2-bit errors in frames this short — the sweet spot for tens of bytes), **CRC-16/CCITT** (4 hex chars, more than this traffic needs). ⚠️ Whichever is chosen, **write down the exact byte range it covers** — everything before the checksum field, excluding the delimiter and the newline — because a two-end disagreement about the range is the classic way a checksum passes in testing and fails on the bench |
   | **2f** | **Interleaving and priority** — CLI text, runtime transport, possibly automation (2i) and possibly clock all share one wire | A 32-byte CLI reply queued ahead of a part change delays it. ⚠️ Newline framing makes this sharper, not softer: a line is **atomic**, so a long CLI line cannot be interrupted mid-way by a clock tick — the pre-emption unit is a whole line, which bounds the worst-case delay at one line's transmission time. If [clock rides the link](#where-the-clock-crosses) (transport 6b) that bound is the jitter figure |
   | **2g** | **Baud rate** | The traffic is tiny, so this is set by noise margin rather than throughput — slower is more robust on a bonded ground, and there is no reason to run 2 Mbit |
   | **2h** | **Reverse direction** — what this module sends back: acks, CLI output, status, errors | The link is bidirectional, which removes I2C's polled-read problem but does not say what travels back or how it interleaves with 2f |
   | **2i** | ❓ **Does automation cross at all** — and if so, as resolved `SetAutomation` events emitted by the master's `AutomationController` at each step boundary (which is what it does on I2C today), or as whole `AutomationSequence` records loaded once per part and run locally? | The second keeps automation off the wire at playback time and puts it in this module's own SD files beside the parts — the same argument that moved part storage local. The first keeps both ends simpler but adds step-boundary traffic competing with transport, and with clock if clock rides the link (2f) |

   With **2a** and **2e** set, the two that now gate the rest are **2c** (the keyword and field list — nothing can be written without it) and **2b** (whether a line carries a node id, which 2i may force anyway). ⚠️ Both are still cheaper to decide than to retrofit: changing either one breaks both ends at the same time.
3. ✅ **Keeping the two SD cards in step — answered 2026-10-06: the Song Manager dictates the song number in the read and write commands.** This module has no "current song" of its own to drift, so no mismatch state exists. Files are keyed by the master's index, 1–99. Two consequences: a *"song not on this card"* reply joins the message set (OQ 2c), and **unsaved panel edits at a song switch** are now the only loose end — see OQ 34. See [Keeping the two cards in step](#keeping-the-two-cards-in-step--decided).
4. **ALT layer contents** — 12 reserved per-step slots, none defined. ⚠️ **This is also the only open question that moves the memory budget** *(noted 2026-10-09)*: if the 12 slots become per-step storage at a byte each, `Step` goes 16 → 28 bytes, a part goes 32,880 → 57,456 B and a song 513.8 → 897.8 KiB. Both tiers absorb it, but nothing should treat the 16-byte step as settled until this is answered. See [Memory Model](#memory-model--decided).
5. **CC7 ramp fine-tuning** — 10 points per step is the starting value, to be adjusted by ear against DIN timing.
6. ✅ **How the clock crosses — answered 2026-10-06: transport 6c, a 6N138 opto on a hand-wired board, tapped from Case 1's existing clock splitter.** The barrier sits at the **Case 2 end**: Case 1's ground travels in the cable (it is the TS sleeve at the Case 1 tap) but **dies on the LED cathode**, so no conductor is common to both grounds — land those same two wires on Case 2's CLOCK IN *jack* and its sleeve bonds the chassis instead. ⚠️ The Case 2 end of the cable must therefore be a connector that **cannot** be plugged into a patch jack. The output lands on the CLOCK IN jack's tip terminal internally through a series diode, needing **no main-board change** — the existing `D20` → 1 kΩ → HCT Schmitt conditioning still does its job. ✅ Best jitter of the three candidates and **no firmware change**: a real rising edge on Teensy pin 15, as drawn. Circuit, BOM, polarity audit and bring-up steps: [hardware doc](16-channel-sequencer-hardware.md#isolated-clock-from-case-1--the-hand-wired-6n138-board).

   ⚠️ **Three things that will bite**, each covered there: the **74HC14 inverting stage is not optional** — without it the Teensy triggers on the clock's falling edge, offset by one pulse width and by a *different* amount if the source's duty cycle varies with tempo; the cable **shield must be grounded at one end only**, or it becomes the second chassis bond the opto exists to prevent; and **Case 1's splitter node must be measured under LED load** before it is trusted, since a series diode or resistor there could sag it.

   *Not taken, kept for the reasoning:* **6a** MIDI clock over DIN — isolated by specification and it would have carried transport and start/stop too, but it needed a MIDI OUT in Case 1 and reopened the "MIDI IN is not a clock source" decision. **6b** in-band on the serial link — no hardware at all, but it made clock a protocol concern with a pre-emption rule and load-dependent jitter. ✅ Note the opto board **is** a MIDI input stage, so nothing built now is wasted if 6a is ever preferred. See [Where the clock crosses](#where-the-clock-crosses); tracked in [`inter-case-interconnect.md`](inter-case-interconnect.md#open-items) open item 5.
7. **Encoder step size and coarse/fine** — velocity scaling or push-and-turn. A UI decision; see the Step-Parameter Section above. The electrical side is settled.
8. ✅ **Transposition — largely answered 2026-10-06: it is the manual's Play Mode behaviour.** The control that was "missing" is **MIDI IN in play mode**: a note arriving on a channel's MIDI channel transposes that channel. So it is **per channel, from MIDI IN** — not per part, not from the panel, not an instruction on the link. Sequencer transposes the whole sequence, chord transposes the root, drum ignores it. ✅✅ **ALL FOUR RESIDUALS ARE ANSWERED BY THE HUMAN, 2026-12-28, and the feature is implemented:** the offset is measured from **NOTE 1 of the first active step that holds a note**, it is **LATCHED** (⚠️ changed from momentary later the same day), the pitch is **applied at output and never stored**, and the **drone follows and moves at once** while **arpeggio does not exist**. ✅✅ **VALIDATED ON HARDWARE 2026-12-28.** See [Play-mode transposition](#play-mode-transposition).
9. ⚠️ **Scale display codes — deferred with the scale set.** Only four scales are being built first and all four codes render, so this does not bite today. It returns the moment the set grows: eight of the ten deferred codes contain **M**, **W** or **X**, and `PMa`/`PMI` already differ only by a case a 7-segment digit cannot show. Cheaper to fix at four than at fourteen. See [Scale](#scale).
10. **When the scale lock is applied** — at note entry (destructive) or at playback (non-destructive). ✅ **The snap rule itself is answered** *(2026-10-06)*: **nearest note in the scale, ties to the lower note**, which is one rule for note entry, live recording and play-mode transposition alike. What remains is only *when* it runs. See [The snap rule](#the-snap-rule--decided) and [When the lock is applied](#-when-the-lock-is-applied).
11. ✅ **What track-level LENGTH is — answered: it *is* `lastStep`**, 1–128, on the LENGTH encoder under green-hold.
12. ✅ **VOLUME's 0–127 range on a 2-digit window — answered 2026-10-06: store 0–127, display 0–99 scaled.** `display = round(v × 99 / 127)`. ⚠️ The editor must keep the encoder's own 0–127 value rather than round-tripping through the display, or repeated edits drift. See [Volume](#volume).

### Raised by the move to the user manual as source of truth, and answered *(2026-10-05)*

| # | Question | Resolution |
|---|---|---|
| 13 | Does realtime-edit survive? | ✅ **Answered again, differently, on 2026-10-06 — not as a separate mode.** The manual's Live recording section makes **edit mode itself the recording mode**: one editing state, blinking machine-colour ↔ red. The 2026-10-05 answer ("yes, the human will add it") is superseded, and no gesture or LED state is needed. See [Modes](#modes) |
| 14 | Does green-hold + step still set the length? | ✅ **Yes**, on every machine that has a step count. The drone ignores it |
| 15 | Are fractional gate lengths dropped? | ✅ **No** — retained, `0.1`–`0.9`. The manual's omission was an oversight and is corrected there |
| 16 | The divider table skips the half note | ✅ **Corrected in the manual** — `8 → 1/2`, `16 → 1/1`, `32 → 2/1` |
| 17 | Envelope display codes | ✅ **`R43` was a typo for `Ra4`**, corrected in the manual. Codes are `Gat` `SaV` `Ra2` `Ra3` `Ra4` |
| 18 | Is the probability trigger family dropped? | ✅ **Yes, removed** — nothing in this module decides what to play at random |
| 19 | Four scales or fourteen? | ✅ **Four first, more later — pinned** until the first four work |
| 20 | Drum per-lane fields have nowhere to live | ✅ **No new fields.** A lane's settings *are* its first step's, reached by long-pressing the lane head. `divider` stays channel-wide |
| 21 | The arpeggio pattern has two homes | ✅ **The ENV encoder owns it** — pattern *and* octave range, from a predefined list. There is no channel pattern field |
| 22 | The manual's button names are inconsistent | Still worth settling in the manual — "channel config-button" vs "channel edit-button" |

### Remaining, after that pass

23. ✅ **Closed by the manual's 2026-10-06 revision.** Realtime-edit needed neither a gesture nor an LED state in the end, because it is not a separate mode — **edit mode records**, and the blink partner is **red**. What it leaves behind are questions 30–32 below. See [Modes](#modes).
24. **Only the `1.m` row of the ratio trigger grid is defined** — `1.1`–`1.8`, "one pass in every *m*". Whether `2.3`-style conditions ("the 2nd pass of every 3") exist is unstated. See [Trigger](#trigger).
25. ✅ **How a channel's machine is selected — answered: green held + yellow pressed**, cycling colours, committed on green release. See [Selecting a Channel's Machine](#selecting-a-channels-machine). Two follow-ons remain: the **cycle order**, and the two unassigned colours (OQ 28).
26. **Drum lane paging** — the manual's own `TBD`: a lane of up to 64 steps needs a way to reach pages 2–4, and nothing on the panel is assigned to it.
27. ✅✅ **ANSWERED BY THE HUMAN 2026-12-28 — four directions at four octave ranges, 16 entries.** `Up1`–`Up4`, `dn1`–`dn4`, `Ud1`–`Ud4`, `dU1`–`dU4`, encoded as `direction × 4 + (octaves − 1)`. The manual left it as `TBD`, "the usual suspects". ⚠️ **The pattern code is a SAVED byte in step 1's `Envelope`** — pin the encoding before a song file format exists. See [The arpeggio machine](#-the-arpeggio-machine--the-fifth-and-last-machine-2026-12-28).
28. ✅ **Machine colours and cycle order — answered 2026-10-06.** Chord is **cyan**, arpeggio is **magenta**, and the cycle runs **sequencer → chord → drone → arpeggio → drum**, wrapping. Red is spent on the edit blink and white on the step grid, so neither is a machine colour. ⚠️ **One bring-up item survives:** cyan and magenta are both *mixed* colours sharing one current setting across the three dies, so the brightness trim decides whether **cyan reads distinctly from blue and white** — a measurement, not a planning question. See [Selecting a Channel's Machine](#selecting-a-channels-machine).
29. ✅ **The drone's gate phase on re-enable — answered 2026-10-06: it picks up the running counter.** The module's general in-phase rule wins; the drone section's "starts when enabled" wording was the outlier and is corrected in the [machines doc](16-channel-sequencer-machines.md#drone-machine). Enabling a drone mid-run joins the bar where the other channels are, so a re-enable never shifts the phrase.

### Raised by the manual's 2026-10-06 revision

30. ✅ **The play-mode LED — answered 2026-10-06.** **Selection overrides activity:** the selected channel is **solid** in its machine colour, and the other fifteen show activity — lit for **the length of a sounding note**, and **100 ms maximum** for a non-note message, which is what stops a CC7 ramp pinning the LED on. ⚠️ Two firmware consequences: the LED follows the scheduled *gate* (so fractional gates and ratchets produce several short lights per step), and an enabled-but-resting channel is dark, leaving enable readable only from the green LED. See [Modes](#modes).
31. ✅ **Edit mode with no clock — answered 2026-10-06: it is step editing.** Incoming notes go to the **held** step, and a note arriving with no step held and no clock is **discarded**. ⚠️ One reading flagged rather than decided: while the clock *is* running, a held step is taken to win over quantising. See [Modes](#modes).
32. **Live recording's write rules — three of five answered** *(2026-10-06)*. ✅ A recorded note **activates** its step; it **merges** with the notes already there under the four-note limit (fifth replaces first); a tie goes to the **next** step, and past the last step it **wraps to step 1**. ❓ Still open: whether **velocity and length** are captured, and what live recording means on **drone, arpeggio and drum**, none of which has a plain per-step pitch. ⚠️ Note the consequence of merge + activate: **live recording can only add**, never remove — undoing a mistake is a hand gesture. See [Live recording](#live-recording).
33. **Divider `64` at the extremes.** Added 2026-10-06: a step is four whole bars, a maximum gate is 102 bars, and a 128-step channel spans 512. Neither the gate scheduler nor the playhead indication has been thought through at that interval. See [Divider](#divider).
34. ✅ **Unsaved panel edits when the master switches song — ownership answered 2026-10-09.** Falls out of OQ 3's answer: the Song Manager names the song, so it can select another one while this module holds edited-but-unsaved channels, and the manual's save/discard gestures are per *channel*, not per song. ✅ **Only the Song Manager can decide to switch song, therefore only the Song Manager decides what happens to unsaved work.** This module never second-guesses it: it holds no "unsaved" state and needs **no dirty-tracking, no prompt and no refusal path**. That is a genuine firmware simplification, not just a tidy division of labour. ❓ **What remains is the link protocol's business** (see [OQ 2c](#open-questions)): whether the master **always emits `SaveSong` before `LoadSong`** — the obvious default, costing one 513.8 KiB card write per song change and losing nothing — or deliberately discards. ⚠️ If the protocol stays silent the behaviour is **silent discard**, and the performance-time consequence is worth stating plainly: someone editing on the sequencer's panel loses that work the moment anyone changes song on the Song Manager, with no warning on either panel. ⚠️ **Consequence for Case 1:** the Song Manager's existing `onProgrammingEnded` is the natural hook to emit `SaveSong` across the link, but that module has no link code at all yet — so this is a requirement to carry into the protocol work, not a change to working firmware. See [Keeping the two cards in step](#keeping-the-two-cards-in-step--decided).
35. ✅ **Stateless machines — ratified 2026-10-06.** Machines are pure behaviour: **5 singletons instead of 80 objects**, every call taking the channel it acts on, no non-const data members. ✅ It **dissolves M7** — with no instance lifetime there is no "created" to interpret, and a swap becomes `machineType = x; validate(ch)`. It also makes the manual's **discard** gesture cheap in *bookkeeping* — no undo copy and no dirty-tracking, because the channel struct holds all the state. ⚠️ **But it is no longer free, and the 2026-10-09 correction has been reversed** *(2026-10-11)*: that correction changed this from "reload the part from SD" to "copy from the PSRAM baseline", and **the baseline no longer exists**, so discard is an **SD read** again. ❗ It may also have **no source at all** in the no-master state — see [OQ 38](#raised-by-the-humans-2026-10-11-inputs). It still makes a save complete by construction, and makes a machine a pure function of (channel, pulse) → scheduled events. ⚠️ Memory is the *weakest* of those gains — ~4 KB on a board with 512 KB of RAM2. ⚠️ **One obligation, and it is a trap:** "all state in channels and steps" must not mean *in the part struct*, because that struct lives in `EXTMEM` and the clock path is forbidden PSRAM. Runtime state needs a **separate `ChannelRuntime rt[16]` in RAM2** — cursor, counters, CC7 ramp position, ratchet sub-counters, pending note-offs, the drone's three sine phases — leaving the `EXTMEM` struct purely persisted, which also keeps runtime values out of the save file. The `IMachine` interface is written in this form in the [machines doc](16-channel-sequencer-machines.md#-stateless-machines--one-instance-per-type-all-state-in-the-channel), and it closes machines-doc collision 7. ❓ The only remnant of M7 is whether `validate()` clears or clamps the step data.
36. ✅ **The memory model — answered 2026-10-09: three tiers. Revised 2026-10-11 to one song copy.** SD on load, save **and discard**; the song held **once** in PSRAM (the working song, 513.8 KiB), **one 32.1 KiB part resident in on-chip RAM** as the only thing the clock path reads. All 16 parts in RAM was considered and is not possible — 513.8 KiB exceeds the whole of RAM2. ✅ **The baseline copy was dropped 2026-10-11** (from the human): load, save and discard all act on the working song, and with no master it is still the working song being edited. ⚠️ Exact sizes corrected 2026-10-09 and again 2026-10-11 after `midiPort` was removed: `Step` 16 B, `Channel` **2,055 B** (the step array *plus* **7** channel-level bytes), `Part` **32,880 B**, song **526,080 B**. The briefly-stated 32 KiB / 512 KiB counted the step array only. ❗ **Dropping the baseline is not free** — it leaves discard reading from the card and possibly sourceless; see [What dropping the baseline costs](#-what-dropping-the-baseline-costs) and OQ 38. See [Memory Model](#memory-model--decided). ✅ **The SD save trigger is answered too** *(2026-10-09)*: **writes to the card happen only on the master's `SaveSong`**, under the index that command carries. Edit-mode exit writes back to **PSRAM only**. With no master connected the module sits on **song 1, part 0** and never writes the card at all — which removes any possibility of saving under a stale index, at the accepted cost that standalone edits cannot be persisted. ❓ **Two sub-questions remain.** First, whether the **USB serial CLI** counts as an authorised commander for `LoadSong` / `SaveSong`, or is explicitly developer-only — this matters immediately, because Case 1's end of the link is not fitted, so until it is there is *no* way to persist anything. Second, whether "song 1" with no master means `song_1` is **loaded from the card at boot** or the module starts empty; a read is not restricted by this decision, but auto-loading is not what the decision says.
37. ✅ **The part-swap copy budget — largely answered by measurement, 2026-10-09.** A part change copies 32.1 KiB (**32,880 B** as of 2026-10-11) PSRAM→RAM and must complete inside one step interval; the tightest case is divider 1 at 200 BPM, a **75 ms** window needing better than **0.44 MB/s**. The full memtest sweep measured **~31 MiB/s aggregate** (912 MiB of write-plus-verify in 29.60 s) with per-word `volatile` access and a full cache flush every pass, so it is a floor — a 32.1 KiB part copies in **~1 ms, roughly 70× inside budget**. ❓ What remains is not the rate: whether the swap still wants **double buffering** (a second 32.1 KiB buffer filled on `SetPartIndex` and pointer-flipped on the step boundary, making the swap atomic rather than merely fast enough), and whether the buffers belong in DTCM or RAM2. Both are firmware-time choices now, not blockers. See [Memory Model](#memory-model--decided).

### Raised by the human's 2026-10-11 inputs

38. ❗ **What does discard do when there is no last-saved state?** Dropping the PSRAM baseline *(2026-10-11)* makes the channel discard gesture an **SD re-read** of that channel from `song_<n>`. But two already-settled decisions collide with it: with **no master connected** the module never writes the card, and ❓ whether it *reads* `song_1` at boot in that state is still open (OQ 36). If it does not auto-load, the working song starts empty, nothing was ever saved, and **discard has nothing to return to**. ⚠️ **This is the state the module is in right now**, because Case 1's end of the link is not fitted. The smallest coherent options: discard becomes a **no-op or error flash** when the card has no song at the current index, or the module **auto-loads `song_1` at boot** (which would also answer OQ 36's second sub-question). ⚠️ Also unmeasured: an SD read has unbounded latency, so discard must run **in the loop, never in the clock ISR**. See [What dropping the baseline costs](#-what-dropping-the-baseline-costs).
39. ✅ **MOSTLY CLOSED 2026-12-16 — the hub is bench-checked and it works.** ✅ It enumerates under `USBHost_t36` and passes a device through, so the **first bench check passes** and the USB 3.x divergence is not fatal. ⚠️⚠️ **But the premise of this item was wrong: the hub has NO PSU of its own. It is BUS-POWERED from the module's 4 A rail through a 500 mA fuse, on `J20` pad 1.** The "external 5 V 4 A PSU" recorded on 2026-10-11 was the module's own supply, conflated with the hub's. So the Class II question and the "where its mains comes from" question **do not apply — there is no second mains supply.** ❓ **Still open: per-port current limiting, and how an aluminium shell with a captive cable mounts inside the case.** ❗ **The build rule is VOID — `J20` pad 1 IS wired.** Full detail: [the as-built note](#-superseded-by-the-as-built--the-hub-is-bus-powered-2026-12-16). The original text follows. ⚠️ **The chosen hub diverges from this project's own buying criteria, and nothing has been bench-checked.** The [Goobay GB-74456](#-the-hub-is-chosen--goobay-gb-74456-2026-10-11) ✅ satisfies the criterion that mattered (external 5 V 4 A PSU, so VHST stays unconnected and the 40 A rail leaves the USB connectors). ⚠️ But it is a **USB 3.x** hub and a **consumer-shell** unit — both in the stage-1 *avoid* column — and its **hub IC is not published**. Open: ❓ does it enumerate under `USBHost_t36` at all (first bench check); ❓ does it have per-port current limiting, or does one bad cable take all four ports down behind 4 A; ❓ how is an aluminium shell with a captive cable mounted inside the case; ❓ is the brick **Class II** (no protective earth), which decides whether it adds an earth path to the [already-logged hum](README.md); ❓ **where its mains comes from** — [`power-distribution.md`](power-distribution.md) does not account for a second mains supply inside the enclosure. ⚠️ **And one build rule that must not be lost:** the `J20` **+5 V leg must be left unwired**, or the 40 A rail reaches the hub again and the 500 mA polyfuse becomes mandatory after all.
40. ⚠️ **The DIN bandwidth ceiling became a global limit, and it has never been measured.** Removing `midiPort` *(2026-10-11)* sends every message to USB **and** both DIN sockets, which deletes the "prefer USB-routed tracks for heavy envelope use" escape hatch that this document relied on. The ~**12 simultaneous volume envelopes** saturation figure now applies to the whole instrument unconditionally. ❓ Open: whether that ceiling is ever reached in practice, and if so whether the mitigation is **thinning ramp points** (currently 10 per step), **coalescing CC7 updates per output tick**, or reintroducing some form of per-track routing. ⚠️ The figure is arithmetic from the 31,250 baud line rate, **not a measurement**. See [Envelope](#envelope).
