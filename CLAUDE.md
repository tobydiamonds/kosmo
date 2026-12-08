# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Ways of Working — read this first

**The human plans, the machine executes, the human validates.** The human is accountable for the outcome. Full description and the status vocabulary: `docs/ways-of-working.md`.

What this means in practice when working in this repo:

1. **Read the module's functional doc before changing code.** It is the plan of record.
2. **Do not invent decisions.** If the plan is silent on something that must be settled, implement the smallest thing that satisfies the plan, record the gap as an open question in the doc, and say so in the report. Never fill a planning gap with a confident guess — once it is in the code it is indistinguishable from a specified behavior.
3. **Do not silently resolve contradictions** between a doc and the code/schematic. Surface them.
4. **Verified artifacts beat stated intentions.** If a netlist, an `.ino` or the bench disagrees with a doc, the artifact is the fact — record it as such and flag the difference.
5. **Report what was assumed and what was not verified**, not just what was done.
6. **Update the docs in the same pass** as the change.
7. **Stay in scope.** Propose adjacent improvements; don't perform them.
8. **Nothing is "complete" until the human has validated it on hardware.** Use the status vocabulary: Planned / In progress / Executed — awaiting validation / Validated / Blocked.

## Project Overview

Kosmo is a collection of modular synthesizer firmware projects. Multiple microcontrollers communicate over I2C in a master-slave architecture to form a complete music sequencing system.

**The system is two cases** (as of 2026-10-03):

- **Case 1 — built and playing.** Song Manager (master), Tempo/Clock, Drum Sequencer, Sampler, and **1 of 3** NTS-1 multieffects modules. Internal I2C bus. ⚠️ Has an unresolved audio hum that appears when the multieffects module is in use.
- **Case 2 — in assembly.** 16-Channel MIDI Sequencer plus 3 rack-mounted synths. Front panel assembly in progress, most components sourced, PCBs ordered, **firmware just begun — the UI module only**. The software architecture is being planned by the human.
- **The two cases are linked by asynchronous serial + ground**, Song Manager (Teensy 4.1) → 16-Channel Sequencer (Teensy 4.1). ⚠️ The **protocol is not specified** and the **Case 1 end is not fitted**. No audio and no patch cable crosses between the cases.
- **No further modules are planned** in the near future.

## Functional Documentation

The `docs/` directory contains the canonical functional specification for each module. **Always read the relevant module doc before making code changes** — it defines the intended behavior that code must implement.

- `docs/ways-of-working.md` — **Plan / execute / validate model, status vocabulary**
- `docs/README.md` — System overview, project status, and module index
- `docs/song-manager.md` — Song Manager (modes, playback, programming, I2C protocol)
- `docs/drum-sequencer.md` — Drum Sequencer (step patterns, clock, triggers, dividers)
- `docs/tempo.md` — Tempo/Clock (BPM generation, morphing, tap tempo, MIDI clock)
- `docs/sampler.md` — 5-Channel Sampler (Uno + Pi architecture, banks, mix levels)
- `docs/16-channel-sequencer-user-manual.md` — **16-Channel Sequencer user manual — the source of truth for this module** (read before the specs below)
- `docs/16-channel-sequencer.md` — 16-Channel MIDI Sequencer (Case 2 — tracks, steps, modes, control link)
- `docs/16-channel-sequencer-hardware.md` — 16-Channel Sequencer electrical architecture and bring-up checklist
- `docs/16-channel-sequencer-machines.md` — 16-Channel Sequencer machines: shell/machine split, input ownership, per-machine input semantics
- `docs/inter-case-interconnect.md` — The two-case split, the serial link decision, isolation rules
- `docs/power-distribution.md` — Mains inlet (AC-01 fused IEC + switch), fusing, wiring, 5V rail

## Build & Upload

These are Arduino IDE projects (`.ino` files). There is no CLI build system — use the Arduino IDE or PlatformIO to compile and upload:

