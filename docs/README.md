# Kosmo Modular Sequencer — Functional Documentation

This directory contains module-wise functional documentation for the Kosmo system. Each document describes **what the module does** from a user and system perspective — its modes, behaviors, inputs, outputs, and interactions with other modules.

These documents serve as the reference specification for any code changes made to the system.

**How this project is built:** the human plans, the machine executes, the human validates. See [Ways of Working](ways-of-working.md) — it also defines the status vocabulary used in the tables below.

## Project Status — 2026-10-03

The system is two cases. Case 1 is built and playing; Case 2 is in assembly.

| | Case 1 — sequencing + audio | Case 2 — MIDI sequencing + synths |
|---|---|---|
| **Status** | **Validated** — working instrument | **In progress** — assembly and firmware |
| Modules | Song Manager, Tempo/Clock, Drum Sequencer, Sampler, **1 of 3** NTS-1 multieffects fitted | 16-Channel MIDI Sequencer + 3 rack-mounted synths |
| Internal bus | I2C, level-shifted 3.3 V ↔ 5 V | Intra-case only |
| Known fault | ⚠️ **Audio hum when the multieffects module is in use** — unresolved | — |

**Case 2 right now:** front panel assembly in progress, most electrical components sourced, **PCBs ordered and arrived** (main board, row board, step-settings board). ✅ **First power-up happened 2026-10-14** — one row board is populated and its LED matrix is validated, which also closed the connector-numbering risk; see [Row board bring-up](16-channel-sequencer-hardware.md#-row-board-bring-up--validated-2026-10-14). ✅✅ **ALL TEN ROW BOARDS ARE BUILT, FITTED TO THE MAIN BOARD AND LED-TESTED** (2026-11-22, `CHIPS = 10`): tests `o` `c` `r` `e` `a` all pass, so every fin lights, in panel order, with all six `DIG` and all eight `SEG` lines good and no adjacent-LED bridge anywhere. ⚠️⚠️ **But the rig does not STAY passing — new open fault 2026-11-22:** after a few minutes of running, **most fins go all white and the rest keep animating with LEDs missing**. The sketch never sends white in that mode and never writes a control register there, so the chips are **latching words the Teensy did not send** — sticky `DISPTEST` for the white fins, a stray `SCANLIMIT`/`DECODE` for the others — and it **runs away**, because each white fin jumps from ~96 mA to ~180 mA. 🔑 **Cause identified the same day: ONE unstable fin, and it was in CHAIN POSITION 1** — the slot every other fin's data shifts through, so one bad board there corrupts all ten and explains the all-white, the partial and the all-dark states alike. ✅ **It was reflowed 2026-11-22 and now works — the pin was `U1` 19 (`V+`).** 🔑🔑 **A second fin was then found DIM, and that was PIN 19 LOOSE as well — so pin 19 is 4 FOR 4: 4 of this rig's 7 faults, on 4 of the 10 boards, a 40 % confirmed failure rate on one leg.** All 7 faults have been solder joints; none a design fault. ⚠️ **The dim fin was NOT the socket**, which the symptom (*dim in place, fully lit when angled*) had suggested: angling the fin was flexing the PCB and closing the joint — the same localisation failure as the 2026-11-10 finger test, which sent a repair to pin 12 when pin 19 was bad. 🔑 **The same defect has now produced four symptoms at four scopes** — register corruption (`row9`), dead-dark (the sixth fin), **dim but otherwise perfect** (because `RSET` is referenced to `V+`, so a resistive `V+` lowers the peak segment current as well as starving driver headroom), and **corrupting all ten** when the bad board sat in **slot 1**, through which every fin's data shifts. ⚠️⚠️ **Expect no single signature; a panel-wide symptom should send you to slot 1 first.** 🔑 The other six boards share one build method and are **untested, not good** — but ⚠️ blanket reflowing risks pin 18 (`ISET`, whose damage also reads as *dim*) and pin 20 (`SEG_C`), so **validate any pin-19 work with `e` then `a`**, never with "it lights". ❓ Whether to rework, reinforce or monitor the remaining six is **the human's call, not decided**. ⚠️ Still owed: both repairs validated, the **handling test** (pin 19 is now demonstrably flex-sensitive), a **10+ minute** soak in `a` with `h` off, and the nine-fin soak re-run — it is **confounded**. ⚠️ Rail sag on a resistive `V+` and `CLK`/`LOAD` integrity are **demoted, not excluded** — 1.8 A through one lead is still 1.8 A. ✅ The physical boards now have numbers, so repair history can follow boards rather than slots. See [the rig degrades after minutes](16-channel-sequencer-hardware.md#-open--the-rig-degrades-after-minutes-most-fins-go-all-white-the-rest-lose-leds-2026-11-22) and [the finding](16-channel-sequencer-hardware.md#-found--one-unstable-fin-and-it-was-sitting-in-chain-position-1-2026-11-22). ✅ **The fin count is now settled at ten** by the build itself, closing an open item that had run between three docs. See [TEN fins](16-channel-sequencer-hardware.md#-ten-fins--all-ten-built-and-fitted-five-tests-pass--2026-11-22). ⚠️ **Five of the nine sketch commands, not nine** — `g` `h` `y` `q` were not run at ten fins, and the one that matters is the `h`-off/`g`-once **60 s hold**, the only test that catches a chip quietly losing its registers. ⚠️ **The handling test is still owed on every fin** (flex it, re-seat it, re-run `a`), and it is now overdue: **two positions have gone from dark to lit with no repair made to them** — `row8` on 2026-11-17 and position 9 on 2026-11-22, whose fault [the swap test](16-channel-sequencer-hardware.md#-the-dark-fin-is-a-position-not-a-board--swap-test-2026-11-17) localised to the position rather than a board and which then **disappeared undiagnosed**. Nearly every fin so far took a solder fault to find, and ⚠️ **no fin's buttons are validated beyond two rows** — the LED sketch never touches the 74HC165s. ⚠️ **Module firmware is started:** `UI` owns the panel and all of the panel logic, one machine per channel, and **there is no shell class** (2026-12-08). ✅ All 160 buttons load after the `/165_SH{slash}LD` repair of 2026-12-07, and only `row4` STEP 6 and `row7` STEP 9 stay dead. Steps 2 to 6 of the user manual ran on the panel on 2026-12-07, but the 2026-12-08 restructure rewrote that path, so **validation is owed again**. Bring-up test sketches live in `kosmo 16 channel sequencer/tests/`.

**Inter-case link — decided:** asynchronous **serial plus ground**, Song Manager (Teensy 4.1) → 16-Channel Sequencer (Teensy 4.1). Case 2's main board was designed for it; **Case 1 has not been fitted with it yet**. The protocol itself is not specified. ✅ **Case 2's clock comes from Case 1 through an opto-isolated link** (2026-10-06) — a 6N138 on a hand-wired board, tapped from Case 1's clock splitter, so it adds no second chassis bond. A patch cable between the cases stays prohibited. See [Inter-Case Interconnect](inter-case-interconnect.md).

**No further modules are planned** in the near future. The two-case split is the system as it stands.

## Module Index

| Module | Controller | Case | Role | Status |
|--------|-----------|------|------|--------|
| [Song Manager](song-manager.md) | Teensy 4.1 | 1 | I2C master | Validated |
| [Drum Sequencer](drum-sequencer.md) | Arduino Mega | 1 | Slave (addr 9) | Validated |
| [Tempo/Clock](tempo.md) | Arduino Uno | 1 | Slave (addr 8) | Validated |
| [5-Channel Sampler](sampler.md) | Raspberry Pi + Arduino Uno | 1 | Slave (addr 10) | Validated |
| NTS-1 Multieffects | Arduino Nano | 1 | Slave | 1 of 3 fitted and playing; ⚠️ implicated in the hum |
| [16-Channel MIDI Sequencer](16-channel-sequencer.md) | Teensy 4.1 | 2 | Serial link from master | Spec settled; hardware in assembly; **firmware begun.** `class UI` reads the 160 buttons and sets the 160 LEDs. `UI` owns every button handler, the selection, the mode, the mute state and the two control-row LEDs, and it calls the machine of the selected channel directly — **there is no shell class** (2026-12-08). `PanelTypes`, `MidiController`, `Step`, `Channel`, `ChannelHelper`, `Machine` and `SequencerMachine` exist. It compiles. ⚠️ Steps 2 to 6 of the manual ran on the panel on 2026-12-07, before the restructure, so **validation is owed again**. ⚠️ The [user manual](16-channel-sequencer-user-manual.md) is the source of truth |
| [Bohm Simulator](bohm-simulator.md) | PC (Windows) | - | Development tool for the planned Bohm-derived Kosmo instrument | **Planned** - scaffolding executed, nothing validated |

## Hardware / Infrastructure

| Topic | Status |
|-------|--------|
| [Power Distribution](power-distribution.md) — mains inlet, fusing, switch wiring, 5 V rail | Validated for Case 1; Case 2 PSU not chosen |
| [Inter-Case Interconnect](inter-case-interconnect.md) — two-case split, isolation rules, why the link is not raw I2C | Medium decided (serial + ground); **protocol unspecified, Case 1 not fitted**. Clock comes **from Case 1 through a 6N138 opto** (2026-10-06) |
| [16-Channel Sequencer Hardware](16-channel-sequencer-hardware.md) — board slicing, fin row boards, merged master+bus board, chip allocation | ⚠️🔶 **BLOCKED 2026-11-22 — the panel degrades after minutes of running: most fins go ALL WHITE, the rest lose LEDs.** Chips are latching control words the Teensy never sent (sticky `DISPTEST`; stray `SCANLIMIT`/`DECODE`), and it runs away on current. Firmware and the `CHIPS = 10` change are **cleared by code reading**; cause is on the wire or in the chips, ❓ not measured. Four free keystrokes first — `-` (does a white fin dim? `DISPTEST` ignores intensity), `g`, `q`, then time it twice and note **which fin goes white first**. ⚠️ Do **not** leave `h` on: it masks exactly this. 🔑 The 2026-11-10 six-fin "stable 60 s" standard is **too short to have caught this**, so it is not established that the fault is new at ten fins. **Everything below is the first-seconds snapshot, not a steady state:** ✅ **ALL TEN FINS BUILT, FITTED AND LED-TESTED 2026-11-22 — five tests at `CHIPS = 10`.** `o` `c` `r` `e` `a` all pass on `row1`–`row10`: `o` lit ten rows one by one in panel order (so chain order, `PANEL_ROW` 0–9 and all nine in-copper `MAX_DOUT` cascade hops are read off the hardware, including the two legs that had never carried data); `e` cleared all six `DIG` and all eight `SEG` lines on every board; `a` gave per-die coverage of all seven colours (discharging the pass owed on `row7`/`row8`); `c` swept a single dot with no adjacent-pad bridge and `PAIR_BIT` confirmed on all eight pairs; `r` is a demo and claims nothing. Frame is 20 bytes, mask `0x3FF`, ~0.96 A at `0x08` and ~1.80 A all-white at full — **bench supply, not USB.** ⚠️ **Not validated, four gaps:** `g` `h` `y` `q` were **not** run at ten fins, so the `h`-off/`g`-once **60 s register-stability hold** is missing; the **handling test** is owed on every fin and **two positions have changed state on their own**; the **buttons** are out of scope for that sketch and no fin's buttons are validated beyond two rows; the main board beyond the fin bus and the step-settings board are still unpowered. The 2026-11-10 six-fin run remains the only one that passed all nine commands |
| [Dark Fin Diagnosis](16-channel-sequencer-dark-fin-diagnosis.md) — bench procedure for a row board that shows no light while the next board works | ✅ **No fin is dark as of 2026-11-22** — all ten light, so this is now a reference procedure, not an active investigation. The 2026-11-10 fault was `U1` pin 19 `V+`, a bad solder joint, **Validated**. ⚠️ **The last dark position was never diagnosed:** position 9 was dark on 2026-11-17, the swap test proved it was the **position** and not either board, and it then **disappeared when the rig was extended and re-seated** — no repair, no meter step, ❓ cause unknown, and the **second** position on this rig to start working on its own. ⚠️ **The doc's own 2026-11-08 conclusion (`LOAD`, pin 12) was wrong** and is kept, marked, because an inference cancelled a written check — pin 19 is now 2 for 2 on this rig |
| [16-Channel Sequencer Machines](16-channel-sequencer-machines.md) — UI/machine split, input ownership, gesture rules, per-machine input semantics | ✅ **Ratified** 2026-10-05, reconciled to the manual 2026-10-06. Five machines; drone and drum specified, arpeggio and chord partial |
| [16-Channel Sequencer User Manual](16-channel-sequencer-user-manual.md) — how the module behaves from the player's side | ⚠️ **Source of truth** as of 2026-10-05, **revised 2026-10-06** (+5 V clock level, edit mode = recording, play-mode activity LED, live recording, divider `64`). The specs above are aligned to it |

## Research / Proposed Features

| Topic | Module | Status |
|-------|--------|--------|
| [Audio tempo detection](tempo-audio-follow-research.md) — deriving the clock from live drum mics | Tempo/Clock | Research, no decision yet |

## System Overview

Case 1 is a master-slave architecture connected over I2C. The Song Manager (Teensy 4.1) is the master — it stores songs, sequences parts, and distributes instructions to slave modules. Slaves execute playback independently once configured.

Case 2 hangs off that master over a **serial link**, not over I2C. The reasons are in [Inter-Case Interconnect](inter-case-interconnect.md): bus capacitance over the inter-case run, and 50 Hz ground offset against I2C's ~1.1 V of single-ended margin.

### Signal Flow

```
External Clock (24 PPQN) ──→ Song Manager (master) ──┬─ I2C (intra-case, 3.3V↔5V shifted)
                                                     │   ┌───────────┬───────────┬──────────┐
                                                     │   ▼           ▼           ▼          ▼
                                                     │ Tempo      Drum Seq.   Sampler    NTS-1
                                                     │ (addr 8)   (addr 9)   (addr 10)   (1 of 3)
                                                     │
                                                     └─ Serial + GND ──→ 16-Channel Sequencer
                                                        (not yet fitted      (Case 2, Teensy 4.1)
                                                         on the Case 1 side)
```

⚠️ **No audio and no patch cable crosses between the cases.** The clock jacks must not be patched across either — a Kosmo patch cable bonds the two chassis through the most timing-sensitive input in the module. See the interconnect doc.

### Data Flow Summary — Case 1

1. Song loaded from SD card → master parses into Song/Part structs
2. Master sends all 16 parts to all slaves via chunked I2C (48 transmissions)
3. External clock pulses trigger step advancement on master
4. Master sends SetPartIndex/Start/Stop instructions to slaves at part boundaries
5. Slaves output triggers/audio based on their local copy of the part data

### Data Flow Summary — Case 2

The 16-Channel Sequencer **stores its own song data on its own SD card**, because a part is 32,880 B (≈ 32.9 kB) and streaming it is not viable at any bus speed here. At run time the master sends only **song index, part index and transport** across the link. The framing for that is not yet specified.

Its memory model is **three tiers** *(decided 2026-10-09, revised 2026-10-11)*: the card is touched on song load, song save **and the channel discard gesture**; PSRAM holds the song **once** (the working song, 513.8 KiB); and one 32.1 KiB part sits in on-chip RAM, which is the only thing the clock path reads. A part change is a PSRAM→RAM copy, not a disk read. **Writes to the card happen only on the master's save command** *(2026-10-09)* — with no Song Manager connected the module sits on song 1, part 0 and never writes the card, so nothing can be saved under a stale song index. ⚠️ The consequence is that standalone edits cannot be persisted at all, which matters during bring-up: Case 1's end of the link is not fitted yet.

✅ **The last-saved baseline copy was dropped 2026-10-11** — load, save and discard all act on the one working song. ❗ **This is not purely a simplification:** the discard gesture loses its in-memory source and becomes an SD read, and in the no-master state it may have **no source at all**. See [What dropping the baseline costs](16-channel-sequencer.md#-what-dropping-the-baseline-costs) and [Memory Model](16-channel-sequencer.md#memory-model--decided).

✅ **MIDI output is send-to-all** *(2026-10-11)* — every message goes to the USB host synths, MIDI OUT 1 and MIDI OUT 2 alike, so there is no per-track port field and the instrument addresses **16 destinations in total**, one per MIDI channel. ⚠️ The side effect is that the DIN bandwidth ceiling (~12 simultaneous volume envelopes) now applies to every track with no USB escape hatch.

✅ **The USB hub is bought: Goobay GB-74456** *(2026-10-11)*, 4-port with an **external 5 V 4 A PSU** — which takes the 40 A rail off the USB connectors entirely, provided the `J20` +5 V leg is left unwired. ⚠️ It is a USB 3.x consumer-shell unit with an unpublished hub IC, all three against this project's own buying criteria; enumeration, mounting and the brick's earthing are bring-up checks.

### I2C Protocol — intra-case only

- Wire speed: 100 kHz
- Chunk size: max 30 bytes per transmission
- First byte: `(instruction << 4) | (partIndex & 0x0F)`
- Second byte: chunk index (for multi-chunk data)
- Retry: up to 10 attempts per instruction, 100ms between retries