- **Song Manager (master)**: Teensy 4.1 — `kosmo song manager/teensy4-1/song-manager-v2/song-manager-v2/song-manager-v2.ino`
- **Drum Sequencer (slave)**: Arduino Mega — `kosmo drum sequencer/uno/kosmo-5ch-drum-sequencer/kosmo-5ch-drum-sequencer.ino`
- **Tempo/Clock (slave)**: `kosmo tempo/kosmo tempo firmware/kosmo-tempo/kosmo-tempo.ino`
- **5-Channel Sampler (slave)**: Arduino Uno — `kosmo 5 channel sampler/uno/kosmo-5ch-sampler/kosmo-5ch-sampler.ino`
- **NTS-1 Multieffects (slave)**: Arduino Nano — `kosmo nts-1 multieffects/`
- **16-Channel MIDI Sequencer (Case 2)**: Teensy 4.1 — ✅ **Firmware started 2026-12-07** in `firmware/v1/16-channel-midi-sequencer/`, and **RESTRUCTURED 2026-12-08 by the human**: `class UI` (`src/UI.h`, an **injectable object**, not a namespace) now owns the panel AND all of the panel logic — the 160 buttons, the 160 LEDs, the selected channel, each channel's `Mode`, each channel's `Mute`, the two control-row LEDs, the 16 machine pointers, and the direct call into the machine of the selected channel. ⚠️⚠️ **THERE IS NO `Shell` AND NO `UiListener` — `src/Shell.h` IS DELETED.** A machine implements no interface and never registers itself; `UI` calls `Machine::OnStepButtonPressed(stepIndex, pressed)` on the selected channel's machine only. The old chain put handler bodies in three places (the interface, a `Shell::Adapter` that only forwarded, and the `Shell`), so one release crossed three dispatch tables. Other files: `src/PanelTypes.h` (`ButtonType`, `PressedButtons`, the 7 colour codes, `UiMonitor` — it includes neither `UI.h` nor a machine, which is what breaks the include cycle), `Midi::MidiController` (singleton, DIN on Serial2 + `USBHost_t36`), `Models::Step` / `Models::Channel` (**data only, no functions**), `Models::ChannelHelper` (**the only place a default value is set**), `Machines::Machine` / `Machines::SequencerMachine`. ✅ **Four more human calls 2026-12-08:** the `Models::OnOff` enum is **GONE — `Step.State` and `Channel.Mute` are `bool`** (`Mute == true` means no output); the `Channel::Machine*` field is **removed**, so `sizeof(Channel)` is now exactly the **2,056** saved bytes; a step button reaches a machine **ONLY when a channel is selected**; and the green button mutes **ANY** channel, not only the selected one, while **selecting another channel ENDS the edit session** of the channel being edited — ⚠️ it KEEPS the steps, and ❓ a true discard would need a 2,056-byte snapshot, **not decided**. ⚠️⚠️ **Steps 2 to 6 of the manual's first sequence were VALIDATED ON HARDWARE 2026-12-07, but the 2026-12-08 restructure rewrote the path of steps 2, 3 and 6 — RE-VALIDATION IS OWED.** ⚠️ **Step 1 and the clock are OUT OF SCOPE** by the human's call 2026-12-07. `Pulse()` is empty on every machine, and ❓ **with no `Shell`, the 16-wide `Pulse()` fan-out has no owner.** ✅ **Long press** fires **once while held** at **3000 ms** (`UI::LONG_PRESS_MS`, raised from 1000 ms by the human 2026-12-07), and that button then gives **no release event**. Two forms: the one-shot path in `UI::Dispatch()` plus `Machine::OnStepButtonLongPressed()`, and `IsLongPressed()` / `LongPressedRow()` as the held bitmap. 🔑 **`UI` marks EVERY held button of a gesture as used, so that button gives no event on its release** — that is what stops the green button of a length gesture from toggling the mute state; ⚠️ that rule is mine, not a planning decision. ⚠️ **The yellow/red blink is in `UI::PaintControlRows()` at `BLINK_MS` 250 ms** — the frame compositor still has no owner, and ❓ no doc gives the blink rate. It compiles (FLASH 32,184 / RAM1 variables 68,096). ⚠️ **Not exercised:** copy a step, the green-hold length gesture, a selection change between two channels, muting an unselected channel, and every machine except channel 1. **Read `docs/16-channel-sequencer.md` → "Firmware" before you change the module.** ✅ **Settled 2026-12-07 and still current**: `LastStep` is **1-indexed, max 128, a COUNT — subtract 1 when you iterate**; the **MACHINE** owns the green-hold length gesture, because it differs by machine type, which ⚠️ **supersedes the machines doc precedence table**; a non-const channel reference is correct (the 4-byte pointer is the memory saving, `const` costs nothing); NOTE 1 default = MIDI **57**; `Pause()` = Stop `0xFC` keeping the step counter; `Start()` sends Continue `0xFB` when paused; and `Pause()`/`Stop()` flush with `SendAllNotesOff()`, CC123 on all 16 channels — ⚠️ CC123 is the docs' second choice, so the scheduler must still track real note-offs for the gate lengths. ⚠️⚠️ **A stray absolute path was found APPENDED to a comment line in `src/MidiController.h`, and it had been COMMITTED (fixed 2026-12-08); the same corruption hit a newly written file in the same session. Grep a file you just wrote for `tobyd` before you trust a compile error.** Serial commands: `i` `s` `d` `c` `l` `e` `+` `-` at 115200 baud, and `l` toggles the button event log. KiCad projects are in `kosmo 16 channel sequencer/hardware/`. **Bring-up test sketches live in `kosmo 16 channel sequencer/tests/`** — `row_board_rainbow_test/` drives the LED side, `row_board_button_test/` the buttons (the rainbow sketch never touches the 74HC165s). ✅✅ **ALL TEN ROW BOARDS BUILT AND FITTED, `CHIPS = 10`** (2026-11-22) — `row1`–`row10`, D1–D16 each, Teensy DIN=11 CLK=13 LOAD=10, frame 20 bytes, `target mask=0x3FF`. ✅ **Fin count SETTLED AT TEN** (the old "fifteen more / sixteen" reading was wrong). ✅ Tests `o` `c` `r` `e` `a` pass at ten fins — but ⚠️ that is **five of the nine commands and a first-seconds snapshot**, not a validated panel: `g` `h` `y` `q` were not run, so the `h`-off/`g`-once **stability hold** is missing, and the 2026-11-10 six-fin "stable 60 s" standard is **too short** — use **10+ minutes, in `a`, with `h` off**, watching supply current. 🔑🔑 **`U1` PIN 19 (`V+`) IS THE DOMINANT FAULT MODE: 4 FOR 4 — 4 of this rig's 7 faults, on 4 of the 10 boards.** All 7 faults have been solder joints, never a design fault. Root cause is the build method: `U1` is an SMD package hand-wired to a through-hole footprint, so every leg is a wire under strain and pin 19 carries the only current that matters. ⚠️⚠️ **PIN 19 HAS NO SINGLE SIGNATURE — it has presented FOUR ways that share nothing an observer would group:** (1) register corruption / repeating POR, `row9` 2026-10-19; (2) dead-dark, the sixth fin 2026-11-10; (3) 🔑 **uniformly DIM but otherwise perfect**, 2026-11-22 — because `RSET`/`R17` is connected between `V+` and `ISET`, so a resistive `V+` **lowers the peak segment current** as well as starving driver headroom; (4) 🔑 **intermittent instability that corrupted and misaligned the data for ALL TEN**, 2026-11-22, because that board sat in **slot 1** and the cascade is one continuous shift register. 🔑 **A fin's POSITION sets the blast radius of its pin 19 joint — slot 1 garbles the whole panel, slot 10 only itself. So a panel-wide symptom should send you to SLOT 1 FIRST**, even though it feels like a shared-resource fault (rail, `U33`, PSU). ⚠️ **The remaining six boards are UNTESTED, NOT GOOD** — but blanket reflowing risks the neighbours: **pin 18 is `ISET`, and disturbing it also reads as DIM** (the fault you just fixed, same face), and **pin 20 is `SEG_C`** (one column pair, `D5`+`D6`). ✅ **So validate any pin-19 work with `e` then `a` on that fin** — `e` clears all eight `SEG` and all six `DIG` lines; *"it lights"* under `o` hides both. ❓ Whether to rework, reinforce or monitor the other six is the human's call, **not decided**. 🔑 **Only a millivolt drop across the joint, at the LEG, under load has ever found pin 19 reliably** — it was **falsely cleared twice** on upstream readings, and ⚠️ **an unloaded 5 V reading and a rail that dies at 1.8 A are indistinguishable on a DMM.** ⚠️⚠️ **A mechanical stimulus NEVER localises:** pressing a leg, or angling a 400 mm fin, strains every joint on the board and changes connector pressure at once — that error sent a repair to pin 12 when pin 19 was bad (2026-11-10) and read "bad socket" for a loose pin 19 (2026-11-22). **Use a slot swap, or meter the drop.** 🔑 **Currents:** all-white on ten fins **~1.8 A** (`R17` 33 kΩ ⇒ ~22.5 mA/SEG ⇒ 180 mA/board ⇒ ×10), ~0.96 A at the default `0x08`, whole module worst case ~3.0 A. The rail is its **own 4 A PSU, independent of USB**, so ~2.2× margin — **the PSU rating is not the question, the volts at pin 19 under the 180 mA DIG pulses are.** 🔑 **`DISPTEST` ignores the intensity register**, so a runaway drags the rail to 1.8 A even at `0x08`. 🔑 **Below POR the MAX7219 dumps its WHOLE register file to defaults — `SHUTDOWN`=0 (DARK), `SCANLIMIT`=0x00 (DIG0 only, reads as tinted)**, so sag alone explains dark and partial fins. ⚠️⚠️ **Do NOT leave `h` (auto config re-send) on — it MASKS exactly this** (invariant 7); valid only to confirm the fault is register *retention*. **A dark panel? Press `i` FIRST** — it prints `mode`, `intensity`, `target mask`, `spi`, `autoConfig` and proves the Teensy is alive. Three free candidates: `intensity=0x0` (⚠️ `g` does **not** undo it — `writeConfig()` re-sends the *stored* value, so only `+` or a reset does; ✅ **`-` clamped at `0x01` on 2026-11-22**, but an older binary still bottoms out at `0x00` ≈ 1/192 duty and looks dead); `mode=x` (press `r`); and **power-on shutdown on all ten** — `initChip()` runs **once**, 200 ms after boot, so fins re-powered without a Teensy reset stay asleep for ever, invisibly, and `g` clears it. 🔑 **Read the supply CURRENT, not the voltage** — the only thing that splits *powered but asleep* from *not powered*; it is dark-fin Step 1 and has been skipped on every fault this rig has had. **Free indicator:** `PIN_CLK` is **13, the Teensy's on-board LED** — flickering means frames are going out. ⚠️⚠️ **FINS MUST FILL SLOTS CONTIGUOUSLY FROM SLOT 1 — an empty slot has no `DOUT`, so everything behind it is never addressed and the panel goes dark**, mimicking a fault. ✅ A full-length frame to a shorter rig still works (the far word shifts out the end), but `o`/`i` will name ten rows — set `CHIPS` to the real count for a readable log. ⚠️ **"It tested OK individually" does NOT clear a board's `DOUT` (pin 24)** — a lone board latches slot 0's word and never uses `DOUT` at all. 🔑 **The cascade is in COPPER on the main board — there are no crossover cables**: slot *n* pad 6 (`/MAX_DOUT`) → slot *n+1* pad 5 (`/MAX_DIN`), pads 5 and 6 directly opposite. (A straight pin-for-pin ribbon does **not** cascade — it parallels the DIN pins and ties two DOUT outputs together. Stale "cables to swap" advice produced two rounds of unusable diagnosis; ignore any that survives.) ⚠️ **The handling test is owed on EVERY fin and is overdue** — pin 19 is now *demonstrably* flex-sensitive, and **two positions have gone from dark to lit with no repair at all** (`row8` 2026-11-17; position 9 2026-11-22, whose fault the swap test localised to the POSITION and which then vanished undiagnosed). ❓ Both are plausibly pin 19 intermittents — **inference, not established.** ⚠️ Buttons: ✅✅ **ALL 160 BUTTONS LOAD — the `/165_SH{slash}LD` fault is REPAIRED (the human, 2026-12-07, with patch wires from the main board to the 74HC165 chips of slots 5–8).** ❓ The exact main-board pads, the wire count and whether `U3`, `U4` or both got a wire were **not recorded — ask before the next repair.** ⚠️ A patch wire goes around the break, so **WHERE the net broke is still unknown** and the break can still sit in the main board under slots 5–8. 🔑 **The diagnosis that led to the fix, kept because the method is reusable:** rows 5, 6, 7, 8 never LOADED, yet their `'165`s were powered, clocked and shifting (rows 9+10 passed through them correctly) and none of their own 16 inputs ever appeared — and only **chip pin 1 (`~PL`)** controls loading. That reduced 64 dead buttons to ONE net and ONE pin per chip. ✅ Rows 1, 2, 3, 4, 9, 10 load, and `row4` loads with **NO patch wire** (the 2026-12-05 patch was removed the same day — ⚠️ **record removals, not just additions**). ⚠️⚠️ **A DMM CANNOT test `~PL`** — parked HIGH, pulsing LOW 5 µs per ~704 µs frame, so it reads ~3.3 V either way; use continuity power-off, or the logic analyser. ⚠️ The two continuity readings (main board `J5` pad 16 ↔ `row5` `U3` chip pin 1, and `J4` pad 16 ↔ `J5` pad 16) were **never taken** — the patch wire fixed the symptom first, so they stay unanswered. ✅ Netlist confirms pad 16 of every slot `J1`–`J10` carries the net, so there is no design asymmetry. ⚠️ **Exactly TWO single buttons stay dead on the whole panel: `row4` STEP 6 and `row7` STEP 9** (the human, 2026-12-07). ⚠️ The `row7` STEP 9 **retraction was WRONG** — `row7` loads now and STEP 9 is still dead, so it is a genuine button fault. ⚠️ `row4` STEP **4** is superseded by STEP **6**, and `row4` STEP 9 now passes: ❓ mis-record or recovery, **not established**. `U3` pin 6 stays **1 for 1** (`row7` only). ❓ The chip pin for `row4` STEP 6 is not identified — read it from the `.kicad_pcb`, never from a pin table. `row3` is an **LED** fault with proven-good buttons. 🔑🔑 **The button sketch lights an LED only while that LED's OWN button is held, so the two sides are CONFOUNDED: only a serial `DOWN` line proves a button, and a dead button leaves its LED UNTESTED, not good.** 🔑 **Press and HOLD, then read `s`** — a held button appears in the static `raw=0x....` dump with no capture window, and holding control+suspect together puts both in one reading; three `serial_monitor_start` captures came back EMPTY because the 300 s session expired, and ⚠️⚠️ **an expired window is indistinguishable from a dead button**, so **every negative needs a control press in the SAME reading**. 🔑 The 16 LEDs share 8 anode `SEG` lines in PAIRS (`D1`+`D2`=`SEG_A` … `D5`+`D6`=`SEG_C` … `D13`+`D14`=`SEG_G`, `D15`+`D16`=`SEG_DP`; odd LEDs take `DIG_0/1/2`, even `DIG_3/4/5`), so **any pair-shaped symptom is LED-side** — buttons have no pair structure. ⚠️ `row4`'s `U4` "loads but never shifts" **RECOVERED WITH NO REPAIR (2026-12-06) — treat as a live intermittent**, candidates `U4` pin 2 (`CP`) and pin 15 (`~CE`). The old `row10` board's `SW1`/`SW2` fault (2026-10-15) is still open. ⚠️⚠️ **`BOARD_NAME` labels POSITIONS, not boards**, and `row8`/`row9`/`row10` each collide with a *physical* October board carrying its own repair history (`SEG_A` stub, `/DIG_2` pad 6 + pin 19, `D2` cathode bridge) — ✅ the physical boards now have numbers, so **record board→slot after every re-seat.** ⚠️ `target` is `uint16_t` so the fin ceiling is **16**; past that it fails **silently** (widen to `uint32_t`; the `static_assert`s check array lengths, not mask width), and `r`'s colour index is cosmetically clean only to 15. ⚠️ Raising `CHIPS` the moment a fin is fitted is not optional: a short frame feeds the far fins misaligned fragments of old frames rather than leaving them idle. 🔑 **Demoted but NOT excluded:** rail sag across the shared feed (1.8 A through one lead is still 1.8 A; the doc specifies **16 AWG**) and `CLK`/`LOAD` integrity on the ten-slot parallel bus off one `U33` 74AHCT125. ❓ **Never verified on any fin: the 10 µF + 100 nF decoupling at pin 19, ten sets.** 🔑 **Immunity to BOTH rail voltage and SPI clock rate is the positive signature of a resistive `V+`.** Full bench narrative, candidate tables and test orders: `docs/16-channel-sequencer-hardware.md` → "TEN fins" and "the rig degrades after minutes".
- **16-Channel Sequencer — clock, MIDI and the bench, 2026-12-08 (session 2).** ✅ **`src/Clock.h` is new and it is a STUB — not the CLOCK IN jack.** It makes its own pulses: `PPQN` 24, `DEFAULT_BPM` 120, period `60e6/(bpm*24)` = 20,833 µs, `MIN_BPM` 20, `MAX_BPM` 300, `MAX_CATCHUP` 4 pulses then it drops the backlog. 🔑 **`UI::Pulse()` owns the 16-wide fan-out — that open question is ANSWERED**, and `UI::PulseIntervalMicros()` measures the real gap for the gate lengths (guard 2,000 µs to 200,000 µs = 12 to 1,250 BPM). ✅ **It plays: notes reach a MIDI instrument, validated by the human.** Step colours: inactive = **white**, active = **yellow**, playhead = **`COL_GREEN`** (the human's choice, after red and blue). ⚠️ **Colour is the ONLY playhead control — the MAX7219 intensity register covers one whole fin of 16 steps, so no code can dim one LED**; white is 3 dies, yellow 2, green 1. ✅ The select-row LED now shows note activity: Edit blinks red/machine-colour at `BLINK_MS` 250 ms, selected holds the colour, else `NoteFlashActive()` holds it for `NOTE_FLASH_MICROS` 60 ms after each note-on, else dark — 🔑 that needs no transport state, because a muted channel and a stopped clock both send no note-ons. ✅ **Note entry works by design but is UNTESTED:** hold a step button and play a key, and the step takes up to 4 notes (`Machine::OnNoteEntry`), velocity writes `Step.Volume`, `State` goes true. ✅ **Edit mode IS required** — the manual puts "Change notes via external midi keyboard" under "Changing the sequence", which opens "Changes are only possible while the channel is in edit mode". ❓ The gesture captures **no LENGTH** and does **not** filter on `MidiInChannel` — **neither is decided.** New serial commands: `p` play/stop, `u` pause, `x` reset, `[` `]` tempo ∓5, `k` MIDI clock out, `m` raw MIDI IN monitor, `9` bench pattern, `8` bench chord pattern (the human's, 4 chords at steps 1, 6, 10, 14). Compiles at FLASH **38,776** / RAM1 variables **72,256**.
- ⚠️⚠️ **MIDI IN RECEIVES NOTHING — BLOCKED, and it is the human's to debug another day (their call 2026-12-08).** `PollDin()` parses Serial2 with running status and treats note-on velocity 0 as note-off. ✅ The port is RIGHT: the netlist gives Teensy pin **7** = `/MIDI_IN_POST_OPTO` = Serial2 RX2, from `U11` pin 6 + `R20`. ⚠️ **A working MIDI OUT proves NOTHING about the input** — OUT is pin 8 through `U12`, with no opto. 🔑 **Prime suspect: the header silk order differs between the three headers.** MIDI IN reads `D4, D5`. Both OUTs read `GND, D5, D4`. A socket wired by copying an OUT reverse-biases the 6N138 LED, which gives exactly this silence with no damage, because `D17` clamps it. Parts: `U11` 6N138, `R19` 220 Ω, `D17`, `R21` 10 K, `R20` 1 K, and `J13` is a **2-pin header by design** (socket pin 2, the shield, stays open). Diagnostic ladder on `m`: nothing = hardware; `FE` every ~300 ms with no key = the whole chain works and the fault is the gesture; a flood of `00` = line stuck LOW; `9n nn vv` = port and parser good. ⚠️ `SendToMaxChain()` and `SendToMaxChainPerChip()` hold **`noInterrupts()` across a whole 20-byte shift**, and one DIN byte is 320 µs at 31250 baud — ❓ **the interrupt-off window is NOT measured, so this link to the silence is NOT established.**
- ⚠️⚠️⚠️ **THE SLOT 3 STEP-ROW GLITCH, and the WRONG conclusion I nearly committed.** Symptom: at 120 BPM with one channel selected and 16 steps lit white, the odd LEDs of the **first step row** flood with the playhead colour for one step, then self-heal. The first step row is `_ledFb[2]` = **the fin in SLOT 3** — and ⚠️ `row3` is already on record as "an LED fault with proven-good buttons". 🔑🔑 **A THREE-COLOUR TEST PRODUCED A FALSE 🔑 FINDING.** White is R+G+B, so a playhead keeps whatever plane it shares with white and never writes it: red writes green+blue, blue writes red+green, green writes red+blue. Red failed, blue failed, **green looked CLEAN — so I concluded "the green plane (DIG_1 odd / DIG_4 even) is the trigger". THEN GREEN FAILED TOO, after a longer watch.** ⚠️⚠️ **ALL THREE COLOURS FAIL. THE COLOUR IS NOT THE TRIGGER.** This repeated a twice-documented error of this rig: **a first-seconds snapshot is not a pass, and the 60-second standard is too short — watch 10+ MINUTES before you call any LED test a pass.** ✅ **What the work DID exclude:** the LED current (identical at every intensity from `0x01` up), the shared `CLK`/`LOAD` bus **and** the all-white load (a second lit step row carries both and stays clean), and the slot 3 **shift path** (data for slots 4–10 travels THROUGH slot 3's shift register and those rows are correct, so only slot 3's own LATCH takes a wrong value) — 🔑 which makes a starved `V+` **less likely than usual on this rig**, because a chip below headroom corrupts what it shifts onward as well. ⚠️ Pin 19 is **not excluded**; only a millivolt reading at the leg under load excludes it. 🔑🔑 **The standing candidate, read from the row-board `.kicad_pcb` footprint `U1`: pad 10 = `/DIG_5`, pad 11 = `/DIG_1`, pad 12 = `/MAX_LOAD`, pad 13 = `/MAX_CLK`, pad 14 = `/SEG_A` — so `/MAX_LOAD` SITS BETWEEN A DATA LINE AND THE CLOCK.** `/MAX_LOAD` is the pulse that copies the shift register into a display register, so a bridge or leakage from pad 12 to either neighbour makes the chip copy a word belonging to a fin further down the chain — and those fins were dark, holding `0x00`, which is the pattern seen. 🔑 Leakage to pad 13 explains an intermittent fault with **no colour preference**, because the clock pulses in every frame. ❓ **Inference from pad positions and symptom shape. NOT measured.** ⚠️ A repair at pin 12 is already on this rig's record (the 2026-11-10 work sent a repair to pin 12 when pin 19 was bad), so a leftover bridge is a candidate. **Next: power off, meter continuity pad 11↔pad 12 and pad 12↔pad 13 on the slot 3 board, then inspect those three pads under magnification.**
- ⚠️⚠️ **THE FINS ARE SOLDERED TO THE FRONT PANEL — A SLOT SWAP IS IMPOSSIBLE (the human, 2026-12-08).** Every "use a slot swap, or meter the drop" instruction in these docs now has **one** branch: **meter.** Update any advice that still offers the swap.
- ⚠️ **A SECOND, SEPARATE FAULT — slot 1 has no red.** The channel **select** row shows **green** where the firmware asks for **yellow** (`SequencerMachine::MACHINE_COLOUR` = `COL_YELLOW`, verified in source). Yellow is red+green, so the **red plane does not light** on that row. The select row is `_ledFb[0]` = **slot 1**, because `SendToMaxChainPerChip()` sends index 9 first and index 0 last. Red works on the step row, so red is not broken everywhere. **The test, NOT RUN:** press each of the 16 select buttons one at a time and record yellow vs green — odd-numbered buttons are D16, D14, D12 … and take red from `DIG_5`; even-numbered are D15, D13, D11 … and take red from `DIG_2`. Every other one green = one dead `DIG` line. All 16 green = both red lines out. Only one green = one LED's red die or one joint.

## Git Repositories

Each module has its own git repo. For the Case 1 modules the `.git` sits inside the firmware directory; the 16-Channel Sequencer's is at the **module root** and tracks `hardware/` (the KiCad projects) and `tests/` as well as `firmware/`.

⚠️ **All of these paths are listed in the workspace `.gitignore`** under "Sub-module git repos (managed independently)" — that is a nested-repo marker, not an exclusion. Do not remove those lines to "start tracking" a module; commit inside the module's own repo instead.

| Module | Path (.git location) | Remote |
|--------|---------------------|--------|
| Song Manager | `kosmo song manager/teensy4-1/song-manager-v2/song-manager-v2/` | `tobydiamonds/kosmo.teensy41.song-manager` (branch: main) |
| Drum Sequencer | `kosmo drum sequencer/uno/kosmo-5ch-drum-sequencer/` | `tobydiamonds/kosmo-5-channel-drum-sequencer` (branch: master) |
| Sampler | `kosmo 5 channel sampler/uno/kosmo-5ch-sampler/` | `tobydiamonds/kosmo.uno.5-channel-sampler` (branch: master) |
| Tempo | `kosmo tempo/kosmo tempo firmware/kosmo-tempo/` | `tobydiamonds/kosmo.uno.tempo` (branch: master) |
| 16-Channel Sequencer | `kosmo 16 channel sequencer/` | `tobydiamonds/kosmo-16-channel-midi-sequencer` (branch: master) |
| Bohm Simulator | `C:\Users\tobyd\kosmo-bohm-sim\` (**outside this workspace**) | `tobydiamonds/kosmo-bohm-sim` (branch: master, private) |
| Bohm Teardown | `bohm-re-work/` | `tobydiamonds/bohm-teardown` (branch: master, **private**) |

The Bohm Simulator lives **outside OneDrive on purpose**: it is a web project, and `node_modules` plus a running dev server in a synced folder invites the file-locking problems described at the top of this file. Its functional doc stays here in `docs/`; only the code moved.

Required libraries: Wire (I2C), SD (SD card on Teensy), standard Arduino libraries.

## Architecture

### Master-Slave I2C Model

The Teensy 4.1 Song Manager is the master. It stores songs on SD card, sequences parts, and sends instructions/data to slave devices over I2C. Slaves (Drum Sequencer, Tempo, Sampler) receive chunked data (max 30 bytes per transmission) and execute playback.

### Key Source Files (Song Manager v2)

| File | Purpose |
|------|---------|
| `song-manager-v2.ino` | Main loop, clock handling, mode switching |
| `Models.h` | Data structures: Song, Part, DrumSequencerPart, SamplerPart, ClockPart, AutomationSequence |
| `Common.h` | Shared constants, Instruction enum, InstructionQueue, string parsing utilities |
| `Channel.h` | Part sequencing logic (playback, chaining, repeats, page tracking) |
| `UI.h` | Button matrix (74HC165), LED output (74HC595), analog MUX scanning |
| `KosmoMasterI2CService.h` | Chunked I2C communication with trace IDs and retry logic |
| `SongRepository.h` | Song serialization to/from SD card (`song_[index].dat`) |
| `SerialCLI.h` | UART command interface for debugging and song management |
| `AutomationController.h` | Time-based parameter automation |

### Important Constants (Common.h)

- `DRUM_CHANNELS = 5` — drum sequencer channels
- `PARTS = 16` — parts per song
- `MAX_SONGS = 99`
- `I2C_CHUNK_MAX = 30` — bytes per I2C transmission
- `I2C_RETRY_LIMIT = 10`
- Clock: 24 PPQN, RISING edge on pin 12

### Song File Format

Text-based, stored on SD card. Syntax reference in `SongProgrammer commands.txt`. Example:
```
0=2 0 2                     # Part 0: pages=2, repeats=0, chainTo=2
0:tempo=120                 # BPM
0:seq:0=1000100010001000    # Drum pattern (binary)
0:seq:0.div=6               # Clock divider
0:sampler:0.mix=510         # Sampler channel mix level
```

### Data Flow

1. Song loaded from SD → master parses into Song/Part structs
2. Master sends part data to slaves via chunked I2C (acknowledged with trace IDs)
3. External clock pulses trigger step advancement on master
4. Master distributes current state to slaves; slaves output triggers/audio
5. Parts chain automatically based on page count and chain-to settings

### Slave Firmware Pattern

Each slave uses `KosmoSlaveI2CService` (or `I2CSlave`) to receive instructions. They maintain local state (patterns, parameters) and execute independently once configured by the master.

## System Layout

```
                    ┌────────────────────────────────────────────────────────┐
                    │                  GENERAL BUS                            │
                    │  • 5V power distribution (40A PSU)                     │
                    │  • I2C level shifters (3.3V ↔ 5V)                     │
                    │  • Pull-ups on both 3.3V side and 5V side              │
                    │                                                        │
                    │   [3.3V I2C side]            [5V I2C side]             │
                    │        │                     │        │        │       │
                    └────────┼─────────────────────┼────────┼────────┼───────┘
                             │                     │        │        │
                        I2C 3.3V              I2C+5V   I2C+5V   I2C+5V
                             │                     │        │        │
                    ┌────────┴───────┐   ┌─────────┴┐ ┌─────┴─────┐ ┌┴─────────┐
                    │  SONG MANAGER  │   │  TEMPO   │ │   DRUM    │ │ SAMPLER  │
                    │ (I2C master)   │   │  addr: 8 │ │ SEQUENCER │ │ addr: 10 │
                    │ Teensy 4.1     │   │          │ │  addr: 9  │ │          │
                    │ Clock IN pin12 │   │          │ │           │ │          │
                    └────────┬───────┘   └────┬─────┘ └─────┬─────┘ └──────────┘
                             │                │             │
                             │           Clock OUT      Clock IN
                             │           (patch cable)  (patch cable)
                             │                │             │
                             │                └──────┬──────┘
                             │                       │
                             └───── Clock IN ────────┘
                                   (patch cable)
```

**The diagram above is Case 1 only.** Case 2 (16-Channel MIDI Sequencer + 3 synths) hangs off the Song Manager over a **serial link + ground**, not over I2C — the inter-case run would exceed I2C's capacitance budget, and 50 Hz ground offset would eat its ~1.1 V of single-ended margin. ⚠️ Case 1 has no serial hardware fitted yet, and the protocol is unspecified. Case 2's main board uses **Teensy pins 16/17**, which are Wire1 *and* Serial4, so the same pair serves either protocol. See `docs/inter-case-interconnect.md`.

- **Song Manager** (Teensy 4.1, 3.3V logic): I2C master. Connects to General Bus via 3.3V side of level shifters. **Serial4 (pins 16/17) is free** for the inter-case link.
- **General Bus**: Distributes 5V power and I2C (5V side) to all slave modules. Level shifters bridge Teensy 3.3V ↔ slave 5V I2C.
- **Tempo Module**: Generates clock. Clock output patched via front panel cable to Song Manager and Drum Sequencer clock inputs.
- **Drum Sequencer**: Receives clock from Tempo via patch cable. Advances steps on clock pulses.
- **Sampler**: Audio playback only — no clock input, triggered by I2C commands.

## Hardware

- Shift registers: 74HC595 (output/LEDs), 74HC165 (input/buttons)
- Analog multiplexers for pot/fader scanning
- Serial: 115200 baud for debugging
- Song Manager v1 is deprecated; v2 is active development
- I2C addresses: Tempo=8, Drum Sequencer=9, Sampler=10
- I2C pins: Teensy 4.1 (18/19), Mega (20/21), Uno (A4/A5)
- Teensy 4.1 has 8MB PSRAM mounted; large structs (Song, Channel[], AutomationController) use `EXTMEM`

### Song Manager Internal Board Layout

The Song Manager module contains several interconnected PCBs (see `screenshots/song-manager-back.png`):

- **Teensy Board** (top-right): Main controller. Connects to all other boards.
- **Sub Board**: 3×16-channel analog multiplexers for reading pot values from channel boards.
- **Ops Board** (top): 7-segment display (song number), song up/down buttons (blue), load/cancel button (green), programming button, clock in jack. Contains 1× 74HC165 for reading 4 buttons.
- **Bus Board 1** (middle-right): Connects channel boards 1-8. Contains 1× 74HC165 for 8 part buttons.
- **Bus Board 2** (bottom-right): Connects channel boards 9-16. Contains 1× 74HC165 for 8 part buttons.
- **Channel Boards 1-16** (left side): Each has 1 trigger button (black), 4 page LEDs (yellow), page/repeats/chain-to pots (3 pots), 2× 7-segment displays (repeats + chain-to).

**74HC165 daisy-chain order** (data flows toward Teensy):
```
Bus Board 2 (QH pin 9) → Bus Board 1 (SER pin 10) → Ops Board (SER pin 10) → Teensy pin 7
```
All three share: SH/LD → Teensy pin 5, CLK → Teensy pin 6, CLK INH → Teensy pin 8.

Code reads: byte 1 = ops board, byte 2 = parts 0-7, byte 3 = parts 8-15.

### Front Panel Layout

**Song Manager** (Teensy 4.1): 2-digit 7-segment display (song number) at top. Row of 16 part buttons with LEDs (8 blue + 8 green/yellow, arranged in two groups). Below: 8 rows of controls, each row has a yellow LED column (status), a pot/knob, and a 2-digit red 7-segment display showing parameter values. Programming and performance controls.

**Drum Sequencer** (Arduino Mega): 16×5 LED grid (red, step indicators for 5 channels × 16 steps per page). Right side: column of output jacks (5 trigger outs) with green enable LEDs. Top-left: page/clock indicator LEDs. Buttons behind the step LEDs for pattern programming. 5 pots on the right for divider/last-step per channel.

**Sampler** (Raspberry Pi + Arduino Uno): 2-digit 7-segment display (bank number) at top. Two buttons (MIX mode, OUT mode — blue and green). 5 rows of: pot (mix level) + output jack. Bottom: display showing "SAMPLER". Main jack at bottom-right. Architecture: Raspberry Pi handles sample playback via USB audio device. Arduino Uno connected to Pi via USB — handles analog pot readings and I2C slave communication (addr 10). Pi does the heavy lifting; Uno is the hardware interface.

**Tempo/Clock** (standalone): 3-digit 7-segment display (BPM, e.g. "069"). Buttons: start (red), stop (red), tap tempo. Morph controls (target BPM display, enable LED). Clock output jack at top-right.

## Testing

### Serial Connections

| Device | Port | Baud | Protocol |
|--------|------|------|----------|
| Song Manager (Teensy 4.1) | COM11 | 115200 | USB Serial (Teensy) |
| Drum Sequencer (Arduino Mega) | COM10 | 115200 | USB Serial |
| Tempo (Arduino Uno) | COM3 | 115200 | USB Serial |
| Sampler (Raspberry Pi + Uno) | — | — | Uno connected to Pi via USB (/dev/ttyACM0) |

### I2C Addresses

| Device | Address | Role |
|--------|---------|------|
| Tempo | 8 | Slave |
| Drum Sequencer | 9 | Slave |
| Sampler | 10 | Slave |

### System Test Procedure

Before running any system-wide tests, always start with the I2C connectivity check:

1. **Run I2C scan**: Send `scan` to Song Manager (COM11). Expected: addresses 8, 9, 10 found.
2. **If scan fails (0 devices found)**:
   - Restart the Drum Sequencer: upload or reset via COM10 (or press reset button on Mega)
   - Restart Tempo: upload or reset via COM3 (or press reset button on Uno)
   - Sampler Uno: flash via Pi (see Raspberry Pi section below)
   - Wait 2 seconds, then re-run `scan`
3. **If scan still fails after restart**: Check power to General Bus, level shifter connections, and I2C pull-ups on both 3.3V and 5V sides.
4. **Once I2C passes**: Proceed with remaining tests (serial CLI, playback, etc.)

### Restarting a Slave via Serial

To reset an Arduino (Mega/Uno) without re-uploading, open and close the serial port at 1200 baud — this triggers the bootloader reset on most boards. Alternatively, use `serial_send` with a reset command if the firmware supports it, or physically press the reset button.

### Verbose Logging Mode

All modules support `verbose on` / `verbose off` serial commands for detailed test logging. Default is off (silent during playback for timing accuracy).

| Module | Commands | Log Format |
|--------|----------|------------|
| Song Manager | `verbose on`, `verbose off` | `[SM] TX:<addr> 0x<instr> part:<n> ok`, `[SM] BEAT part:<n>`, `[SM] CHAIN:<from>-><to>` |
| Drum Sequencer | `verbose on`, `verbose off`, `status` | `S:<step> P:<page> T:<ch0-ch4>`, `I2C:0x<byte> sz:<n>`, `PARTS_RX`, `PART:<n>` |
| Tempo | `verbose on`, `verbose off`, `status` | `BEAT:<step>`, `BPM:<value>`, `STATE:PLAYING/STOPPED/PAUSED`, `I2C:0x<byte> sz:<n>` |

### DTR-Reset Limitation (Mega/Uno)

Opening a serial port to COM10 (Mega) or COM3 (Uno) triggers a DTR hardware reset, rebooting the board. This means:
- Each `serial_send_and_receive` call resets the board — any runtime state (including `verbose on`) is lost.
- **Song Manager (COM11)** does NOT have this issue — Teensy USB serial ignores DTR.
- **Workaround for Tempo (Uno)**: Use `serial_send_batch` with 2+ empty messages at 1000ms delay before the actual command (absorbs boot time).
- **Workaround for Drum Sequencer (Mega)**: The Mega bootloader (~2s) consumes serial input; batch send with delays doesn't reliably work. Use Arduino IDE Serial Monitor (which keeps the port open) for interactive testing, or verify via Song Manager's verbose I2C logs.

### Raspberry Pi (Sampler)

The sampler module's Raspberry Pi is accessible on the local network. Credentials are in `.credentials` (not committed to git).

| Property | Value |
|----------|-------|
| Hostname | `pi-sampler.local` (or IP from `.credentials`) |
| User | see `.credentials` |
| Password | see `.credentials` |
| SSH | `plink -ssh -batch pi@<host> -pw <password> "<command>"` |
| SCP | `pscp -pw <password> <local> pi@<host>:<remote>` |
| Sampler service | `kosmo-sampler.service` (systemd) |
| Python app | `/home/pi/kosmo-5ch-sampler/main.py` (venv at `/home/pi/kosmo-5ch-sampler/venv/`) |
| Uno serial | `/dev/ttyACM0` at 115200 baud |
| Audio device | UMC1820 USB (hw:3,0), 48kHz, blocksize 256 |

**Uploading firmware to Sampler Uno via Pi:**
```
1. Compile locally: arduino-cli compile --fqbn arduino:avr:uno <sketch>
2. Copy hex: pscp -pw <password> <build-dir>/kosmo-5ch-sampler.ino.hex pi@<host>:/tmp/
3. Stop service: sudo systemctl stop kosmo-sampler
4. Flash: avrdude -p atmega328p -c arduino -P /dev/ttyACM0 -b 115200 -U flash:w:/tmp/kosmo-5ch-sampler.ino.hex:i
5. Restart: sudo systemctl start kosmo-sampler
```

**Sampler Uno ↔ Pi serial protocol:**
The Uno sends `<address> <value>\n` messages to the Pi over USB serial:
- `0 <bank>` — bank change request (Pi acknowledges with `0 <bank>` back)
- `1-5 <bitmask>` — channel 0-4 mix+armed (bit 15: armed, bits 0-9: mix 0-1023)
- `16 <bitmask>` — sampler threshold+armed (bit 15: armed, bits 0-9: threshold)
- `32 0` — stop command

**Checking Pi logs:**
```
journalctl -u kosmo-sampler --no-pager -n 30
journalctl -u kosmo-sampler --since '1 min ago' | grep -E 'channel|Bank|mix'
```

### Test Song

Test song 99 is pre-loaded on the Teensy SD card. Load with `load 99` over serial. Full test plan: `kosmo song manager/TEST_PLAN.md`. Reference values: `kosmo song manager/TEST_SONG_REFERENCE.md`.
