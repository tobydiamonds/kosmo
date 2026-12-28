# 16-Channel MIDI Sequencer — Hardware Architecture

Board slicing and electrical architecture for the module specified in [16-channel-sequencer.md](16-channel-sequencer.md).

**Status — 2026-10-14: Executed; first board validated.** Schematics drawn (root sheet plus `row-board` and `step-settings-board` child sheets), **layout done, PCBs ordered and arrived** — main board, row board, step-settings board. Majority of electrical components sourced. Front panel assembly in progress.

✅ **One row board has been powered up and its LED matrix is validated** — see [Row board bring-up](#-row-board-bring-up--validated-2026-10-14). Everything else in this document still traces to a schematic, a netlist or a datasheet rather than to a bench, so read the open items as a bring-up list, not as a to-do list that layout closed.

⚠️ **Boards were ordered with open items outstanding** — including the `PWR_FLAG`/ERC item, the shared `U12.4` MIDI driver leg, and the missing reset capacitor. Check each against the arrived boards before populating; some are now wire-mod territory rather than schematic edits. ⚠️ **And one mismatch that was not known then:** all seven MAX7219 footprints are a 0.6″ DIP outline while the chips in hand are Wide SO — found 2026-10-13, see [open item #14](#open-items).

This doc was **reconciled against a `kicad-cli` netlist export on 2026-09-18**. Where the schematic and an earlier intention here differ, the schematic is now recorded as the fact and the difference is called out, so this file can be read as a description of what is drawn rather than of what was planned. Items marked ❓ are open. ⚠️ marks things that will bite if missed.

---

## Panel Geometry

All dimensions measured from `kosmo-16-channel-sequencer.svg`. These constrain every mechanical decision below.

| Measurement | Value |
|-------------|-------|
| Panel | 399.3 × 399.3 mm |
| Column pitch | 25.00 mm (16 columns) |
| Row pitch | **29.58 mm** (10 rows, constant) |
| Button hole | Ø16.1 mm |
| LED hole | Ø5.2 mm |
| LED centre above its button centre | **10.65 mm** |
| Button/LED hole edges | **Exactly tangent** (10.65 − 8.05 − 2.6 = 0.00 mm) |
| Clear band between one row's button edge and the next row's LED edge | **13.48 mm** |

⚠️ **Neither 25 mm nor 29.58 mm is a multiple of 2.54 mm.** Place buttons, LEDs and the bus-board connectors from these metric coordinates directly; do not try to snap the grid to 0.1″. Only local component footprints stay on an imperial grid.

### Why the boards are perpendicular fins

A board of depth *D* tilted θ off the panel normal projects `D · sin θ` into the panel plane. With a 13.48 mm budget and a 30 mm-deep board, **θ ≤ 26°**. A 45° board does not fit. Perpendicular it is.

*(A flat board parallel to the panel with Ø17–18 mm button clearance cutouts was considered and rejected: on a 25 × 29.58 mm grid it leaves webs only 7 mm wide horizontally, with 160 routed cutouts to pay for.)*

---

## Board Inventory

| Board | Qty | Purpose |
|-------|-----|---------|
| **Master + Bus** | 1 | **One board.** Teensy 4.1, I2C, clock/reset inputs, MIDI, level shifting, USB host header — *plus* the 10 fin connectors, daisy-chain routing and power distribution |
| **Row** | 10 | **All ten identical, including population** — 16 RGB buttons/LEDs, 1 MAX7219, 2× 74HC165 |
| **Step settings** | 1 | 12 encoders, 15 displays, flat behind the panel |
| **USB host hub** | **0 — bought** | ✅ **Settled 2026-10-11: Goobay GB-74456**, 4-port. ✅✅ **VALIDATED ON HARDWARE 2026-12-16 — it enumerates and passes MIDI.** ⚠️ **It is BUS-POWERED, not externally powered:** the hub takes its upstream +5 V from `J20` pad 1, fed by the module 4 A PSU through a 500 mA fuse. No board is fabbed. A custom ~40 × 50 mm board remains stage 2, built only if bring-up shows a reason, and **never on the master board** — see [Bought](#-bought--goobay-gb-74456-2026-10-11) and [USB Host Hub Board](#usb-host-hub-board) |

**Master and bus are one PCB — decided.** They were originally separate. Merging removes a ~17-pin interface (row-LED chain, button chain, rails, optional chain-integrity returns) and puts the MAX7219 level-shifting buffer (`U33`, 74AHCT125) at the head of the row chain with no connector between it and the fins. ✅ **`U33` is wired and verified** — see [MAX7219 level shifting](#-max7219-level-shifting). It works because the bus board is parallel to the panel: the merged board becomes the rearmost part of the module, so the Teensy's USB port and SD card end up the *most* accessible things in it rather than the least. See [Master + Bus Board](#master--bus-board).

⚠️ **Sequence the fab to protect against this.** The bus portion is passive interconnect on hard panel dimensions and will very likely be right first time; the master portion carries everything that typically needs a second attempt (MIDI opto, jack conditioning, USB host, power). Build one fin and prove the 29.58 mm connector interface **before** committing the master section, so a master-side mistake never re-fabs a ~300 mm precision board.

**Chip totals:** 16 × MAX7219 (10 row + 6 display) and 25 × 74HC165 — **20 grid button + 3 quadrature + 2 encoder switch**, arranged as **four chains on three buses** (see [Signal Chains](#signal-chains)).

⚠️ **As drawn, the 20 grid-button chips and the 2 encoder-switch chips are one 22-chip chain, not two chains sharing a bus.** The step-settings board's two chips sit at the *head* of it (their `DS` tied to GND through the connector) and feed row 10, which feeds row 9, and so on to the Teensy. That is a change from an earlier revision of this doc, which gave the switches a private `SW_DATA` return on Teensy 28; it saves a Teensy pin and a net, and it makes the read a single 176-bit pass. See ['165 allocation](#165-allocation--the-switch-chips-head-the-button-chain).

---

## Row Boards (Fins)

Ten boards, each ≈ 400 mm long × ~25–30 mm deep, mounted **perpendicular** to the panel in the clear band above each button row.

### Per board

| Item | Qty | Notes |
|------|-----|-------|
| Radial 5 mm RGB LEDs | 16 | 4-pad RGB **common-anode**, **all four pads wired**, hand-bent leads, emitting forward through the Ø5.2 mm panel holes |
| MAX7219 | 1 | Drives this row's 48 LED elements — 8 SEG × 6 DIG |
| Resistor, 4.7 kΩ | 16 | `R1`–`R16`, **discrete** (value `4K7`) — button pull-**downs** to GND |
| 74HC165 | 2 | `U3` (columns 1–8) and `U4` (columns 9–16) |
| Buttons | 16 | **Panel-mount, hand-wired** to the board |
| Connector | 1 | 20-pin (2×10) **right-angle female** to the bus board |

### LED mounting — bent leads

Standard radial 5 mm RGB LEDs with leads bent 90° by hand, rather than right-angle parts. This removes the sourcing risk entirely and has three consequences to design around.

**Orient each LED's lead group along the row (X).** All four leads then bend in the same direction into four pads 2.54 mm apart, spanning 7.62 mm — trivial against the 25 mm column pitch, and no lead has to cross another.

**The fin sits above the LED centreline, not on it.** Because the leads enter the board face, the LED body is offset from the fin plane by the length of the bent lead run. The clear band is strongly asymmetric about the LED hole:

| Direction from the LED centre | Clearance |
|-------------------------------|-----------|
| Above — toward the previous row's buttons | **8.28 mm** |
| Below — toward this row's own buttons | **0.00 mm** (hole edges are tangent) |

So the offset must go **upward**. A fin centreline **4–6 mm above the LED centreline** leaves ~5 mm to the previous row's button bodies and ~7 mm to this row's — comfortable, and it uses the only clearance that exists.

**Let the LED shoulder register against the panel.** A 5 mm LED's base flange is wider than the Ø5.2 mm hole, so the body bottoms out against the panel's inner face on its own. Size the bend so that happens, and the *panel* — not bend accuracy — sets the seating depth of all 160 LEDs uniformly. The leads absorb the slack. Without this, 160 hand-bent LEDs sitting at slightly different depths is very visible on a front panel.

⚠️ **Polarity consistency.** With every lead bent the same way, one LED fitted backwards is invisible until power-up — and with four leads, one fitted *rotated* gives a working LED with two colours swapped, which is worse because it looks like a firmware bug. Mark the **common anode** unambiguously on the silkscreen (square pad and/or a flat-side outline), and build a bending jig — **640 leads** across the module is more than enough repetitions to earn one.

### Button wiring

Buttons stay panel-mount (Ø16.1 mm holes), wired to the fin — the fin sits ~15 mm away, so the wires are short. **Chain the commons:** one ground wire daisy-chained through all 16 buttons plus 16 signal wires is **17 joints per board instead of 32**, and 170 across the module instead of 320.

**Active high, pulled down on the board — as drawn.** The chained common goes to **+3V3** (`SW1.2`…`SW16.2`) and each signal wire is pulled to GND through **4.7 kΩ** (`R1`–`R16`, value `4K7`), so pressed = 1. The same scheme is used for the twelve encoder push switches on the step-settings board, so there is one polarity for every momentary contact in the module.

⚠️ **This reverses an earlier decision recorded here, and the reason for the reversal is not the one below.** The original argument for active low was that everything else in a Kosmo module — panel, jack sleeves, chassis — is already ground, so a chafed button wire touching metalwork reads as a press rather than as an undiagnosable phantom. With active high that protection is gone: a chafed wire shorting to chassis pulls the input *low*, which is the same as "not pressed", so a damaged wire presents as a dead button. **That is the better failure mode to diagnose and the worse one to notice** — a dead button in a 160-button grid can sit unnoticed for a long time. Route the button loom so it cannot chafe, and give the firmware a self-test that requires every button to have been seen at least once.

The remaining electrical argument is unchanged by the polarity flip: those 16 high-impedance wires run alongside **6 DIG lines switching up to 180 mA** at ~6.4 kHz on the same fin, so keep the resistors at **4.7 kΩ** rather than the usual 10 kΩ and rely on ordinary firmware debounce for the rest. ⚠️ Common-anode LEDs put the high current on the *long* runs — see [DIG/SEG routing](#-digseg-routing-changes-with-the-current-direction).

**Sixteen discrete `4K7` resistors per board, not two bussed arrays.** An earlier revision specified two 8-way arrays (e.g. `4608X-101-472`) to cut the part count; the schematic uses `R1`–`R16`. That is **160 resistors across the ten fins** plus **36 on the step-settings board** (`R31`–`R66`) — 52 symbols in the schematic, because the single `row-board` sheet stands for all ten boards. All one value, so it costs placements rather than BOM lines, and it leaves each pull-down free to sit next to its own '165 pin.

### LED matrix and scan limit

Every board carries the **same 4-pad RGB common-anode footprint** at all 16 positions, with **all four pads wired** — full RGB on all 160 LEDs.

⚠️ **The LEDs are common ANODE, the 7-segment displays are common CATHODE.** Two different polarities on the same MAX7219 chain, and it is not an inconsistency — the displays have no choice (BCD decode mode maps a digit's segments to SEG and its common to DIG, so the mapping cannot be inverted), whereas an LED matrix can be built either way round. Confirmed on the bench: the common leg at 3V3 with the colour legs pulled to GND lights the dies, which only happens if the common sources current.

**One constraint decides the whole matrix.** All three cathodes of a common-anode LED share that LED's anode, so the shared node goes to a **SEG** line and the three dies land on three **different DIG** lines. With 8 DIG lines that allows **2 RGB LEDs per SEG line** (6 DIG used; the 2 left over are unusable, since a third LED would need 3). Everything else follows:

| | Value |
|---|---|
| Elements per board | **48** (16 LEDs × 3 cathodes) |
| Matrix | **8 SEG × 6 DIG** |
| LEDs per SEG line | **2**, each contributing 3 DIG |
| Scan limit | **6** (register `0x05`) |
| Duty | **1/6** |

48 elements fits **one MAX7219 exactly** — its capacity is 64, so capacity was never the constraint. What the single chip costs is *scan time*: the DIG count **is** the duty cycle, because exactly one DIG line is lit at a time.

**Wiring pattern:** LEDs in pairs; one SEG line per pair, in segment-letter order (`SEG_A` → columns 1–2 … `SEG_DP` → columns 15–16). Within a pair, the odd (lower) column's three cathodes take `DIG_0`–`DIG_2` and the even (upper) column takes `DIG_3`–`DIG_5`. ⚠️ **In both halves the plane order is B, G, R** — `DIG_0` is blue, not red — because the `LED_ARGB` symbol's pins run 1 = anode, 2 = red K, 3 = green K, 4 = blue K and the schematic wires pin 4 to the lowest DIG. The multiplexed drive never leaves the board.

⚠️ **The three dies of one LED are never lit simultaneously** — they sit on three different DIG lines, and exactly one DIG is active at a time. Each die runs at 1/6 duty and a "white" LED is three time-slices, not three concurrent dies. This is the opposite of the common-cathode arrangement and it matters for the colour-mixing question below, though not for the result: at ~800 Hz refresh the eye integrates either way.

**Routing is the same work as the common-cathode version, with the roles swapped.** 6 DIG traces run the length of the fin and each SEG stub spans two adjacent columns (~25 mm) — previously 6 SEG down the fin and 8 DIG stubs. Same 6 long runs, same 8 short stubs. Place the MAX7219 near mid-span if the bus-board connector allows.

#### Brightness and why it is still one chip per board

1/6 duty is **better than the 1/8 the common-cathode arrangement would have given**, because the duty is set by the DIG count and common anode puts the smaller number there. Set the operating point with RSET rather than with a second chip:

| Option | DIG | Peak | Avg per die | Per chip | Per board |
|--------|-----|------|-------------|----------|-----------|
| Superseded R+G scheme | 4 | 20 mA | 5.0 mA | 0.50 W | 0.50 W |
| Common-cathode variant (not built) | 8 | 30 mA | 3.75 mA | 0.56 W | 0.56 W |
| RGB common anode, 1 chip | 6 | 15 mA | 2.5 mA | 0.37 W | 0.37 W |
| **RGB common anode, 1 chip — as drawn (`R17` = 33K)** | 6 | **22.5 mA** | **3.75 mA** | **0.56 W** | **0.56 W** |
| RGB, 2 chips of 8 LEDs | 3 | 15 mA | 5.0 mA | 0.37 W | 0.74 W |

At equal brightness one chip and two burn the same total — a second package only splits it. The drawn 33 kΩ operating point lands at **0.56 W, 73 % of the 0.76 W Wide SO rating** (Narrow DIP 0.87 W); the 20 kΩ row an earlier revision found would have been 0.74 W, or 97 %.

**One MAX7219 per row board, ✅ with RSET settled at 33 kΩ (2026-09-18).** `R17` on the fin and `R18`, `R25`–`R29` on the step-settings board are all 33 K in the netlist — ~22.5 mA peak, **0.56 W**, which leaves real margin under the 0.76 W Wide SO ceiling instead of sitting on it.

**What the decision cost and bought.** 20 kΩ would have been the brightest single-chip option, and the intensity register can always trim downward in firmware — but the *worst case* the copper and the fuse must survive is set by RSET alone, because a firmware bug can write `0x0F` to the intensity register at any time. So the resistor is the only lever that changes what the board has to be built to carry:

| | 20 kΩ (previously drawn) | **33 kΩ (fitted)** |
|---|---|---|
| Peak per SEG | ~30 mA | **~22.5 mA** |
| Per-chip dissipation | 0.74 W — 97 % of Wide SO rating | **0.56 W — 73 %** |
| DIG run current | 240 mA | **180 mA** |
| 5 V worst case | ~4.5 A | **~3.5 A** |
| Average per die | 5.0 mA | 3.75 mA |

The DIG figure is the one that matters beyond the rail: 180 mA rather than 240 mA gives back the trace drop that comes straight off the blue and green headroom. See [Power Budget](#5-v-rail--design-to-5-a-expect-2-a).

**Worth still doing once a fin exists:** 3.75 mA average is very likely bright enough on its own — a diffused 5 mm LED at that current reads clearly indoors — so if anything, 33 kΩ may still be more peak than needed. That is a measurement on one fin, not a decision to make on paper, and it can only move in the safe direction now.

**Against the common-cathode variant**, common anode buys the 1/6 duty rather than 1/8, and at 22.5 mA it also keeps the lower peak current — which is what the 20 kΩ operating point would have given away.

Scan rate is not a concern, and improves slightly: the MAX7219's scan rate is 500–1300 Hz (800 Hz typical) with 8 digits, and scanning only 6 raises it by ~8/6 to roughly 670–1730 Hz — far above flicker either way.

Intensity is a per-chip register, so each row can still be balanced by eye against its neighbours — a direct benefit of one chip per row.

### MAX7219 → LED wiring

The MAX7219's **SEG A–G and DP are anode drivers** (constant-current sources) and **DIG0–DIG7 are cathode drivers** (sinks, exactly one active at a time). So:

With common-anode LEDs the shared node is on the **source** side, so it goes to a SEG line and the three cathodes fan out to three DIG lines:

```
        MAX7219                   one pair of RGB LEDs
    ┌────────────┐
    │      SEGs  ├───────┬───────────────►  both common anodes
    │            │       │  ┌───┐
    │      DIG0  ├───────┼──┤RGB│ LED a ──►  R cathode
    │      DIG1  ├───────┼──┤   │       ──►  G
    │      DIG2  ├───────┼──┴───┘       ──►  B
    │      DIG3  ├───────┼──┬───┐ LED b ──►  R cathode
    │      DIG4  ├───────┼──┤RGB│       ──►  G
    │      DIG5  ├───────┴──┴───┘       ──►  B
    │            │
    │  V+ ── 5 V (pin 19), with 10 µF ∥ 100 nF at the pin
    │  GND ─ pins 4 AND 9 — both must be connected
    │  ISET ─ pin 18, RSET = 33 kΩ as drawn (`R17`) → ~22.5 mA peak
    │  DIN(1) / CLK(13) / LOAD(12) / DOUT(24) ─ daisy chain
    └────────────┘
```

Two LEDs share one SEG line; each LED takes three DIG lines. Eight pairs fill the board:

| SEG net | Columns | LEDs | Odd (lower) column | Even (upper) column |
|-----|---------|------|--------------|--------------|
| `SEG_A` | 1, 2 | `D1`, `D2` | B→`DIG_0`, G→`DIG_1`, R→`DIG_2` | B→`DIG_3`, G→`DIG_4`, R→`DIG_5` |
| `SEG_B` | 3, 4 | `D3`, `D4` | *same pattern* | |
| `SEG_C` | 5, 6 | `D5`, `D6` | *same pattern* | |
| `SEG_D` | 7, 8 | `D7`, `D8` | *same pattern* | |
| `SEG_E` | 9, 10 | `D9`, `D10` | *same pattern* | |
| `SEG_F` | 11, 12 | `D11`, `D12` | *same pattern* | |
| `SEG_G` | 13, 14 | `D13`, `D14` | *same pattern* | |
| `SEG_DP` | 15, 16 | `D15`, `D16` | *same pattern* | |

So **column *c* → pair `(c−1) >> 1`, half `(c−1) & 1`**, and the odd LED of each pair is the lower column. All eight SEG lines are used; only 6 DIG are, and **scan limit is `0x05`**.

⚠️ **The schematic names these nets by segment letter, not by bit position** — `SEG_A`…`SEG_DP` rather than the `SEG0`–`SEG7` an earlier revision of this doc asked for. That is a legitimate choice and it is self-consistent (letters ascend with column pairs), but it means **the net name does not tell you the bit** — the register bit for `SEG_A` is 6, not 0. The mapping is in the table below, and the firmware needs it from there. Nothing in the schematic records it.

⚠️ **`DIG_6` and `DIG_7` are the two unused lines** — `U1.5` and `U1.8` are correctly left unconnected. This is the mirror of the common-cathode variant, where `SEG A` and `SEG DP` went unused. All eight SEG pins are in use, so there are no spare *segment* pins — but which SEG pin serves which column pair is still free to permute for layout convenience, because the firmware side is a transpose table either way. See the bit map below.

**MAX7219 pin numbers** (verified against `MAX7219.pdf`, p.1): `DIG0`–`DIG7` = 2, 11, 6, 7, 3, 10, 5, 8. `SEG A,B,C,D,E,F,G,DP` = 14, 16, 20, 23, 21, 15, 17, 22. `V+` = 19, `ISET` = 18, `GND` = 4 **and** 9, `DIN` = 1, `LOAD` = 12, `CLK` = 13, `DOUT` = 24.

#### Net naming and the register bit map

In no-decode mode the byte written to a digit register maps to segments as **D7=DP, D6=A, D5=B, D4=C, D3=D, D2=E, D1=F, D0=G** (datasheet Table 6). The segment *letters* are electrically arbitrary here — nothing is a real 7-segment digit. With common-anode LEDs a SEG line carries a **column pair**, so the bit position selects *which pair* and the digit register selects *which die within it*:

**The as-drawn mapping, and it is not the identity.** Because the schematic assigns column pairs to SEG lines in *letter* order while the register bits run DP, A, B, C, D, E, F, G from bit 7 down to bit 0, the pair-to-bit map is `{6, 5, 4, 3, 2, 1, 0, 7}`:

| Net | Segment | Chip pin | **Bit** | Columns | Pair index |
|-----|---------|----------|-----|---------|---|
| `SEG_A` | A | 14 | **6** | 1, 2 | 0 |
| `SEG_B` | B | 16 | **5** | 3, 4 | 1 |
| `SEG_C` | C | 20 | **4** | 5, 6 | 2 |
| `SEG_D` | D | 23 | **3** | 7, 8 | 3 |
| `SEG_E` | E | 21 | **2** | 9, 10 | 4 |
| `SEG_F` | F | 15 | **1** | 11, 12 | 5 |
| `SEG_G` | G | 17 | **0** | 13, 14 | 6 |
| `SEG_DP` | DP | 22 | **7** | 15, 16 | 7 |

All eight bits are used, so nothing is stranded — but **pair index 0 is bit 6 and pair index 7 is bit 7**, so the firmware needs the lookup table below and cannot shift by the pair index. This is exactly the "any bijection works, record it once" freedom the section below describes, exercised.

The six digit registers are **colour bit-planes**, in the order the `LED_ARGB` pins fall:

| Digit reg | DIG net | Chip pin | Plane |
|---|---|---|---|
| `0x01` | `DIG_0` | 2 | Odd (lower) column — **blue** |
| `0x02` | `DIG_1` | 11 | Odd (lower) column — green |
| `0x03` | `DIG_2` | 6 | Odd (lower) column — red |
| `0x04` | `DIG_3` | 7 | Even (upper) column — **blue** |
| `0x05` | `DIG_4` | 3 | Even (upper) column — green |
| `0x06` | `DIG_5` | 10 | Even (upper) column — red |

So each byte is one colour of one half across all 8 pairs — `plane[0]` bit 1 is "column 11, blue", and a frame is 6 bytes rather than 8.

⚠️ **This replaces the packed `(colour_upper << 3) | colour_lower` write of the common-cathode variant.** Per-LED colour codes no longer land in a single register, so the frame is built by **transposing** 16 colour values into 6 bit-planes:

```c
// colour[16], one 3-bit 0bBGR code per LED; index = column − 1
// 001 red  010 green  100 blue  011 yellow  101 magenta  110 cyan  111 white  000 off

// As drawn: pair 0 (cols 1-2) is on SEG A = bit 6, pair 7 (cols 15-16) on SEG DP = bit 7.
static const uint8_t PAIR_BIT[8] = { 6, 5, 4, 3, 2, 1, 0, 7 };

uint8_t plane[6] = {0};
for (uint8_t i = 0; i < 16; i++) {
  uint8_t bit  = PAIR_BIT[i >> 1];   // NOT i >> 1 — see the table above
  uint8_t base = (i & 1) ? 3 : 0;    // even (upper) column's planes start at DIG_3
  uint8_t c    = colour[i];
  if (c & 4) plane[base + 0] |= (1 << bit);   // blue  → DIG_0 / DIG_3
  if (c & 2) plane[base + 1] |= (1 << bit);   // green → DIG_1 / DIG_4
  if (c & 1) plane[base + 2] |= (1 << bit);   // red   → DIG_2 / DIG_5
}
// write plane[d] to digit register 0x01 + d, d = 0..5
```

⚠️ **Both departures from the obvious mapping are in this snippet** — the `PAIR_BIT` indirection and the B-G-R plane order. Neither is visible in the schematic's net names, and getting either wrong produces a lit, plausible-looking grid with the wrong colours in the wrong columns, which reads as a UI bug. This snippet is the record.

Sixteen iterations of three tests per fin, ten fins per frame — negligible against the ~640 µs the SPI write itself takes.

**Layout freedom is greater here than in the common-cathode variant, not smaller.** Because the transpose is a table either way, *any* bijection between bit position and column pair works, and so does any assignment of DIG lines to (half, colour). The eight SEG pins are physically scattered (14–17, 20–23), so permute freely to save via crossings. Two hard rules only:

- The two LEDs sharing a SEG line must use **disjoint DIG triples** — otherwise they light together and cannot be addressed separately.
- Whatever grouping is chosen must be **the same on all 8 pairs and all 10 fins**, so the firmware stays uniform.

*This doc previously asked for the nets to be named `SEG0`–`SEG7` by **bit position** rather than by segment letter, so the name would carry the bit. The schematic went the other way and named them by letter, which is arguably clearer against the chip's own pin names — but it means the two tables above are the **only** record of the bit map and the plane order, so keep them with the firmware.*

#### Register setup

| Register | Value | Meaning |
|----------|-------|---------|
| Decode Mode `0x09` | `0x00` | No decode — raw segment control |
| Intensity `0x0A` | `0x00`–`0x0F` | Per-chip brightness; used to balance rows by eye |
| Scan Limit `0x0B` | `0x05` | Scan DIG0–DIG5 → 1/6 duty |
| Shutdown `0x0C` | `0x01` | Normal operation |
| Display Test `0x0F` | `0x00` | Off |

Digit registers `0x01`–`0x06` drive `DIG0`–`DIG5` — six colour bit-planes. `0x07` and `0x08` are never written; `DIG6`/`DIG7` are unconnected.

##### 🔑 Firmware invariants — the facts a code change can silently break

Migrated out of the rainbow sketch's header on 2026-11-17, when that header was cut back to bare code.
**This is now the only record of items 1 and 2.** Each of these produces a *lit, plausible-looking*
result when wrong, which is why they are written down rather than left to be re-derived.

1. 🔑 **`LOAD` needs a guaranteed high time between frames — `delayMicroseconds(1)` after the rising
   edge, and it must not be removed as redundant.** The MAX7219 latches on `LOAD`'s rising edge and
   needs a minimum high time before the next frame pulls it low again. Datasheet p.3 gives
   **`t_CSW`, "Minimum CS or LOAD Pulse High" = 50 ns**; two back-to-back `digitalWrite()`s on a
   600 MHz Teensy are tens of nanoseconds apart, which is marginal against it, so a frame issued
   immediately after another **can be dropped**. ⚠️ **The asymmetry is the point:** a dropped *digit*
   frame is invisible, because the digit registers are re-pushed every refresh — a dropped **config**
   frame is **permanent**, because nothing ever rewrites `SCANLIMIT` or `SHUTDOWN` after `initChip()`.
   So the symptom of removing this is not flicker; it is a fin that comes up wrong at boot and stays
   wrong. 1 µs is ~20× the datasheet minimum and costs ~6 µs per refresh.
2. 🔑 **`DISPTEST` is sticky and must be cleared explicitly.** Datasheet p.10: the chip *"remain[s] in
   display-test mode (all LEDs on) until the display-test register is reconfigured for normal
   operation."* So any code path that leaves a display-test mode has to write `0x0F` = `0x00` on the
   way out, or every board stays lit at **full** current indefinitely — ~180 mA per board, ten boards (~1.8 A).
3. **Frames must be full length and emitted farthest-slot-first.** `CHIPS × 16` bits under one `LOAD`
   pulse, index `CHIPS-1` down to 0, because the bits sent first end up in the farthest chip. A short
   frame does **not** leave the far chips idle — it feeds them misaligned fragments of previous frames.
   See [the `CHIPS` ceiling](#-row8-validated--three-fins-on-one-chain-2026-10-21) and the
   2026-11-15 fault.
4. **The row-select mask type caps the fin count.** `uint16_t` → 16 fins; past that a fin is silently
   unaddressable. Same section as item 3.
5. **`PAIR_BIT = {6,5,4,3,2,1,0,7}` is not the identity**, and **the plane order is B, G, R** with
   plane numbers **global 0–5 across both halves** (blue is `DIG_0` on the odd half but `DIG_3` on the
   even half). Both are recorded with the transpose snippet in
   [Net naming and the register bit map](#net-naming-and-the-register-bit-map) — neither is visible in
   the schematic's net names.
6. **Panel order is reversed** — step 1 is `D16`, the leftmost LED. See
   [Panel order is reversed](#-panel-order-is-reversed--step-1-is-sw16d16).
7. **An automatic config re-send must default OFF.** It lets a chip that is losing its registers
   self-heal before anyone sees it fail, which masks the exact fault being hunted. Validation is
   re-send off, one manual config, then stable for 60 s.

#### ⚠️ Three things to get right

1. **No series resistors on the SEG lines.** The MAX7219's segment drivers are constant-current sources — current is set globally by RSET on the ISET pin. Adding series resistors is the standard mistake; it only steals headroom and does not limit current.
2. **Both GND pins (4 and 9) must be connected.** Leaving one floating causes erratic behaviour that looks like a software fault.
3. **RSET sets the ceiling, the intensity register does the trimming.** From the datasheet's driver-current curves (p.4), at a red LED's ~2 V output 20 kΩ gives ~30 mA and 40 kΩ gives ~20 mA; interpolating, ~33 kΩ gives ~22.5 mA. 9.53 kΩ is the stated minimum, at ~40 mA. ✅ **The schematic uses 33 kΩ on all sixteen chips** (`R17` on the fin, `R18`/`R25`–`R29` on the displays) — the ~22.5 mA operating point. Trim further in firmware if wanted; see the RSET decision above.
4. ✅ **Package power rating — no longer the binding constraint.** Continuous dissipation is **0.76 W for Wide SO**, 0.87 W for Narrow DIP. At the drawn 33 kΩ / 22.5 mA the chip runs at **~0.56 W**, 73 % of the Wide SO rating, which leaves room for ambient inside a closed case. (At the previously drawn 20 kΩ / 30 mA it would have been ~0.74 W — 97 %, and would have forced the Narrow DIP part.) Either package is now viable *thermally*. ⚠️ **Not geometrically** — the footprint drawn on both sub-boards fits neither package; see [Footprint](#-footprint--the-ordered-boards-do-not-match-the-chips-in-hand). ⚠️ **A chip is nevertheless mounted and working on one fin** *(2026-10-14)*, so the geometric objection is not the end of the story — [Row board bring-up](#-row-board-bring-up--validated-2026-10-14).

Cathode current per DIG is **8 × I_SEG ≈ 180 mA** at the drawn 22.5 mA peak — eight dies on the active plane, not six as in the common-cathode variant. Comfortably inside the DIG drivers' 320 mA sink rating (500 mA absolute max), at 44 % margin rather than the 25 % that 30 mA would have left.

✅ **Blue and green headroom — the polarity change helps, and at 33 kΩ the help is taken.** The argument for common anode was that the same brightness could be had at a *lower* peak current, widening the drop available to a blue die's 3.2–3.4 V V_f. At 22.5 mA the segment driver's drop is near its smallest, which is exactly where the headroom is tightest, so that gain is now being realised. ⚠️ **The DIG trace drop still subtracts from what is left** — see [DIG/SEG routing](#-digseg-routing-changes-with-the-current-direction). ❓ Confirm V_f of the actual RGB part before fab; that measurement now decides trace width rather than whether the RSET is viable at all.

#### ⚠️ Footprint — the ordered boards do not match the chips in hand

**The chips are Wide SO; all seven footprints on the fabbed boards are a 0.6″ DIP outline.** Found 2026-10-13, reading the `.kicad_pcb` files rather than the schematic.

The parts in stock are the HGSEMI `MAX7219M/TR` already used on the NTS-1 module — measured ~16 × 8 mm by the human, which is the datasheet's **SOIC .300″** body (outline 21-0042, p.16: D = 15.20–15.60 mm, E = 7.40–7.60 mm, lead span H = 10.00–10.65 mm, pitch 1.27 mm). The NTS-1 project assigns `Package_SO:SOP-24_7.5x15.4mm_P1.27mm` to its three chips and that board is built and playing, so this footprint is bench-validated rather than inferred.

What is drawn here instead, on every MAX7219 in both sub-boards:

| Board | Refs | Footprint as fabbed |
|---|---|---|
| Row board | `U1` | `Package_DIP:SMDIP-24_W15.24mm` |
| Step-settings board (and rev2) | `U5`, `U28`–`U32` | `Package_DIP:SMDIP-24_W15.24mm` |

`SMDIP-24_W15.24mm` is SMD pads only — no holes — with rows at **±7.62 mm** and **2.54 mm** pitch; pad 1 sits at `(at -7.62 -13.97 90)` on net `/MAX_DIN` in `kosmo-16-channel-sequencer-row-board.kicad_pcb:6842`. Nothing orderable lands on it:

- **Wide SO** wants pads at ±4.65 mm on 1.27 mm pitch — ~3 mm too far out per side, and the chip is exactly *half* the length of the land pattern, so only the centreline coincides.
- **Narrow PDIP** (outline 21-0043, p.15: `eA` = 7.62 mm, so leads at ±3.81 mm) is 3.81 mm per side short of the pads *and* has nothing to insert into. Maxim never made a 0.6″ version of this part — Narrow PDIP, Wide SO and Narrow CERDIP are all 300-mil.

So the "either package is now viable" conclusion in [Three things to get right](#-three-things-to-get-right) stands thermally and is void geometrically. On the boards as delivered, fitting the chips in hand means 24 hand-run wires per chip — and although there are only seven footprint *instances* in the two projects, the row board is built ten times, so that is **16 physical chips** (10 fins + 6 on step-settings), not seven. Respin versus hand-wiring is the human's call — see open item #14.

#### ✅ Row board bring-up — validated 2026-10-14

**The first row board is populated and its LED matrix works.** This is the first power-up of any
board in this module, so it is the first entry in this document sourced from a bench rather than from
a schematic. Populated at the time of this run: everything except `SW1`–`SW16` and `D7`–`D16`
(`D7`–`D16` were fitted the following day — see [All 16 LEDs fitted](#-all-16-leds-fitted--executed-awaiting-validation-2026-10-15)). Driven straight from a
Teensy 4.1 — `DIN` = 11, `CLK` = 13, `LOAD` = 10, the same pins the main board uses — with 5 V from a
bench Arduino Uno and a common ground. Test sketch:
`kosmo 16 channel sequencer/tests/row_board_rainbow_test/`.

⚠️ **Amended 2026-10-15 — this run's colour conclusions were wrong, and the test method is why.**
A `DIG_3`/`DIG_4` solder bridge at `D2` was present during this run and went unnoticed, so `D2`, `D4`
and `D6` were all displaying wrong colours while the rainbow was recorded as correct. See
[the short](#-dig_3dig_4-short-on-the-even-half--found-and-cleared-2026-10-15) and
[why a chase hides this](#-a-rainbow-chase-is-the-wrong-colour-test). The SEG-domain findings below
(`PAIR_BIT`, pair order, the serial link) are unaffected; the **plane-order row is narrowed to the odd
half**, and the even half's B/G assignment was only genuinely validated on 2026-10-15 once the bridge
was cleared.

**A correct rainbow across `D1`–`D6` validates the entire documented scheme at once**, because any one
of these being wrong would have produced a lit but wrong-looking grid:

| Validated | Was previously |
|---|---|
| Common-anode inversion — anode on a SEG line, three cathodes on three DIG lines | Inferred from one bench LED test |
| `PAIR_BIT = {6,5,4,3,2,1,0,7}` — the pair→bit map is **not** the identity | Recorded only in [the transpose snippet](#register-setup) |
| ⚠️ Plane order **B, G, R** — ~~within each half~~ **odd half only**; see the amendment above | Same — nowhere else |
| Scan limit `0x05`, 1/6 duty, at the drawn 33 kΩ RSET | Datasheet interpolation |
| `MAX_DIN` / `MAX_CLK` / `MAX_LOAD` reaching `U1` through `J15` | Netlist only |

The two departures this doc warned about — the `PAIR_BIT` indirection and the B-G-R plane order, whose
failure mode is *"a lit, plausible-looking grid with the wrong colours in the wrong columns"* — are now
confirmed correct as written.

⚠️⚠️ **This paragraph was wrong on both counts — corrected 2026-10-17.** It previously read:
*"`J15` numbering is correct — open item #9 is closed. The fin's connector matches the
`Conn_02x10_Counter_Clockwise` pinout. The +3.3 V-adjacent-to-+5 V hazard that odd/even numbering
would have created does not exist on these boards."* What is actually true:

- ✅ **The connector's physical layout is correct, and that is what the 2026-10-14 run validated.**
  No rewiring is needed and no bench result is affected.
- ❌ **The numbering is odd/even, not counter-clockwise.** See
  [the corrected pinout](#connector-pinout--fin-20-pin-210).
- ❌ **The +3.3 V-next-to-+5 V hazard is real and present on these boards.** `+3V3` is pad 12 and
  `+5V` is pad 10, **immediately beside it in the same row** — confirmed on the fin's silkscreen,
  not just inferred from pad coordinates. One solder bridge or one bent pin there feeds 5 V into the
  3.3 V rail. ⚠️ That rail has **no regulator on this module** — it arrives from `J30.2` on the
  external bus, so the injection propagates *out* of the module to everything else sharing it, and
  takes all 25 '165s with it. See [3.3 V rail](#the-33-v-rail--bus-supplied).
- 🔑 **`+3V3` is safe in the other direction**: pad 12 sits directly opposite pad 11, which is GND.
  So the across-the-connector pairing is fine; it is the along-the-row neighbour that bites.

❓ **Open item #9 is therefore *not* closed on the hazard question.** The mitigation is mechanical, not
electrical — insertion force across ten headers makes a bent pin realistic — so it is worth deciding
whether to key the connectors or simply inspect pads 10/12 on every fin before first power-up. **No
mitigation is specified here**; this is a gap for the human to settle, not something to invent.

⚠️ **`U1` is fitted and driving all 48 dies, which [open item #14](#open-items) says should be
impossible.** A Wide SO body cannot land on `SMDIP-24_W15.24mm` pads — rows at ±7.62 mm on 2.54 mm
pitch against a part wanting ±4.65 mm on 1.27 mm. The chip is nevertheless mounted and working.
❓ **How it was mounted is not recorded here, and it is the single most valuable missing fact in this
document**, because it decides hand-wire versus respin for the remaining 15 chips. Record the method,
the time it took and how robust the joints feel before deciding item #14.

⚠️ **3.3 V direct drive works, and this does not retire `U33`.** The MAX7219 specifies
`V_IH` = 0.7 × V+ = **3.5 V** at a 5 V supply; a Teensy's 3.3 V output is below that, and the chip
accepted every write anyway — register configuration, digit registers and display test alike. Useful
for bench work, because it means a fin can be exercised with five wires and no shifter. **It is not
evidence that the shifter is unnecessary:** this is one chip, at room temperature, on one supply, at
1 MHz. `U33` covers 16 chips across temperature and supply tolerance, and the margin it buys is
exactly what a single out-of-spec success cannot measure. A 1N4148 in series with the board's 5 V feed
drops V+ to ~4.3 V and `V_IH` to ~3.0 V if a bench rig ever does need margin.

**Not covered by this run.** Pairs 3–7 (`SEG_D`–`SEG_DP`, columns 7–16) were untested only because
`D7`–`D16` were not fitted — the sketch drove all 16 columns throughout. The `SW1`–`SW16` buttons and the
whole 74HC165 chain are untested, as is the +3.3 V pin and the `MAX_DOUT` chain link.
*(The '165 chain was covered on 2026-10-15 — see [button bring-up](#-74hc165-button-chain--14-of-16-working-2026-10-15). `MAX_DOUT` remains untested.)*

#### 🔶 74HC165 button chain — 14 of 16 working, 2026-10-15

**`SW1`–`SW16` fitted and the chain reads.** Test sketch:
`kosmo 16 channel sequencer/tests/row_board_button_test/`. Teensy `BTN_DATA` = 3, `BTN_CLK` = 4,
`BTN_SH/LD` = 5 — the main board's own pins — plus +3.3 V to **`J15.12`**.

⚠️ **The `J15` numbers originally recorded in this section were the wrong (CCW) ones** — corrected
here and in the sketch on 2026-10-19 from pad→net. The wires were in the right holes, so this run's
result stands; only the labels were wrong. See [the connector pinout](#connector-pinout--fin-20-pin-210).

✅ **Validated by fourteen buttons behaving correctly** (pending the human's confirmation that the
other fourteen are in fact clean). Each of these was netlist-only before:

| Validated | Note |
|---|---|
| `U3`/`U4` both read, and the **on-board cascade** `U4.QH(9)` → `U3.DS(10)` | One serial pair crosses `J15` as drawn |
| **Shift order** — `U3` is the last hop so it clocks out first; `D7` leaves first within a chip | First bit read is `U3.D7` = `BTN_7` = `SW8`, not `SW1` |
| `SW<n>` → `BTN_<n-1>` → `D<(n-1) mod 8>`, **active high** via 4K7 pull-down | `SW<n>` pad 2 is on `+3V3`, `R<n>` to GND |
| `165_QH` / `165_CLK` / `165_SH/LD` through `J15` pads **14 / 15 / 16** | Was written "14 / 8 / 13" — CCW numbering. Pads 8 and 13 are `MAX_LOAD` and `165_SER_IN` |
| **The +3.3 V pin (`J15.12`)** — first use of it on this board | Was written `J15.15`, which is `165_CLK` |
| CLK INH tied to GND is sufficient — three signals read the chain | [As decided](#clk-inh-is-tied-to-gnd--decided) |

⚠️ **Two stuck bits, opposite polarity: `SW1` reads permanently pressed, `SW2` never.** `BTN_0` =
`U3` pin 11 is held **high**; `BTN_1` = `U3` pin 12 is held **low**. ❓ Cause not yet established.
**Suspect panel alignment first** — the card had just been mounted, and the same mounting coincided
with `D9` losing its red, so a panel pressing `SW1`'s actuator while `SW2`'s fails to engage is one
mechanical story rather than two coincidental solder faults. Electrical alternatives: a bridge at
`SW1`'s pads (pad 1 `BTN_0`, pad 2 `+3V3` — the `D2` failure class again) or an open `R1` leaving `D0`
floating high; for `SW2`, a dead switch, an open pad-1 joint, or a missing `+3V3` feed.

#### 🔑 Panel order is reversed — step 1 is `SW16`/`D16`

✅ **Decided by the human on the bench, 2026-10-15.** The fin's reference designators run **right to
left as the panel is viewed.** From the PCB: `D1` at x = 25 mm and `D16` at x = 393 mm, and the board
is mounted with the x = 393 end on the operator's **left**.

✅ **`D<n>` sits directly above `SW<n>` at every one of the 16 positions** (same x within ~1 mm,
verified across all 32 footprints), so **the button-to-LED pairing as wired is correct** — pressing a
button lights the LED beside it. Only the numbering is reversed. Nothing needs rewiring.

**Convention: STEP counts from the operator's left, starting at 1.**

| | Leftmost | Rightmost |
|---|---|---|
| Step | **1** | **16** |
| Switch | `SW16` | `SW1` |
| Net | `/BTN_15` | `/BTN_0` |
| '165 input | `U4.D7` | `U3.D0` |
| LED | `D16` | `D1` |

So **step `s` (1-based) ↔ `BTN_(16-s)` ↔ `SW(17-s)` ↔ `D(17-s)`**. Both test sketches carry this as a
single `PANEL_LEFT_IS_HIGH_REF` constant with a `stepToCol()` / `stepToBtn()` helper; serial output
leads with the step and then names every hardware designator it maps to.

⚠️ **This interacts with the chain's byte-order convention.** [Signal Chains](#signal-chains) fixes the
'165 direction so that byte 1 is row 1 — that is the *row* order and it is unaffected. This is the
*column* order **within** each row, and it is the opposite of the designators. The real firmware needs
a per-row column reversal; it is not derivable from any net name.

⚠️ **The walks in the LED test now step left-to-right on the panel, which counts `D16` down to `D1`.**
Before this was recorded, the `b` pair walk was expected to "advance left to right" by PCB pair number
— on the panel it would have run right to left, and **a correct `PAIR_BIT` would have looked broken.**

⚠️ **An unpowered '165 flickers rather than failing cleanly.** `J15.15` was initially left
unconnected, so `U3`/`U4` had no Vcc, their `Q_H` was undefined and the read returned garbage —
presenting as flickering LEDs, not as a dead chain. Driving `CLK`/`SH/LD` into an unpowered chip also
parasitically powers the die through its input protection diodes, which is a way to damage it. **Wire
`J15.15` before applying any signal.** ⚠️ It sits physically against `J15.16` (+5 V) — see
[the +3.3 V hazard](#connector-pinout--fin-20-pin-210).

#### 🔶 All 16 LEDs fitted — Executed, awaiting validation (2026-10-15)

**`D7`–`D16` are now soldered, so all 8 pairs and all 48 dies are populated for the first time.** The
test sketch has been extended to match; **the transpose itself is unchanged** — it was written for 16
columns from the start, so nothing in the documented mapping was touched. What grew is the coverage:

| Mode | What it now does | Why it matters with 16 fitted |
|------|------------------|-------------------------------|
| `r` / `s` / `w` | Patterns span `D1`–`D16` instead of `D1`–`D6` | `w` is the first time the full **~180 mA per DIG line** load has existed — watch the bench 5 V feed |
| `a` *(new)* | All 16 the **same** colour, held ~1.9 s, cycling R → G → B → Y → C → M → W | **Per-die coverage, not mapping.** With the whole row one colour a dead die stands out against 15 neighbours, and a tinted white means one weak die. The three primaries each drive a single DIG plane across all 8 SEG lines, so a dead plane shows as the entire row staying dark |
| `b` *(new)* | Pair walk: one SEG line at a time, both its columns white, 8 steps | **The decisive new check.** Pairs 3–7 have never been lit; if the lit pair jumps out of left-to-right order, `PAIR_BIT` is wrong for that pair |
| `c` *(new)* | Column walk: one white LED, `D1`→`D16`, auto-advancing | Confirms physical left-to-right order across all 16 in one pass |
| `d<n>` | Light only column *n*, 1..16, and print its pair / bit / half | Was `1`–`6` only; digits `1`–`9` still work as shorthand |
| `p` | Unchanged 6-plane walk, but now lights **8 dies per step, not 3** | A missing die in the new half shows up as a gap in the expected odd/even list |

Serial input is now line-based (so `d13` can be typed) with a 60 ms quiet-time fallback for raw
serial monitors that send no newline.

#### ✅ `DIG_3`–`DIG_4` short on the even half — found and cleared 2026-10-15

**First real fault found on a populated board.** With all 16 fitted, the `a` all-same-colour cycle
showed **odd columns correct and even columns displaying a different colour**:

| Commanded | Odd columns | Even columns | Extra die |
|---|---|---|---|
| RED | red | red | — |
| GREEN | green | **cyan** | blue |
| BLUE | blue | **cyan** | green |
| YELLOW (R+G) | yellow | **white** | blue |
| MAGENTA (R+B) | magenta | **pink** | green |
| CYAN (G+B) | cyan | cyan | — *(both already lit)* |
| WHITE | white | white | — *(all three already lit)* |

**Diagnosis: `DIG_3` (even blue) and `DIG_4` (even green) are shorted together.** The symptom is
symmetric — green pulls blue in *and* blue pulls green in — which means two cathodes share a node.
Walk it through the scan: commanding green sets `plane[4]` only, so during `DIG_3`'s slot the SEG is
off and nothing lights, but during `DIG_4`'s slot the SEG is on while *both* cathodes sit low, so both
dies conduct. Blue is the mirror case. Red is clean because it is on `DIG_5`; cyan and white are clean
because both implicated dies were already commanded. Every row of the table follows.

⚠️ **The firmware cannot cause this.** `pushFrame()` sets exactly one plane bit per requested colour
and the odd/even bases (`0,1,2` / `3,4,5`) never collide, so no transpose error can *add* a die — it
can only put the right die in the wrong place. Only shared copper produces a doubled die.

**Why one joint breaks eight columns:** `DIG_3`/`DIG_4` run the length of the fin and serve all eight
even columns, so a single bridge anywhere on either net appears on `D2`–`D16` at once.

**Prime suspects: pads 3–4 of `D8`, `D10`, `D12`, `D14`, `D16`.** On the `LED_D5.0mm-4_RGB-common-anode`
footprint the pads sit at X = 0, 1.27, 2.54, 3.81 mm, 1.07 mm wide — so **0.20 mm of laminate between
adjacent pads**, the tightest clearance on the part. Pad 3 (green K) and pad 4 (blue K) are the two
outermost, and on an even column they carry exactly `DIG_4` and `DIG_3`:

| Pad | X | `D7` (odd) | `D8` (even) |
|---|---|---|---|
| 2 — red K | 0 | `DIG_2` | `DIG_5` |
| 1 — anode | 1.27 | `SEG_D` | `SEG_D` |
| 3 — green K | 2.54 | `DIG_1` | **`DIG_4`** |
| 4 — blue K | 3.81 | `DIG_0` | **`DIG_3`** |

The list narrows to the five newly-fitted even columns because `D2`, `D4` and `D6` rendered the rainbow
correctly on 2026-10-14 on these same two nets — the short did not exist then.

**The evidence is the `a` mode observation, not the register poke.** `pushFrame()` rewrites all six
digit registers every frame, so what mode `a` shows is uncontaminated — commanding green sets
`plane[1]` (odd) and `plane[4]` (even) and nothing else, so even columns reading cyan means a second
plane conducted on its own. That is the finding.

⚠️ **The first `x` poke attempt did *not* confirm it, and the brightness clue is why.** As first
written the poke wrote one digit register and froze the frame **without clearing the other five**, so
`x 04 FF` landed on top of whatever the running mode had just pushed, and `x 05 FF` — issued while
already frozen — ran with `0x04` still holding `0xFF` from the first poke. Both planes were genuinely
commanded; cyan, one scan slot brighter. **Innocent of any short.** The sketch now zeroes the other
five digit registers on the first poke and prints `other digit regs zeroed` versus `ADDITIVE`, because
a stale digit register reads exactly like a hardware fault. Re-run the poke on the fixed build before
treating it as independent confirmation.

**Narrowing it further is not possible electrically.** Both nets run the full length of the fin, so
every candidate LED reads identically — a bridge at `D8` and a bridge at `D16` are indistinguishable
from the chip. Localisation is visual: inspect pads 3–4 under magnification, clean off flux residue
first, and reflow one candidate at a time, re-running `x 04 FF` after each.

A meter still earns its keep for a different reason: power off, chip pin **7** (`DIG_3`) to pin **3**
(`DIG_4`), near 0 Ω. The reading is unambiguous because the only path between those nets through a
working LED is blue die ← shared anode → green die, two diodes back-to-back, open either way round.
**If it reads open, the fault is not a bridge at an LED** and the hunt moves to the hand-wiring at the
chip — a different repair.

✅ **Cleared on the bench 2026-10-15 — all 16 columns now show every commanded colour correctly,**
odd and even alike. **The bridge was at `D2`, pads 3–4.**

⚠️ **`D2` means the bridge predates this session — it was present during the 2026-10-14 run and was
not noticed.** One bridge ties the nets for the whole even half, so `D2`, `D4` and `D6` were *all*
showing wrong colours while that run's rainbow was recorded as correct. Two consequences:

- The 2026-10-14 colour conclusions are amended [at the source](#-row-board-bring-up--validated-2026-10-14).
  Its SEG-domain findings stand; its even-half plane order was never actually validated.
- **The remaining nine fins need a routine inspection pass on pads 3–4 of every even column.** This
  was not caused by fitting `D7`–`D16`, so it is not a one-off of yesterday's work — it is the first
  fin's first LED, which says the hazard is ordinary rather than exceptional.
  ⚠️ **Update 2026-11-22 — electrically covered, visually still owed.** All ten fins are now built and
  `c` (single-LED chase) and `e` both pass on all of them, and a green/blue cathode bridge is exactly
  what those two find — `c` as two LEDs lit together, `e` as one half going cyan on its own. So **no
  bridge is conducting on any of the ten today.** That is not the same as a visual pass on a 0.20 mm
  gap: a near-bridge that is not yet conducting passes both tests and is a flight-case fault waiting
  to happen, so the inspection stands as owed — it is now **ten** fins, not nine, and it pairs with
  the handling test rather than substituting for it.

#### 🔑 A rainbow chase is the wrong colour test

**Lesson from the `D2` bridge, and it generalises past this board.** The `r` rainbow mode moves a
six-colour wheel along the row, so **every LED shows a different colour at any instant and each one
changes every 120 ms.** There is no reference to compare against — a wrong colour on `D2` looks like
part of the pattern, and the eye is drawn to the motion rather than to any single die. That is how
three wrong LEDs out of six passed as correct.

✅ **Use the `a` all-same-colour cycle as the first colour test instead.** All 16 hold one colour for
~1.9 s, so the row *is* its own reference: 15 LEDs agreeing and one disagreeing is unmissable, and the
cycle guarantees every die is commanded alone (R, G, B) and in every mix (Y, C, M, W). A chase is a
*demo*; a synchronised hold is a *measurement*. The sketch now boots into `a` for this reason.

⚠️ **This applies to every matrix on the module** — the step-settings board's six MAX7219s and any
future firmware self-test. Do not use a moving pattern to validate per-die colour.

⚠️ **This is a soldering fault, not a design fault — but the 0.20 mm pad gap is a standing hazard.**
160 of these LEDs go onto ten fins, and the green/blue cathode pair is the easiest bridge on the board
*and* the one whose failure mode looks like a colour bug rather than a short. Worth a reflow-and-check
pass on pads 3–4 of every even column as each fin is populated.

⚠️ **Status: the extended sketch has been run and found this fault; the rest is not yet validated.**
`PAIR_BIT` is still confirmed for **pairs 0–2 only** — the entries for bits 3, 2, 1, 0 and 7 in
[the bit map](#register-setup) remain schematic-derived until the `b` pair walk is seen stepping left
to right, which should be re-run after the short is cleared.

⚠️ **Amended 2026-10-21 — `b` no longer exists.** The pair walk was dropped in the four-test
refactor, so this paragraph names a test that cannot be run. All eight `SEG` nets are now known to
conduct on three fins, but the pair→bit *ordering* for pairs 3–7 is still not walked column by
column. **The replacement is the new `c` chase** — one LED at a time, so it walks columns per LED
rather than per pair; it is written and compiles but has not been run. See
[what the `row8` run did and did not settle](#-row8-validated--three-fins-on-one-chain-2026-10-21).

#### ✅ `row8`'s buttons work — the +3.3 V pin was the whole story (2026-10-24)

**Status: Validated** — end of session, three fins, both tests, presses landing on the right LED on
the right row. Scope below, because "everything works" is a whole-rig impression and not the same
claim as 48 confirmed positions.

`row8` was silent on the button chain: the refactored button sketch read all three fins, and only
`row9` and `row10` ever logged a press. **`row8`'s `J15.12` (+3.3 V) was not wired.** Teensy `3V3` →
`J15.12` and `row8`'s buttons started reading. Nothing else was changed.

**What the working rig closes, and it is more than the +3.3 V pin.** A press lighting the correct LED
on the correct row is the only evidence that could settle these, and none of them had it before today:

| Closed | Why it needed a working rig |
|---|---|
| ✅ **`BUTTON_CHAIN_REVERSED = true` on three fins** | The two cables run opposite ways — the LED chain is driven out of the Teensy from the top fin, the button chain read into it from the bottom. The flag was carried over from the two-fin rig and never re-tested. Wrong, and presses would light the right column on the wrong row |
| ✅ **The three-fin `/165` crossover** | `J15.14` `165_QH` → next fin's `J15.13` `165_SER_IN`, the second crossover and the one that runs opposite to the LED one. Two fins deep at most before today |
| ✅ **`SER_IN` → GND on the correct head fin** | Adding a fin means moving that ground. Left on the old head it shorts the new fin's `QH` and feeds in zeros |
| ✅ **Per-bit debounce across 48 inputs** | The whole-word debounce it replaced let a press through and lost the release, which presents as a button that will not release while the switch is fine. Survivable on 16 inputs, not 48 |

That is the whole fix, and it is worth keeping because the failure mode is silent by construction:

| | |
|---|---|
| **Why nothing looked broken** | `SW<n>` pad 2 goes to `+3V3` and the 4K7 `R<n>` pulls `BTN_<n-1>` to GND. With no `+3V3` a press has nothing to pull *up* to, so every input sits at a legitimate 0. The fin reads `0x0000` — identical to "nothing pressed". |
| **Why the chain still clocked** | `U3`/`U4` pin 16 is also `+3V3`. The chips were running on parasitic current through their input protection diodes from the bussed `CLK`/`SH-LD`, enough to shift data through but not to read the parallel inputs. |
| **Check it first** | On any fin that reports nothing, meter `J15.12` **before** suspecting switches or the crossover. It is one probe and it was the answer here. |

⚠️ **This also means `CLK`/`SH-LD` were being loaded by two unpowered chips** while `row9`/`row10` were
being characterised. Results taken on those two fins before 2026-10-24 were taken against a degraded
clock bus and are worth re-confirming rather than inherited.

❓ **No per-step walk, on any fin.** "Everything seems to be working" is the human's whole-rig
impression at the end of the session; it is not 48 confirmed positions, and it must not be read as
one later. One press proves a fin is on the chain; it does not clear `SW1`–`SW16`. This is the
[inference-is-not-a-tick](#-solved--row9-was-two-bad-solder-joints-and-one-is-still-open-2026-10-19)
trap, and **`row10` still carries a real 2-of-16 button fault from 2026-10-15** — `SW1` stuck pressed,
`SW2` dead — so per-fin button faults are known to exist on this rig and at least two inputs are
expected to fail a walk. TEST 2 is the tool: walk a row to one colour, hands free, then read it.

❓ **`row8`'s `D9`–`D16` LED flicker — apparently gone, cause NEVER ESTABLISHED.** Reported before the
`+3.3 V` fix, and the rig reads as working after it, but **it was never re-checked as its own
observation and no cause was ever found**. This is a loose end, not a fix, and it is recorded as one
because the alternative is a ✅ resting on an inference.

⚠️ **The `+3.3 V` fix should not have cleared it.** Nothing connects a fin's `BTN_` nets to its
`SEG`/`DIG` nets — the switches go to `+3V3`, not to the LED matrix — so if the flicker really is gone,
either there is a coupling path nobody has documented, or the original observation was something else.
The two candidates that were live at the time both remain unexcluded:

- `D9`–`D16` maps to exactly `SEG_E`/`SEG_F`/`SEG_G`/`SEG_DP` (`PAIR_BIT` bits 2,1,0,7), and `row8` has
  history here — its `SEG_A` leg **broke off the chip** and is now a stub joint.
- `row8` is the only fin driven at 3.3 V into a 5 V `MAX7219` (`V_IH` = 0.7 × V+ = **3.5 V**), which the
  rainbow sketch already calls out as the reason "`row8` glitching while the others are clean".

**If it reappears, start from those two and do not re-derive the button side** — it was excluded on
2026-10-24 by the fact that row8's button slot was reading a constant `0x0000`, and in TEST 1 nothing
but a set bit can light an LED.

##### 🔑 A grounded short chain is indistinguishable from a complete one

The button sketch's chain probe used to end with *"the chain is the expected length"* on an all-zero
tail. **It cannot know that, and saying it cost a session.** A `/165` chain that is physically shorter
than the sketch believes — because the previous rig's `SER_IN` → GND was never moved to the new head
fin — reads **bit-for-bit identically** to a complete chain with nothing pressed: zeros in the data
*and* zeros in the tail. The missing fin's slot reads a permanent, entirely plausible `0x0000`.

The tail test only catches a **floating** head, never a short chain. **The only proof a fin is really
on the chain is an edge from it**, so the sketch now tracks every bit that has changed since boot and
`s` names any fin that has produced none, with the checklist in order: `J15.12` first, then the
crossover into it, then a **leftover GND on the next fin's `J15.13`** from a shorter rig, then switches.

⚠️ **When a fin is added to the button chain, the `SER_IN` → GND must MOVE to the new head fin.** Left
in place it shorts the newly added fin's `QH` output and feeds zeros into its slot.

#### 🔶 `row4` buttons — `U4` loads but never shifts, localised to two pins (2026-12-05)

**Status: ⚠️ The shift fault RECOVERED WITH NO REPAIR on 2026-12-06 — treat it as a live intermittent,
not a fix. Three separate button faults were then found and confirmed, and `row3` turned out to be an
LED fault with clean buttons.** The 2026-12-06 entries at the end of this section carry that; the
shift-fault evidence below and its two candidate pins remain live and remain correct.

Found while bringing up the buttons on the ten-fin main-board rig. Three symptoms that looked like
three faults are **one chip**: row 4's `U4` latches its parallel load but never advances it.

| Symptom as reported | Explanation |
|---|---|
| Step 1 fires, steps 2–8 dead | `D7` (pin 6) is stage 7, whose output **is** `Q7` (pin 9). Without shifting it is the only `U4` stage ever visible; steps 2–8 load into stages 0–6 and are never clocked out |
| Steps 9–16 work | That is `U3`, which is healthy |
| All buttons on rows 5–10 dead | Their bits must walk through `U4`'s register to reach `U3`. A register that never shifts blocks all 96 upstream bits |
| Rows 1–3 unaffected | Downstream of row 4 |
| Pressing step 1 "triggers everything" | It forces `Q7` high for all 176 clocks, so every later bit in the stream reads as a copy of it |

🔑 **The chain probe (`t`) is what localises it, and it takes two runs — one per half of the row.**

- **Holding step 16** (`SW1` / `/BTN_0` / `U3` pin 11): `read[3] row4 U3: .......1`, everything after it
  zero, tail clean. That single 1 is clock position 55, the 8th and last of `U3`'s own bits, and it is
  exactly the button held. **`U3` is clean, and so is its `DS` (pin 10).**
- **Holding step 1** (`SW16` / `/BTN_15` / `U4` pin 6): the 1s begin at clock position 56 — `U4`'s own
  `D7`, the button held — and run unbroken through `U4`'s other seven bits, all of rows 5–10, and all
  16 tail bits.

The boundary falls **at `U4`'s `Q7`, not at `U3`'s `DS`**. Load works; shift does not.

**Pin functions read pad→net from `kosmo-16-channel-sequencer-row-board.kicad_pcb`** (`U4`, DIP-16):
pin 1 `~PL` = `/165_SH{slash}LD`, pin 2 `CP` = `/165_CLK`, pin 6 `D7` = `/BTN_15`, pin 8 `GND` = `GND`,
pin 9 `Q7` = `Net-(U3-DS)`, pin 10 `DS` = `/165_SER_IN`, pin 15 `~CE` = `GND`, pin 16 `VCC` = `+3V3`.

✅ **Pin 1 is proven good** — the chip is loading, so the 2026-12-05 patch wire (main board `J4` pad 16
`/165_SH{slash}LD` → `U3` chip pin 1, added because that net had no connection to either chip) took,
and the on-board copper from `U3` pin 1 to `U4` pin 1 is intact. Pin 9 is proven good — it delivers the
held bit. Pin 16 and pin 8 are proven by the chip functioning at all.

⚠️ **CORRECTION 2026-12-06 — that patch wire was REMOVED on 2026-12-05, the same day it was added**
(reported by the human). `row4` loads **without** it, so `row4`'s own `~PL` path is genuinely good and
the patch proved unnecessary. Read the paragraph above with that correction: it records only the
addition. 🔑 **Record removals, not just additions** — for one pass this entry made `row4` look
dependent on a wire that was no longer there, which inflated the
[slots 5–8 load fault](#-165_shslashld-did-not-reach-slots-58--repaired-2026-12-07-64-buttons-recovered)
from four boards to five.

❓ **Two candidates remain, and only a meter separates them.** Both stop shifting without touching the
load, which is asynchronous on `~PL` low:

| | Candidate | Bench check, power off, probing **at the chip leg** |
|---|---|---|
| **1** | **`U4` chip pin 2 (`CP`, `/165_CLK`) open** | Continuity `U4` pin 2 ↔ `U3` pin 2 (same net) — expect a dead short. Then `U4` pin 2 ↔ `J15` pad 15 |
| **2** | **`U4` chip pin 15 (`~CE`) open from ground** | Continuity `U4` pin 15 ↔ `U4` pin 8 — expect a dead short. Cross-check against `U3` pin 15, known good |

Whichever reads open is the fault. Both shorts ⇒ suspect `U4` itself. If socketed, look for a leg
folded under the body at pin 2 or pin 15 before unsoldering anything.

🔑 **It must be local to `U4`'s leg, joint, or the copper segment feeding it.** `/165_CLK` and `GND` are
bussed to all twenty '165s across the ten fins, and `U3` plus rows 1–3 shift correctly — so nothing
bus-wide is wrong. That also **rules out** any short of `/165_CLK` or `/165_SH{slash}LD` to ground or
to each other: either would stop the whole chain, not one chip. Eighth fault on this rig; solder joints
remain 8 for 8.

⚠️⚠️ **Both of `t`'s tail verdicts LIE while a mid-chain chip holds its last stage.** The step-1 run
printed *"TAIL ALL ONES — nothing is holding the head of the chain low… Meter `J15.12` on the head fin
first"*, which is a false lead: the tail is 1s for the same reason rows 5–10 are, because row 4's `U4`
masks everything behind it. The step-16 run's *"tail clean"* is equally empty. While the mask is in
place the tail reports `U4`'s stage 7 and nothing else, so the documented expectation for a main-board
rig — a **dirty** tail, because `J10` pad 13 runs to the unfitted `J12` and floats — is unobservable.
**Both verdicts only become meaningful after the repair.** ❓ Softening that wording in `chainProbe()`
is proposed, not done.

⚠️ **"All buttons passed individual connectivity testing before assembly" does NOT clear this.** A
per-board switch continuity pass cannot exercise `CP`, `~CE`, `DS` or `Q7` — those carry meaning only
once the chain exists. Same shape as *"it tested OK individually does not clear a board's `DOUT`"*.

⚠️ **Resolve "btn<n>" before reasoning about a bench report.** Panel STEP numbering runs opposite to
the designators — **steps 1–8 are `U4`, steps 9–16 are `U3`** (see
[Panel order is reversed](#-panel-order-is-reversed--step-1-is-sw16d16)). Reading "btn1" as `SW1`
rather than step 1 moves the smear boundary to the other chip, so a wrong guess does not weaken the
diagnosis, it **inverts** it. That cost one full pass on 2026-12-05.

**To validate after the repair:** `t` with nothing held — rows 1–10 all dots, and a **dirty tail is now
the correct result**. Then steps 2–8 on row 4 individually, then one button on row 10 to prove the far
end of the chain is restored. Test 2's latching colour walks all 16 of row 4 hands-free.

##### ⚠️ 2026-12-06 — the shift fault cleared itself, and three real button faults appeared

**Status: `U4`'s shift fault is absent on evidence, with no repair performed. The three button faults
below are In progress — each localised to a four-endpoint net, awaiting a meter. `row3` is Blocked on
the LED test.**

🔑 **The shift fault is gone and nothing was done to it.** `U4.D3` (`row4` STEP 5), `U4.D2` (STEP 6),
`U4.D1` and `U4.D0` (`row9` STEP 7 / STEP 8) all reached the Teensy, and those stages can only arrive
after several shifts. `row9` steps 7–16 and `row10` steps 1–2 confirm data crosses all 160 bits, so the
far end of the chain is restored. ⚠️ **No repair was made, so this is the THIRD no-repair recovery on
this rig** (`row8` 2026-11-17, position 9 2026-11-22). `U4` pin 2 (`CP`) and pin 15 (`~CE`) remain the
named candidates for its return.

🔑 **For the return, reach for a logic analyser, not the meter — it settles a DEAD CHIP, which
continuity cannot.** Eight channels, ground clip on `U4` pin 8, 4 MHz or faster, trigger on the falling
edge of channel 1. A `t` frame is **176 clocks** (160 data + 16 tail) at 2 µs low + 2 µs high ⇒ ~250 kHz
⇒ ~704 µs, after a 5 µs `~PL` low pulse; `readButtons` clocks 160. `U3`/`U4` run on `+3V3` (pin 16), so
a 1.5 V threshold is right and the analyser's own VCC pin stays unconnected.

| Ch | Probe point | pinfunction / net | Purpose |
|---|---|---|---|
| 1 | `U4` chip pin 1 | `~PL` / `/165_SH{slash}LD` | frame marker and trigger; proven good |
| 2 | `U4` chip pin 2 | `CP` / `/165_CLK` | candidate 1 — does the chip see the clock? |
| 3 | `U4` chip pin 15 | `~CE` / `GND` | candidate 2 — must sit solidly low |
| 4 | `U4` chip pin 9 | `Q7` / `Net-(U3-DS)` | the stage that never advanced; the verdict line |
| 5 | `U3` chip pin 2 | `CP` / `/165_CLK` | known-good reference on the SAME net |
| 6 | `U3` chip pin 9 | `Q7` / `/165_QH` | what the Teensy actually receives |
| 7 | `U4` chip pin 5 | `D6` / `/BTN_14` = panel STEP 2 | hold STEP 2: `D6` is stage 6, so ONE clock must push it to `Q7` |
| 8 | `U4` chip pin 10 | `DS` / `/165_SER_IN` | data arriving from rows 5–10 |

Verdicts: ch5 shows the full burst but **ch2 does not match it** ⇒ `CP` open at `U4`'s leg. Ch2 matches
ch5 but **ch3 is not solidly low** ⇒ `~CE` open from ground. Ch1 pulses, ch2 matches, ch3 solid low,
ch7 high and **ch4 still never rises** ⇒ **`U4` itself is dead**, which neither continuity check could
have told us. If `U4` is socketed, take ch2 twice — leg above the socket, then the board pad — because
the difference separates socket contact from solder joint.

**Three button faults confirmed by the ABSENCE of a `DOWN` line across three presses each**, with the
rest of the panel logging normally in the same capture. Every net has exactly four endpoints:

| Position | Net | Switch | Pull-down | `'165` input |
|---|---|---|---|---|
| `row4` STEP 4 (`SW13`) | `/BTN_12` | `SW13` pad 1, pad 2 → `+3V3` | `R13` pad 1, pad 2 → `GND` | **`U4` chip pin 3** (`D4`) |
| `row4` STEP 9 (`SW8`) | `/BTN_7` | `SW8` pad 1, pad 2 → `+3V3` | `R8` pad 1, pad 2 → `GND` | **`U3` chip pin 6** (`D7`) |
| ~~`row7` STEP 9 (`SW8`)~~ **RETRACTED 2026-12-06** | — | — | — | `row7` never LOADS — this was a whole-board load failure read as one dead input; see the slots 5–8 entry below |

❓ ⚠️ **RETRACTED 2026-12-06 — `U3` pin 6 is 1 for 1, not 2 for 2.** The `row7` half of the pattern was
a load failure, not a dead input, so only `row4` STEP 9 stands. All nets read pad→net from
`kosmo-16-channel-sequencer-row-board.kicad_pcb`.

🔑 **The symptom EXCLUDES an open pull-down and ADDS a ground bridge.** An open `R8`/`R13` leaves the
input floating and noisy, not permanently 0. A bridge from `/BTN_n` to `GND` holds the input at 0 even
with the switch closed, and this rig already has a bridge in its history (`row10`'s `D2` cathodes).

**One measurement separates all four causes** — power on, DMM on the net, **button held down**. Holding
a button is the switch doing its job, not the flex provocation that has never localised a fault here:

| Reading while held | Fault |
|---|---|
| 0 V at the chip leg, ~3.3 V at switch pad 1 | open between switch pad and chip leg |
| 0 V at both, ~3.3 V at switch pad 2 | switch not closing |
| no 3.3 V at switch pad 2 | `+3V3` feed to that switch open |
| 0 V at switch pad 1, low resistance to `GND` | bridge to ground |

##### 🔑 `row3` is an LED fault with PROVEN-GOOD buttons — and the sketch's LED feedback is what misled it

**All sixteen `row3` steps logged individually and correctly**, each naming only itself, with no
simultaneous pairs. The reported symptom — *"steps 3 and 4 trigger each other, steps 11 and 12 trigger
each other, all other row3 steps dead"* — maps exactly onto the **anode** structure of the LED matrix:

| LED pair | shared anode | LED pair | shared anode |
|---|---|---|---|
| `D1`+`D2` | `/SEG_A` | `D9`+`D10` | `/SEG_E` |
| `D3`+`D4` | `/SEG_B` | `D11`+`D12` | `/SEG_F` |
| `D5`+`D6` | `/SEG_C` | `D13`+`D14` | `/SEG_G` |
| `D7`+`D8` | `/SEG_D` | `D15`+`D16` | `/SEG_DP` |

Odd LEDs take cathodes `/DIG_0/1/2`, even LEDs `/DIG_3/4/5` (pad→net, same file). STEP 3 is LED `D14`
and STEP 4 is LED `D13` — **both `/SEG_G`**. STEP 11 is `D6` and STEP 12 is `D5` — **both `/SEG_C`**.
So the two pairs that "trigger each other" are precisely the two LED pairs that share an anode, and the
twelve "dead" steps are the other six `SEG` lines. **Only 2 of 8 `SEG` lines are driving.**

⚠️⚠️ **In TEST 1 and TEST 2 an LED lights only while its OWN button is held, so the two sides are
confounded and a bare *"step N doesn't work"* CANNOT tell them apart.** The serial log is the authority
for the button side: a `DOWN` line is conclusive, and the LED is not evidence at all. Two consequences
that bit this session:

1. A **button** report was really an **LED** fault — the whole of `row3`.
2. ⚠️ **The LEDs at the three dead positions above are UNTESTED, NOT GOOD** — a dead button means that
   LED was never exercised. `row_board_rainbow_test` is the only thing that can clear them.

**Next for `row3`:** `row_board_rainbow_test`, `e` then `a`. Leading candidate is the rig's dominant
fault mode, `U1` pin 19 `V+`, whose first recorded presentation was register corruption / repeating POR.

✅ **The tail discrepancy is explained by the main-board topology.** Read pad→net from
`kosmo-16-channel-sequencer-main-board.kicad_pcb`: the button chain is `J10` → `J9` → … → `J1` →
Teensy (each slot's pad 13 is `SER_IN`, pad 14 is `QH`, and `J1` pad 14 is `/165_QH`). `J10` pad 13 —
the head's `SER_IN` — carries `Net-(J10-Pin_13)`, which lands on **`J12` pad 14**, the unfitted
connector. That is the origin of the dirty-tail prediction. ❓ We observe a **clean** tail, so
something holds that head low, most plausibly a `SER_IN` → `GND` wire moved there per the rule above.
**Not visually confirmed**, but no longer an unexplained contradiction.
#### ✅ The fin 6 → fin 5 link of the '165 chain was open — REPAIRED 2026-12-13

**Status: the human reports it fixed.** ✅ **A loose connector between fin 6's `U3` `QH` and the
connector on the main board.** There was no connection from fin 6 to fin 5 in the 74HC165 chain.
Reported by the human on 2026-12-13. ⚠️ **The repair is the human's. I did not diagnose it and I have
not seen a reading.**

**The net, read from the netlist:** `U3` chip pin 9 is `Q7`, which leaves the fin on `J15` pad 14 as
`165_QH`, and it lands on the next fin's `J15` pad 13, `165_SER_IN`. The button chain runs `J10` →
`J9` → … → `J1` → Teensy, so **fin 6 pad 14 feeds fin 5 pad 13.**

🔑🔑 **A break in a chain link hides every fin BEHIND it, and for the buttons "behind" means the
HIGHER slot numbers.** The data flows from slot 10 toward slot 1, which is the opposite direction to
the MAX7219 LED chain. So an open at fin 6's `QH` makes **rows 6, 7, 8, 9 and 10** invisible at once,
while rows 1 to 5 still read. The blast-radius rule this rig already records for pin 19 therefore
applies to the button chain as well, **mirrored**: a break at slot 1 hides the whole panel, a break at
slot 10 hides one row.

🔑 **A connector can be seated enough to pass the buses and still fail the chain.** On the fin
connector, pads **13 and 14 are the only point-to-point signals** — `165_SER_IN` in and `165_QH` out.
Every other signal on that connector is a parallel bus: power, ground, `/165_CLK`, `/165_SH{slash}LD`,
`/MAX_CLK`, `/MAX_LOAD`. So a partly seated connector fails the chain link **first**, and leaves the
fin otherwise alive — powered, clocked, loading and lighting. ⚠️ **Therefore "the fin works" never
clears its chain link.** The same trap is already on record for the LED side: *"it tested OK
individually" does not clear a board's `DOUT`*.

⚠️⚠️ **THIS CONTRADICTS THE 2026-12-07 LOAD MAP AND THE CONTRADICTION IS NOT RESOLVED.** That map
records rows **9 and 10 reporting correctly** while rows 5 to 8 did not load, and it rests on exactly
that: *"rows 9 and 10 — which sit upstream of all four — report correctly."* Rows 9 and 10 cannot
reach the Teensy through an open fin 6 `QH`. Two readings fit:

1. **The connector came loose after 2026-12-07.** The repair that day fitted patch wires to the
   74HC165 chips of slots 5, 6, 7 and 8, which means fin 6's connector was handled. 🔑 This rig has
   two recorded cases of a fin changing state with no repair, and connector pressure is a known
   mechanism here.
2. **The 2026-12-07 load map was wrong about rows 9 and 10.** That would also undermine the reasoning
   that localised the 64 dead buttons to `~PL`.

❓ **Reading 1 is the more plausible and it is an INFERENCE, not established.** Nobody metered the
link on 2026-12-07.

❓ **Three things are now unknown and the human should answer them before the next repair:**

1. **Do all 160 buttons read now?** The 2026-12-07 entry claims all 160 load. If that claim was taken
   while this link was open, rows 6 to 10 were never proven.
2. **Are the slots 5–8 `~PL` patch wires still fitted?** If the real fault was always this connector,
   those wires may be unnecessary — and `row4`'s patch wire of 2026-12-05 was already removed as
   unnecessary once. ⚠️ **Record removals, not just additions.**
3. **Do `row4` STEP 6 and `row7` STEP 9 still read dead?** Both sit behind fin 6 for `row7`.

✅ **The test that settles all three:** press and **hold** one button on each of rows 6, 7, 8, 9 and
10, one at a time, and read `s` each time. 🔑 **A held button appears in the static `raw=0x....` dump
with no capture window.** ⚠️ **Every negative needs a control press in the same reading** — press a
known-good row 1 button at the same time, because an empty reading and a dead button are
indistinguishable.

#### ⚠️⚠️ A THIRD DEAD BUTTON, AND THE FIRMWARE NOW MASKS IT — panel row 2, step 6 = STEP 22 *(2026-12-28)*

The human reported **panel row 2, step 6** bad and asked for **every input from it to be
disregarded**. That is **step 22** of 128, which the human confirmed.

✅ **`UI::DEAD_STEPS` masks it at the source.** `ReadButtonsRaw()` clears that bit before anything
reads the row, so the button reaches **nothing**: no press, no release, no long press, no entry in
`PressedButtons`, and no note entry gesture. It is dead to every machine and every gesture. The list
is a compile-time array, so another dead button is one number.

⚠️⚠️ **MASKING HIDES A FAULT. A masked button reads as "never pressed", which is exactly what a
broken button reads as.** So:

- ✅ **`i` prints the masked step numbers on its FIRST line**, before anything else.
- 🔑🔑 **THE MASK ITSELF NARROWED THE FAULT. The human reports that ignoring step 22 "helped a lot on
  the playability".** A button that is **simply dead** costs nothing to mask, so an improvement
  proves the button was **generating input nobody asked for** — it reads stuck, or it bounces.
  ⚠️ **That is an inference from the symptom, not a measurement**, but it rules out the plain
  open-circuit case that `row4` STEP 6 and `row7` STEP 9 present.
- 🔑 **It also explains symptoms that were never attributed to it.** A spurious step press in Edit
  mode selects a step, toggles it, and can satisfy the second button of a two-button gesture — the
  copy gesture takes a held step plus a pressed step, so a phantom press on step 22 could copy a
  step with nobody intending it.
- ⚠️ **The fault is still NOT diagnosed at the pin.** ❓ **Nobody has read `s` on it.** The mask makes
  that read impossible from the firmware, so **any diagnosis needs 22 removed from `DEAD_STEPS`
  first.** Steps 17 to 32 are panel row 2, so this button is on the fin in **slot 4**.
- 🔑 **The 16 LEDs share 8 anode `SEG` lines in PAIRS, and buttons have no pair structure**, so a
  pair-shaped symptom would be LED-side, not this. ⚠️ **And a dead button leaves its LED UNTESTED,
  not good** — the button sketch lights an LED only while that LED's own button is held.

⚠️ **`row4` STEP 6 and `row7` STEP 9 are NOT masked.** Those two never read at all, so masking them
would change nothing. ❓ **Whether panel row 2 step 6 is one of those two under a different name is
not established** — `BOARD_NAME` labels POSITIONS, not boards, and this rig has that collision on
record.


#### ✅ `/165_SH{slash}LD` did not reach slots 5–8 — REPAIRED 2026-12-07, 64 buttons recovered

**Status: Validated.** ✅ **The human repaired it on 2026-12-07 with patch wires from the main board to
the 74HC165 chips of slots 5, 6, 7 and 8.** All 160 buttons now load, and the firmware bench run
confirmed it the same day. ⚠️ **Two single buttons stay dead on the whole panel: `row4` STEP 6 and
`row7` STEP 9.** ❓ The record does not hold which main-board pad each wire starts from, how many wires
there are, or whether `U3`, `U4` or both needed one on each fin — **ask before the next repair.**

🔑 **The diagnosis was right and the two continuity readings were never needed.** The load map
localised 64 dead buttons to ONE net and ONE pin per chip, `~PL` / chip pin 1, and a wire to that pin
fixed it. ⚠️ **It does not say WHERE the net broke.** A patch wire goes around the break, so reading A
and reading B below stay unanswered, and the same break can still sit in the main board under slots 5
to 8. The tally stays **7 for 7 a solder joint, never a design fault** — ❓ unless this fault is a
track, which nobody established.

⚠️⚠️ **`row7` STEP 9 is NOT retracted after all.** The retraction below argued that a board which
never loads cannot show one dead input. That argument was correct, but `row7` loads now and STEP 9 is
**still dead**. So it is a genuine button fault. ⚠️ But `row4` STEP 9 is NOT in the human's list of dead buttons, so `U3`
chip pin 6 stands at 1 for 1 — `row7` STEP 9 only. The board changed, not the pin.

⚠️ **`row4` STEP 4 is superseded by STEP 6.** The human names `row4` STEP **6** on 2026-12-07, and
names only two dead buttons on the whole panel. ❓ **I do not know whether STEP 4 was mis-recorded when
it was 6, or whether STEP 4 recovered and STEP 6 is new.** Either reading also makes `row4` STEP 9
pass, which the 2026-12-05 record calls dead. **Inference, not established.** The chip pin for STEP 6
is not identified — read it from the `.kicad_pcb`, not from a pin table, before any rework.

**The original entry follows, for the diagnosis method it records.**

🔑🔑 **Four whole boards' buttons are invisible, and it is one fault class, not 64.** Rows 5, 6, 7 and
8 never present any of their own 16 inputs, yet rows 9 and 10 — which sit **upstream of all four** —
report correctly, and their bits must shift through all four registers to reach the Teensy. So those
chips are **powered, clocked and shifting perfectly.** A `'165` that shifts but never **loads** passes
the upstream stream through untouched while its own parallel inputs stay permanently invisible, and
only one pin controls loading: **chip pin 1, `~PL`, net `/165_SH{slash}LD`.**

**The load map, every row confirmed against a control press in the same reading:**

| Loads correctly | Does NOT load |
|---|---|
| `row1`, `row2`, `row3`, `row4`, `row9`, `row10` | **`row5`, `row6`, `row7`, `row8`** |

✅ **`row4` loads with NO patch wire fitted.** The 2026-12-05 patch (main board `J4` pad 16 → `U3`
chip pin 1) was **removed the same day** — reported by the human 2026-12-06. ⚠️ The 2026-12-05 entry
above records only its addition and must be read with this correction. So `row4`'s own `~PL` path is
genuinely good, and the dead block is **slots 5–8, contiguous**.

❓ **That shape is not yet explained.** Slots 1–4 load and slots 9–10 load, so a single break in a
slot-to-slot run cannot produce it. Either the bus reaches 9–10 by a separate branch and the middle of
the run is broken, or these are **four adjacent fins each with a bad pin-1 joint** — which would fit
this rig's record of 8 faults, 8 solder joints, never a design fault.

✅ **The netlist shows no design asymmetry:** pad 16 of every slot `J1`–`J10` carries
`/165_SH{slash}LD` and pad 15 carries `/165_CLK`, both parallel buses. The fault is physical.

⚠️⚠️ **A DMM CANNOT test this on a live rig.** `~PL` is parked **HIGH** and pulses **LOW** for 5 µs
per ~704 µs frame, so a meter reads ~3.3 V whether or not the pulses arrive. *"Voltage present"*
proves nothing here. Use continuity with the power off, or the logic analyser.

**Two readings settle it** — power off, probing at the chip leg:

| | Reading | Expect |
|---|---|---|
| **A** | main board `J5` pad 16 ↔ `row5` fin's `U3` **chip pin 1** | dead short |
| **B** | main board `J4` pad 16 ↔ main board `J5` pad 16 — straight across the boundary | dead short, same bus |

A open + B short ⇒ the fault is each fin's **own** path (connector or row-board copper); four separate
fixes. A open + **B open** ⇒ **the main-board bus is broken between slot 4 and slot 5**, and one repair
restores rows 5–8 at once. A short at A ⇒ the hypothesis is wrong.

⚠️ **SUPERSEDED 2026-12-07 — the retraction was wrong. `row7` loads now and STEP 9 is still dead. See the resolution at the head of this entry.** This RETRACTS `row7` STEP 9 as a separate button fault and kills the "`U3` pin 6 is 2 for 2"
pattern.** `row7` never loads, so its STEP 9 could not have registered whatever its switch and `U3`
pin 6 are doing — the earlier entry read a whole-board load failure as one dead input. `U3` pin 6
stands at **1 for 1** (`row4` STEP 9 only). `row4` STEP 4 and STEP 9 remain genuine faults, because
`row4` loads.

🔑 **The bench technique that made this provable: press and HOLD, then read `s`.** Three separate
`serial_monitor_start` captures came back empty because the 300 s session expired between the
instruction and the presses, and **an expired window is indistinguishable from a dead button.** A held
button appears in `s`'s static `raw=0x....` dump with no timing window at all, and holding the control
and the suspect **simultaneously** puts both in one reading: `row3 raw=0x8000 … down: step1/SW16`
beside `row7 raw=0x0000 … down: none` settled `row7` in a single line. ⚠️ **Every negative result
needs a control press in the SAME reading** — two captures this session produced a plausible negative
with a silent control and had to be discarded.
logs. Partial coverage is not a panel validation.

#### ✅ `row8` validated — three fins on one chain (2026-10-21)

**Status: Validated.** `row8` passes all four tests of the refactored sketch — `o`, `a`, `e` and `r` —
on the three-fin rig. This supersedes the
[2026-10-20 "Executed — awaiting validation" banner](#-second-fin-on-the-chain--executed-awaiting-validation-2026-10-17) and closes the
row attribution it left open.

**The fault was `U1`'s `SEG_A` leg, and it broke off the chip.** The human soldered to the stub that
was left rather than replacing the chip, and the pair came up.

**The running fault tally, which is the useful part.** Five faults found on this rig, and
[the "it has always been a solder joint" rule](#-row-board-bring-up--validated-2026-10-14) is 5 for 5 —
not once a design fault. But they split into two populations, and conflating them would misdirect the
inspection pass on the remaining fins:

> ⚠️ **The count below is the 2026-10-21 state. It is now SEVEN, still 7 for 7 a solder joint**
> — `row7`'s `/DIG_3` pad 7 (2026-11-15) and the position-1 fin's reflow (2026-11-22, ❓ **pin not
> recorded — it should be**). The per-pin pattern is in
> [the reflow entry](#-the-unstable-fin-was-reflowed-and-now-works--2026-11-22--it-was-pin-19).
> The two-population split below still holds and is still the point of the table.

| Fault | Board | Class |
|---|---|---|
| `D2` green/blue cathode bridge | `row10` | **LED pad** — the 0.20 mm gap |
| `U1` pin 19 `V+`, resistive | `row9` | **Hand-wired chip leg** |
| `U1` pin 6 `/DIG_2`, open | `row9` | Solder, ⚠️ leg-vs-board-side [never recorded](#fault-2--pin-6-dig_2-open-red-missing-on-the-odd-columns) |
| `U1` `SEG_A`, **leg broke off** | `row8` | **Hand-wired chip leg** |
| 🔑 `U1` **pin 19 `V+`, bad joint** — found 2026-11-10 | the dark fin — the "sixth fin", ❓ **no `rowN` designator anywhere** | **Hand-wired chip leg** |

So: **three certain chip-leg faults, one LED pad bridge, one unclassified.** Both inspection passes
this document already asks for are now earned by evidence rather than by caution — pads 3–4 of every
even column, *and* every one of `U1`'s 24 legs.

🔑 **Pin 19 `V+` is now 2 for 2, and it was falsely cleared both times.** On `row9` a ✅ row reading
*"`V+` … confirmed by the human; rail measured 5.2 V"* had to be struck out. On the dark fin it was
written off as *"largely eliminated"* from a behavioural symptom, and the pin 19 continuity-plus-press
check that
[`16-channel-sequencer-dark-fin-diagnosis.md`](16-channel-sequencer-dark-fin-diagnosis.md#step-2c--the-two-checks-a-pin-9-referenced-reading-does-not-cover)
specifies was never run. ⚠️ **Treat pin 19 under load as the first measurement on any dark fin**, and
see [the correction in that
doc](16-channel-sequencer-dark-fin-diagnosis.md#-correction-2026-11-10--the-fault-was-pin-19-and-this-doc-argued-its-way-past-it)
for how an inference came to cancel a written check.

❓ **Open: the dark fin has no designator.** This tally is per-board and that fin is referred to only
as "the dark fin" throughout its diagnosis, and as "a sixth fin" above. It needs a `rowN` name before
it goes on the panel, or the fault history cannot follow the board.

✅ **CLOSED 2026-11-22: the total is TEN, settled by the build.** All ten row boards are built, all
ten are fitted to the main board, the sketch is at `CHIPS = 10`, and `o` `c` `r` `e` `a` all pass —
so ten *built* and ten *fitted* now agree with [Board Inventory](#board-inventory)'s long-standing
*Row | 10* and with the main board's ten fin connectors. **The "fifteen more to populate" reading,
which implied sixteen, was wrong** and is corrected in the dark-fin doc. The two things that scaled
with this number — inspection-pass scope and the power budget (~0.96 A at `0x08`, ~1.80 A all-white
at full) — are now fixed. The history below is kept for the reasoning; read
[TEN fins](#-ten-fins--all-ten-built-and-fitted-five-tests-pass--2026-11-22) for current state.

❓ ~~**Open: the TOTAL fin count does not agree across the docs.**~~ Partly resolved 2026-11-10 — **six
fins are built and individually LED-tested**, which matches this document's "a sixth fin". ⚠️ **Updated
2026-11-17: the sketch is now `CHIPS = 9`** (`row1`–`row9`), raised at the human's request after a new
fin was added at chain position 9, **with a tenth expected**. So nine fins are *cabled* but only six
are *validated* — **fins 7 and 8 were dark and undiagnosed at eight fins** (see
[eight fins — raised, fins 7 and 8 dark](#-eight-fins--raised-2026-11-15-row7-repaired-row8-open)), `row7`'s
`/DIG_3` was then repaired, and **fin 9 has never been run at all**. ~~`CHIPS = 9` is the current build
truth~~ — **superseded 2026-11-22: `CHIPS = 10`, and ten fins have passed `o` `c` `r` `e` `a`.** Six
remained the *fully* validated figure (all nine commands) until that run, and the build/validated
distinction this paragraph makes still applies — it is just one step further on. ⚠️ Adding fin 9
settles nothing about fins 7 and 8 — expect up to **three** dark fins at the far end on first run, and
read them with the last-*n*-dark rule: the last *n* fins dark is **one** fault, at the crossover into
the first dark fin. Work outward from `row1`; fin 9 cannot light through a dead fin 8.

What is still unsettled is how many there are in the end:
`README.md` said *"3 of 10 row boards"* (so 6 of 10 built now, 9 cabled), while
[`16-channel-sequencer-dark-fin-diagnosis.md`](16-channel-sequencer-dark-fin-diagnosis.md) says
*"fifteen more to populate"*, which implies sixteen. The human's "eventually will be 10" on 2026-11-17
is the strongest signal yet for **ten**, but it is a remark about the fins on the bench, not a stated
panel decision, so this stayed ❓ until the build settled it on 2026-11-22. ⚠️ **Recorded rather than reconciled** — the inspection-pass scope
and the power budget both scale with this number (nine fins all-white at the default `0x08` intensity
measure ~0.86 A by the sketch's own figure, ten fins ~0.96 A, and all-white at full brightness is
~1.62 A / ~1.80 A), so it should be settled from the panel design, not from whichever doc is read
first.

✅ **THE `CHIPS = 8` CEILING HAS BEEN LIFTED, 2026-11-17 — `target` is now `uint16_t` and the new
ceiling is 16.** This was a real code change, not a constant bump, and it is worth recording why: the
`target` row-select bitmask carries one bit per board, so as a `uint8_t` 8 was the last value that
fitted — the mask was `0xFF` with no room left. `(1 << CHIPS) - 1` was correct at 8 only because
`CHIPS` promotes to `int` before the shift (`1 << 8` = 256, less 1 = 255, which fits the byte exactly).
**At `CHIPS = 9` that expression yields 511, which would have truncated to `0xFF` and left the ninth
fin unaddressable** — no warning, no compile error, and the existing `static_assert`s (which check
`BOARD_NAME` and `PANEL_ROW` lengths only) would have passed happily on that build. Widening `target`
is what made the ninth fin addressable. ⚠️ **The tenth fin therefore needs no type change** — only
`CHIPS`, one `BOARD_NAME` entry and one `PANEL_ROW` entry, all three enforced by the
`static_assert`s. ✅ **Confirmed 2026-11-22: that is exactly what the tenth fin cost.** The sketch is
at `CHIPS = 10` with `target` still `uint16_t`, the mask is `0x3FF`, and all ten fins are addressable
— the prediction held. ⚠️⚠️ **A seventeenth fin would hit the same silent failure again** and needs
`target` widened to `uint32_t` first; nothing in the sketch catches it. **With the panel settled at
ten there is now six fins of headroom and no reason to go near it** — but the ceiling stays recorded
because the step-settings display chain is a *separate* six-chip chain, and anyone merging the two
would be writing a 16-chip frame.

✅ **Audited against the hardware 2026-11-17, and one earlier claim in this document was wrong.** An
earlier revision said the `uint8_t pos` in test `r` "shares that ceiling exactly" at 16. It does not —
**`r` is clean to 15 fins, not 16.** Storing `pos` is fine at 16 (`15 × 16 + 15` = 255, exactly full),
but the colour index is `WHEEL[(uint8_t)(pos + 6 - phase) % 6]`, and that cast wraps mod 256, which is
not a multiple of 6. The sum must stay below 256, so `16 × CHIPS + 5 ≤ 255` gives **`CHIPS ≤ 15`**. At
16 fins the last LEDs of the last row take a wrong colour at some phases. ⚠️ **Cosmetic and demo-only**
— `r` makes no hardware claim, and the real wall is `target` at 16, where a fin becomes
*unaddressable* rather than merely mis-coloured. Neither limit is anywhere near nine or ten fins
(max `pos` 143 and 159).

**The two real limits, then:** `target` → **16 fins** (functional; a fin past it is silently
unaddressable) and `pos` in `r` → **15 fins** (cosmetic, demo only). Everything else in the sketch —
the `int8_t` frame loop (good to 127), the `uint16_t` chase position (4095), every array, every
`uint8_t` loop counter against `CHIPS` — clears 16 with room to spare.

**Verified on the bench at `CHIPS = 9`, not inferred:**

| Test | Result | What it rules out |
|---|---|---|
| `i` | `target mask=0x1FF`, nine rows listed, `[8] row9` marked targeted | The default all-rows mask reaches the ninth fin |
| `n9` | `target mask=0x100`, `row9` the **only** row targeted | 🔑 The decisive one. Under the old `uint8_t`, `1 << 8` = 256 truncates to **0** — mask `0x0`, nothing targeted. A working `n9` cannot happen on a narrow mask |
| `n10` | `row must be 1..9` | The bounds check derives from `CHIPS`, so there is no silent out-of-range select |
| `o` | Rows 1–8 lit one by one in order, `row9` dark | Nine slots are emitted in correct panel order; frame alignment is right at 18 bytes |

⚠️ **A leg soldered to its own stub is a new reliability
class, not just another repair.** It carries less copper than a wetted leg and is the kind of joint
that survives a bench and fails in a flight case, so it is a direct input to
[open item #14](#open-items): the question there is not "can 16 chips be hand-mounted" but "are the
joints robust enough to gig", and this one should be treated as a known weak point on `row8` — worth a
dab of epoxy as strain relief and worth re-running `a` on `row8` after the fin is handled or installed.

**What `o` settled, which was the open question of the 2026-10-20 banner.** The rows light top to
bottom in order, which reads two independent facts off the cable at once rather than taking them from
the human's description:

| Fact | Now | Previously |
|---|---|---|
| Chain order | `Teensy → row8 → row9 → row10` — **read off the cable** | Stated, not verified |
| `PANEL_ROW = {0,1,2}` — chain order equals panel order | **Confirmed.** `row8` is both the near chip and the top row | Stated, and this rig has had the two disagree before (see [the `row9`/`row10` swap](#-solved--row9-was-two-bad-solder-joints-and-one-is-still-open-2026-10-19)) |
| Both `MAX_DOUT` crossovers, `row8`→`row9` and `row9`→`row10` | **Working.** One row at a time means each chip is individually addressable, so no slot is paralleled | One crossover proven, the second untested |
| A 3-chip cascade — `CHIPS × 16` bits, far slot first, one `LOAD` pulse | **Validated at `CHIPS = 3`** | Validated at 2 |

🔑 **`o` lighting rows in order is the test that cannot be faked by the wrong cable**, and it replaces
both of the old diagnostic modes (`z` chain test, `y` slot probe) with one observation. A
straight-through ribbon parallels the `MAX_DIN` pins, so every chip latches the same last 16 bits and
the rows light *together*; the boot-time `DISPTEST` lights both cables' worth too. Order plus
exclusivity is the whole proof.

⚠️ **Not validated by this run, and worth keeping off the ✅ list:**

- ❓ **The pair→bit *ordering* for pairs 3–7.** All eight `SEG` nets now certainly conduct — `o` lights
  all 16 columns on each row — but conduction is not order. The only test here that distinguishes
  one column from another is `r`, and `PAIR_BIT` being right is inferred from the rainbow reading
  left to right on the eye. That is [the moving-pattern trap](#-a-rainbow-chase-is-the-wrong-colour-test)
  this document has already been caught by twice, and the `b` pair walk that *would* settle it was
  removed in the refactor. **`PAIR_BIT` stands as schematic-derived-and-corroborated for pairs 3–7,
  not bench-validated.** ✅ **A test for it now exists** — see
  [the `c` chase](#-a-fifth-test-added-the-c-chase--executed-awaiting-validation-2026-10-21), added
  the same day. Running it closes this.
- ❓ **`row9`'s outstanding red-plane check.** [Fault 2](#fault-2--pin-6-dig_2-open-red-missing-on-the-odd-columns)
  is reflowed and still owes an `a` run across all eight odd columns. `a` passed on this rig and its
  default target is all three boards, so this is *probably* covered — but whether it was run with the
  target at `nb` or narrowed to `row8` is not recorded, and a ✅ taken from that assumption is exactly
  [the inference-is-not-a-tick mistake](#-solved--row9-was-two-bad-solder-joints-and-one-is-still-open-2026-10-19)
  that cost two sessions here. One `nb` + `a` run, 14 seconds, names it properly.
- ✅ **`row8`'s `SW1`–`SW16` and its 74HC165 chain — CLOSED 2026-10-24.** The rainbow sketch touches no
  '165 signal, so this was open at the time of writing. Two corrections since: `row8` **does** have its
  switches fitted (the "no switches fitted" line here was stale, carried over from the rainbow sketch's
  help text, and **was reasoned from once and produced a wrong diagnosis**), and `row8`'s buttons now
  read correctly once `+3.3 V` reached `J15.12`. The three-fin `/165` chain — a *second* crossover
  running the opposite way to the LED one (`J15.14` `165_QH` → next fin's `J15.13` `165_SER_IN`) — is
  therefore exercised across **three** fins, up from two. See
  [`row8`'s buttons and the +3.3 V fix](#-row8s-buttons-work--the-33-v-pin-was-the-whole-story-2026-10-24).
- ✅ **`J15.12` (+3.3 V) wired on the bench rig — 2026-10-24.** Teensy `3V3` → each fin's `J15.12`. The
  [pad 10/12 hazard](#-row-board-bring-up--validated-2026-10-14) is now live rather than avoided, and
  **the mitigation is still unspecified and still a human decision** — wiring it does not close that.

**Where the build stands: 3 fins of 10 validated, 7 to populate.** Each of the three took a solder
fault to find, so budget one fault per fin rather than treating `row8` as the last of them.

##### 🔶 A fifth test added, the `c` chase — Executed, awaiting validation (2026-10-21)

**One LED lit, everything else dark, 100 ms per LED, sweeping panel order** — row 1 step 1 at the left
through step 16, then the next row, 48 positions and ~4.8 s a lap. White, so all three dies of that one
LED are driven. It obeys the row select, so `n2` chases `row9` alone in 1.6 s. Compiles for Teensy 4.1
(17 KB flash); **not yet run on hardware.**

🔑 **It is not a demo, and it is the only one of the five that lights columns individually.** That
gives it two diagnoses nothing else on this rig can reach:

| Observation | Diagnosis | Why no other test sees it |
|---|---|---|
| Dot **jumps** within a row instead of sweeping | **`PAIR_BIT` order is wrong**, and the order the dot visits reads out the real mapping | `a`, `o` and `e` light every column at once, so column *order* is invisible to all three. This is the [pairs 3–7 gap](#-row8-validated--three-fins-on-one-chain-2026-10-21) the dropped `b` pair walk used to cover — now per LED rather than per pair |
| **Two** LEDs light together | Two adjacent pads **bridged** | `a` and `e` light the neighbours anyway, so a bridge between them changes nothing visible. Given [the 0.20 mm cathode gap](#-dig_3dig_4-short-on-the-even-half--found-and-cleared-2026-10-15) already caused one real fault, this is a gap worth having closed |
| One position stays dark | That LED, or its `SEG` stub | `a` finds this too, so here it is corroboration |
| Dot tinted rather than white | That LED's cathode joint | `a` names the primary better; this just spots it |

⚠️ **A single moving dot is not the thing [the rainbow-chase lesson](#-a-rainbow-chase-is-the-wrong-colour-test)
warns about, and the distinction matters.** What made `r` useless as a measurement is that every LED
shows a *different* colour every frame, so there is no reference. `c` holds **one** colour for the
whole lap, so all 48 positions are a reference for each other in time — the question is "did each dot
look the same as the last one", which the eye is good at. It still ranks below `a`, where the
comparison is spatial and simultaneous. **Order of use: `o` → `a` → `e` → `c`.**

**Implementation notes, so the next change does not undo them.** The frame period became
per-mode — `framePeriodMs()`, 100 ms for `c` and 120 ms for everything else. The other four count ticks
of the 120 ms refresh to get their dwell times, so leaving that default alone keeps their validated
timings exactly as they were; `c` advances one LED per frame, which makes the frame period *be* its
dwell time. Each step prints row, step, designator and `SEG` net, so a fault is named off the serial
log rather than counted along the panel by eye — at 10 lines/s that is readable, and it is the
difference between "one near the left is dark" and "`D13`, pair 6, `SEG_G`".

#### 🔑 SOLVED — `row9` was two bad solder joints, and one is still open (2026-10-19)

⚠️ **This block supersedes the 2026-10-17 status below it. Where they conflict, this one wins.**
The 2026-10-17 block is kept because its *reasoning* is still the record of how the fault was
cornered — but two of its ✅ "proven good" rows were wrong, and both were wrong the same way.

**The human found bad solder joints on `U1` pins 5 and 19** (pad→net read from
`kosmo-16-channel-sequencer-row-board.kicad_pcb`: pad 5 = `unconnected-(U1-DIG_6-Pad5)`, pad 19 =
`+5V`). That is **two separate faults on one hand-mounted chip**, and they are not related to each
other:

| Pin | Net | Fault | Status |
|---|---|---|---|
| **19** | `+5V` (`V+`) | Resistive joint — the register-corruption fault | **Executed — awaiting validation** |
| 5 | `DIG_6`, NC by design | Cold joint, electrically harmless | Corroborative only |
| **6** | `/DIG_2` | **Open — red missing on all 8 odd columns** | **Reflowed and fixed on the bench, 2026-10-19 — awaiting the plane walk** |

##### Fault 1 — pin 19 `V+`: the register corruption

🔑 **A resistive `V+` joint is invisible to a voltmeter at the rail and invisible to anything changed
*upstream* of it, but it collapses under the DIG drivers' ~180 mA pulses.** `C1` sits on the **net**
side of the joint, so it cannot hold the die's `V+` up. Below POR the MAX7219 reverts its whole
register file to power-on defaults: `SHUTDOWN`=0, `DECODE`=0x00, **`SCANLIMIT`=0x00 (DIG0 only)**.
That is the entire symptom set, including the parts that defeated every hypothesis:

| Symptom | Why the joint explains it |
|---|---|
| Correct for a moment after `initChip()`/`g`, degrades within seconds | Config lands while the display is quiet; sags once the drivers pulse |
| `SCANLIMIT`, `DECODE` *and* `SHUTDOWN` all seen corrupted | All three at once is a POR, not rare bit errors on one-shot writes |
| Only `DIG_0` scanning → blue-only on odd columns | `SCANLIMIT` at its power-on default — the default was spotted, then blamed on a dropped write |
| "Blinked red, then dark forever" | `SHUTDOWN` at its power-on default |
| **Immune to 5.2 V vs 4.7 V and to 1 MHz → 20 kHz SPI** | **The discriminator.** Series resistance at the leg ignores rail voltage measured upstream and ignores clock rate |
| Flicker + red-only under display test | The heaviest current moment → POR oscillation; `DISPTEST` itself gets reset |
| `autoConfig` (`h`) "self-heals" the board | Re-arming after each POR |
| `DOUT` passes a working chain while the display fails | The logic core draws ~mA and runs through a bad joint |

❌ **So the ✅ row below reading "`V+` … confirmed by the human; rail measured 5.2 V" was wrong, and
it cost two sessions.** A high-impedance meter reads 5 V through hundreds of ohms of cracked joint,
and `DOUT` working proves `V+` is adequate at milliamps, not at 180 mA. **A rail measurement is not a
pin measurement.** The real test is the millivolt drop between the pin-19 **leg** and the `+5V`/`C1`
pad while the board scans.

⚠️ **`h` working is NOT validation.** The 2 s config re-send masks exactly this failure — a repeating
POR is invisible under it. **Validation is `h` OFF, `g` once, stable for 60 s.**

❓ **The `U33` level-shift question is now unproven, not disproven.** `V_IH` = 0.7 × `V+` = 3.5 V
against a Teensy's 3.3 V is still out of spec on paper and the second-diode test never ran. **Keep the
74AHCT125.** Nothing here retires it.

##### Fault 2 — pin 6 `/DIG_2` open: red missing on the odd columns

**Found 2026-10-19 by the `m` intensity ramp: every other LED on `row9` stayed dark under all-red, and
under white those same LEDs show CYAN instead of white.** Confirmed by the human as the **odd**
designators, `D1 D3 D5 … D15`.

🔑 **Cyan is the diagnosis, not a second symptom.** G and B reach that half, R does not — and red on
the odd columns is `DIG_2` alone. Two eliminations make it certain:

- **Not a SEG line.** A SEG line carries a column *pair*, so a SEG fault kills two **adjacent**
  columns. Alternating columns can only be a DIG line, because the DIG lines are the only thing that
  distinguishes the two halves of every pair.
- **Not a register.** `SCANLIMIT` trims a **contiguous** range upward from `DIG0`, so it can never
  remove `DIG_2` while `DIG_3`–`DIG_5` still scan. No register value can produce this. **It is
  wiring.**

**`U1` pin 6, the leg immediately beside pin 5** — one of the two joints already found bad on this
chip. Meter it with power off: pin 6 **leg** → `D1`'s red cathode pad, against the same reading on
`row10`. Leg-to-pad open while pad-to-pad along the net is good ⇒ joint, not trace.

✅ **FIXED on the bench, 2026-10-19** — a bad solder joint, as diagnosed. The human reports it as a
joint **on the board**; ⚠️ *whether that was the pin-6 leg itself or a pad/via further along `/DIG_2`
is not recorded here, and it matters for the build check on the remaining fins — chip-leg wetting and
a board-side break call for different inspection.* **Still to run: `p` (all six planes) and `a`
(every die) to confirm the red plane is back across all eight odd columns.**

❌ **So the ✅ row below reading "All 6 `DIG` planes — red, green *and* blue all seen" was also
wrong**, and wrong the same way: inferred from colours seen during the register chaos, never walked
plane by plane. The red in "blinked red" and "all green, then red" was `DIG_5` on the **even**
columns. **`p` is the test that would have caught this on day one** — it puts 0xFF into one digit
register at a time and names the plane and the columns to expect.

🔑 **The general lesson, and it is the same one twice: a ✅ derived from an inference is not a ✅.**
Both bad rows were conclusions about a *specific pin or plane* drawn from a *whole-board* observation.
Pin 19 was ticked off from a rail reading; the DIG planes were ticked off from colours appearing
somewhere. Neither pin nor plane was ever addressed on its own.

⚠️ **The `r` rainbow hides this fault, by construction** — every LED differs every frame, so a dead
die or a missing plane disappears into the chase. Same trap as
[the rainbow-chase note](#-a-rainbow-chase-is-the-wrong-colour-test), now with a second instance to
its name. `a`, `w` and `p` judge the hardware; `r` is for looking at it.

##### Button test extended to two rows — Executed, awaiting validation (2026-10-19)

> ⚠️ **SUPERSEDED 2026-10-24 — the sketch was refactored to two tests and three fins.** The rig map
> is now a single `BOARDS` const plus `FIRST_ROW`; the hand-written `BOARD_NAME`/`BTN_TO_LED`/
> `PANEL_ORDER` arrays are gone, and the opposite-direction button chain is one `BUTTON_CHAIN_REVERSED`
> flag. The `t` verdict table at the end of this section **was wrong** and is corrected in place below.
> See [`row8`'s buttons and the +3.3 V fix](#-row8s-buttons-work--the-33-v-pin-was-the-whole-story-2026-10-24).
> The electrical facts in this section — both crossovers, the `J15` corrections, the `LOAD`-high fix —
> still hold.

`tests/row_board_button_test/` now reads **both** fins. Two independent changes, and a third that
was overdue:

| Change | Why |
|---|---|
| MAX7219 side became a **cascade** — `CHIPS × 16` bits under one `LOAD` pulse, far slot first | The old single 16-bit write leaves the data in the near chip and shifts garbage into the far one. Ported from the rainbow sketch **including the `LOAD`-high `delayMicroseconds(1)` fix**, which this sketch did not have |
| '165 side became a **32-bit read** | Board-major, near board first: near `U3` (`BTN_7`→`BTN_0`), near `U4` (`BTN_15`→`BTN_8`), then the far board's two. The far board's bits are simply the next 16 clocks |
| ⚠️ **Every `J15` number in the sketch header was corrected** | It carried the CCW numbering. Old → real: 3→5, 4→7, 17→8, 7→13, 8→15, 13→16, 15→12. The holes were right, so the 2026-10-15 result stands — but following the old written list on a *new* rig would put +3.3 V on `165_CLK` and tie `MAX_CLK` to GND |

🔑 **The `/165` board-to-board link is a SECOND crossover, and it runs the opposite way to the LED
one.** `J15.14` (`165_QH`, out) → next board's `J15.13` (`165_SER_IN`, in), because the LED chain is
*driven by* the Teensy while the button chain is *read into* it. Both are correct; they are not
inconsistent. **This link has never been exercised** — before 2026-10-17 the far fin had no buttons
fitted at all.

⚠️ **The far board's `J15.13` must go to GND.** It is the head of the chain; floating, it shifts noise
into that board's `U4` and reads as random presses.

**New `t` chain probe — the button equivalent of the LED test's `z`, and it needs nothing pressed.**
It clocks **16 bits past the end of the chain** and prints them. Those bits come from whatever feeds
the head, which the wiring list grounds:

| `t` shows | Verdict |
|---|---|
| Far half 0s, tail 0s | ⚠️ **CORRECTED 2026-10-24 — this row used to read "Chain complete, head grounded, correct length". It cannot mean that.** It means only that the head is held low rather than floating. A chain that is physically **shorter** than the sketch believes reads identically — zeros in the data *and* the tail — because the previous rig's `SER_IN` → GND was never moved to the new head fin. Only an **edge** from a fin proves that fin is on the chain |
| Tail all 1s | Far board's `J15.13` not grounded |
| Far half **and** tail all 1s | Nothing drives the near board's `J15.13`: crossover open, far board has no +3.3 V (meter `J15.12`), or its `J15.13` floats |
| Far half changes on a **near**-board press | The halves are swapped — `DATA` is on the other board than the sketch's `BOARD_NAME` says |

**Rig map is three explicit arrays**, because a fin's place on the LED chain and on the button chain
are set by two different cables: `BOARD_NAME` (button index → label), `BTN_TO_LED` (button index →
MAX7219 index) and `PANEL_ORDER` (panel top-to-bottom → button index). Compiles clean for Teensy 4.1.

🔑 **Bench result: the two chains run OPPOSITE ways on this rig — SETTLED 2026-10-19, and the
identification scaffolding has been removed.** It took **two** observations, because neither pins it
down alone — "press one row, the other lights" is produced just as well by a reversed LED cable as by
a reversed button cable:

| # | Observation | Config at the time | What it establishes |
|---|---|---|---|
| 1 | Pressing `row9` lit `row10` | names `{row10, row9}`, `BTN_TO_LED` `{0,1}` | One of the two chains is reversed. **Which one: not determined** |
| 2 | Pressing `row10` logged as `"row9"` | names `{row9, row10}`, `BTN_TO_LED` `{1,0}` | `row10` is read **first** ⇒ `row10` is button index 0 |

Feeding 2 back into 1: `row9` is button index 1, it lit LED chip 1, and what lit was `row10` — so
**LED chip 1 is `row10`** and the LED cable runs `Teensy → row9 → row10`.

| Chain | Index 0 | Index 1 |
|---|---|---|
| '165 button (read order) | **`row10`** — `DATA` off its `J15.14` | `row9` |
| MAX7219 LED (near → far) | **`row9`** — `DIN` into its `J15.5` | `row10` |
| Panel, top to bottom | `row9` | `row10` |

✅ **Confirmed by the working pairing, not by inference alone:** `BTN_TO_LED = {1, 0}` with the labels
above makes every press light its own row, which can only hold if MAX7219 chain index 0 is `row9`.

⚠️⚠️ **This contradicted what this doc and the rainbow sketch both recorded** ("index 0 = nearest the
Teensy", labelled `row10` near / `row9` far). **The rainbow sketch has been corrected to match** —
`BOARD_NAME` swapped, `PANEL_ROW` now `{ 0, 1 }`, wiring list redrawn `Teensy → row9 → row10`. Left
stale, its "one long rainbow" would have started on `row10` and run the wrong way. `z` re-reads the
cable at any time: it lights one board at a time and names the index.

🔑 **The row name in the log, not the LEDs, is what told the two reversals apart.** With the pairing
right, a wrong *name* means the button-chain labels are swapped — two independent facts, and the LEDs
can only speak to one of them. The runtime toggles that settled it (`j` reverse the pairing, `u` swap
the labels) are **gone as of 2026-10-19 at the human's request**: the answer lives in
`BOARD_NAME` / `BTN_TO_LED` / `PANEL_ORDER` and nowhere else. If it ever moves again, each is one
line — change the constant rather than reintroducing a toggle.

⚠️ **Neither order matches the real module**, where the step-settings board heads the button chain and
feeds row10 → row9 → Teensy. Both constants need revisiting in situ.

❓ **Still open on `row10` from 2026-10-15, and the sketch names it at boot so it is not re-chased:**
`SW1` reads permanently pressed (`BTN_0` high), `SW2` never reads (`BTN_1` low). Cause never
established; panel alignment was the leading suspect.

##### 🔶 "A pressed button is not released in software" — one defect fixed, one hypothesis open (2026-10-19)

**Reported on the bench: a press sometimes stays down in software, and the human has confirmed the
switches themselves do release.** Two causes, and they compound — the software one makes the hardware
one worse *and* harder to see, so it is fixed first.

✅ **Defect, fixed: the debounce was per-WORD, not per-BIT.** The sketch required every bit on every
board to agree four polls running before accepting *any* transition. **On a 32-input chain, one noisy
input therefore blocks all 32 buttons — releases included.** The press gets through in a quiet moment
and the release never does, which presents exactly as the reported symptom while every switch is
perfectly fine. It was survivable on 16 inputs, which is why the 2026-10-15 run did not show it, and
it is not survivable on 32. Each bit now integrates on its own, and the counter resets whenever a
sample agrees with the accepted state, so noise can only ever **delay** a real change, never invent
one. ⚠️ **This is a finding about the test sketch, not about the boards** — the module firmware must
debounce per bit for the same reason, across all 176 inputs.

✅ **The remaining half was SOLDER, and it is fixed (2026-10-19).** The human reports all solder
issues on the fin cleared and the buttons working. **So LED crosstalk was never demonstrated on this
rig** — it stays a design concern for the remaining fins, not an observed fault. ⚠️ The RC caps
[the DIG/SEG routing note](#-digseg-routing-changes-with-the-current-direction) asks for are still
**absent from the schematic** (the row board carries `C1` and three 100 nF decouplers and nothing
else); that decision is still open on its own merits, now without bench evidence either way.

🔑 **`z` remains the test if it ever recurs: hit it while a button is stuck.** Blanking the display
breaks the feedback loop — releasing the instant the LEDs go dark is crosstalk, still stuck with the
display off is not.

🔑 **The per-bit debounce fix stands on its own regardless**, and it is the part that generalises:
whole-word debounce is a latent defect on any wide '165 chain, and the module has **176 inputs**.

**Removed at the human's request once the solder was fixed:** the 2.5 s stuck-press hint, which had
become a nag with nothing left to find. The `held <n> ms` print on every release is kept — it is a
plain measurement rather than a prompt, and bounce duration is worth seeing.

##### ✅ `row9` steps 6 and 7 — solder, fixed 2026-10-19

**After the per-bit debounce fix the symptom survived and localised: `row9` step 6 and step 7 "are not
always releasing".** Two *adjacent* positions, which is the useful part — it rules out anything
chain-wide.

| Panel step | `SW` | `BTN_` | `U4` pin | Pull-down | LED |
|---|---|---|---|---|---|
| **6** | `SW11` | `BTN_10` | **13** | **`R11`** pad 1 | `D11` |
| **7** | `SW10` | `BTN_9` | **12** | **`R10`** pad 1 | `D10` |

Pad→net read from `kosmo-16-channel-sequencer-row-board.kicad_pcb`: `R10` pad 1 = `/BTN_9`,
`R11` pad 1 = `/BTN_10`, pad 2 = `GND` on both. **`U4` pins 12 and 13 are adjacent legs, and `R10`/`R11`
are adjacent parts** — so a single assembly defect can hit both, which two independent faults cannot
easily explain.

❓ **Leading candidate: an open or missing 4K7 pull-down (`R10`, `R11`).** With the pull-down open the
`'165` input **floats** once the switch opens, and a CMOS input holds its charge — so the bit keeps
reading pressed and releases on its own after a long, variable delay. That is precisely "not
*always* releasing" rather than "never releasing", and it is why the `held <n> ms` print is the
discriminator:

| Reading | Verdict |
|---|---|
| Tens of ms | Normal |
| Seconds, finger already off, clears by itself | **Floating input** — meter `R10`/`R11` ≈ 4.7 kΩ to GND |
| Clears the instant `z` blanks the display | LED crosstalk, not the pull-down |
| Clears only when the button is nudged | Mechanical — the actuator. **Same story as `row10`'s `SW1`/`SW2`**, where panel alignment was the suspect, and that was also an adjacent pair |
| Pressing step 5 or 8 drags 6/7 down with it | Partial bridge between `U4` pins 12/13, or between the `BTN_` nets |

✅ **Resolved: a solder fault, found and fixed on the bench.** ⚠️ **Which** of the candidates it was
is not recorded here — the human reports "all solder issues are fixed" rather than a specific pad, so
the `R10`/`R11` pull-down theory above is **unconfirmed, not vindicated.** That matters for the
remaining fourteen fins: four distinct faults on `row9` (`U1` pins 5, 19, `/DIG_2`, and this pair) is
a process signal, and knowing whether it was chip legs, resistor pads or switch pads is what would
tell you where to inspect on the next one. Worth capturing next time one is populated.

##### `r` is now one rainbow across both fins (2026-10-19)

**Changed at the human's request: `r` used to lay the wheel over `D1`–`D16` and give every board the
same pattern, which read as two copies.** It now walks **32 panel positions, `row9` step 1 →
`row10` step 16**, continuous across the join. Two orderings had to be applied, and missing either
one makes the result look like a mapping bug rather than a pattern choice:

| Axis | What it must use | Why |
|---|---|---|
| Within a row | panel **step** via `stepToCol()` | `D16` is step 1 at the **left**. The old code used the raw designator index, so the wheel ran right-to-left |
| Between rows | new **`PANEL_ROW[] = {1, 0}`** | `row9` is the **far** chip (index 1) and the **first** row on the panel — chain order is the reverse of panel order |

Position is absolute, computed from the panel row rather than from how many boards are targeted, so
`n1`/`n2` change which row lights without changing any LED's colour. `PANEL_ROW` and `BOARD_NAME` are
now the only two things in the sketch that know the physical arrangement. Compiles clean for Teensy
4.1. **Executed — awaiting validation.**

#### 🔶 END-OF-DAY STATUS 2026-10-17 — read this before the sections below

⚠️⚠️ **SUPERSEDED by [the 2026-10-19 block above](#-solved--row9-was-two-bad-solder-joints-and-one-is-still-open-2026-10-19).**
Two ✅ rows in the table below are **wrong** — `V+` and the six `DIG` planes. Read the block above
first; this one is kept for the reasoning, not for its conclusions.

⚠️ **The sections that follow were written as the session progressed and contain hypotheses that were
later disproved.** This block is the accurate state. Where they conflict, this one wins.

**`row9` is built, on the bench, and NOT working. The fault is not located.**

✅ **Proven good on `row9` — do not re-test these:**

| Proven | By |
|---|---|
| `DIN` in, `CLK` in, shift register, `DOUT` out | Chain swap: with `row9` **first**, `row10` lit correctly |
| All 8 `SEG` lines | All 16 LEDs lit under display test |
| ~~**All 6 `DIG` planes**~~ ❌ **WRONG** | ~~Red, green *and* blue all seen on odd columns; an "all green, then red" moment included the even columns~~ — **`DIG_2` is OPEN** (pin 6), found 2026-10-19. The red seen was `DIG_5` on the even columns. Inferred from colours appearing somewhere, never walked plane by plane with `p` |
| ~~`V+`~~ ❌ **WRONG**, both `GND` pins, decoupling (`C1` 10 µF + 100 nF) | ~~Fitted and confirmed by the human; rail measured 5.2 V~~ — **pin 19 was a resistive joint**, found 2026-10-19. A rail reading is not a pin reading; a meter reads 5 V through a cracked joint |
| **No shorts between any adjacent `U1` legs** | Human checked every adjacent pair with a meter |

🔑 **So the LED matrix, the solder on the LED side, and the chip's data path are all fine.**

❌ **Retired hypotheses — all disproved. Do not re-chase:**

| Retired | Disproved by |
|---|---|
| `row10` `U1` pin 24 / `MAX_DOUT` joint | Chain swap — both boards' `DOUT` carried a working chain |
| 5 V supply / brown-out | Moving from the Uno to a 4 A PSU changed nothing |
| Local decoupling missing | Present and verified |
| Burned `DIG` drivers (heat damage) | All six planes have since been seen working |
| Solder bridges on `U1` | All adjacent legs checked, none shorted |
| ~~Counterfeit chip~~ | **Already resolved long ago — [see the resolution](#-footprint--the-ordered-boards-do-not-match-the-chips-in-hand). Should not have been raised; the parts are known-good HGSEMI.** |

🔑 **The actual symptom, stated precisely:** `row9` works **correctly for a moment** immediately after
`initChip()` or `g`, then **degrades within seconds**. `SCANLIMIT`, `DECODE` and `SHUTDOWN` have each
been seen corrupted. **Only ever pure colours appear — never yellow, cyan, magenta or white** — which
means only one digit register holds data at a time, i.e. frames are being dropped or mis-latched.

⚠️ **It is immune to everything tried:** Uno vs 4 A PSU; V+ 5.2 V vs 4.7 V (one diode); SPI clock from
1 MHz down to 20 kHz. **And `row10` is unaffected on the identical rig, leads and Teensy.**

✅ **One real bug found and fixed (but it was NOT the cause).** `maxFrame()` raised `LOAD` and the next
frame pulled it low again tens of nanoseconds later, with no guaranteed minimum `LOAD`-high time, so
back-to-back frames could be dropped. Fixed with `delayMicroseconds(1)`. Worth keeping — a dropped
config frame is permanent because nothing rewrites it — but `row9` still fails with it in place.

❓ **Not yet tested — start here next session, cheapest first:**

1. **A SECOND series diode** on `row9`'s V+. ⚠️ **The level theory was never properly tested:** one
   diode gave V+ = 4.7 V → V_IH = 0.7 × 4.7 = **3.29 V** against a 3.3 V drive, i.e. **10 mV of
   margin — none.** Two diodes give V+ ≈ 4.1 V → V_IH ≈ 2.9 V → ~0.4 V margin, still above the 4.0 V
   minimum. Then `h` (autoConfig off), `g`, watch 30 s.
   ⚠️ **READ THE CONTRADICTION NOTE FIRST (2026-11-08):** this whole calculation rests on
   `V_IH = 0.7 × V+`, which **is not in the datasheet revision held in this workspace** — p.3 of
   `MAX7219.pdf` gives a flat 3.5 V minimum. If the flat figure is the right one, a second diode buys
   **nothing** and this is no longer the cheapest next step. Settle the datasheet revision before
   reaching for the diode. Option 3 (buffer through a 74AHCT125 at 5 V) is unaffected either way, and
   is what the real module does.
2. **Swap `U1` between `row9` and `row10`.** The decisive chip-vs-board test, and the only remaining
   one that cleanly separates them. Fault follows the chip ⇒ chip. Fault stays on the board ⇒ PCB.
3. **Buffer `DIN`/`CLK`/`LOAD` through a 74AHCT125 at 5 V** — the same part as `U33`. This is what the
   real module does, so it is also the test of whether `row9` would simply work once installed.
4. **Take the missing control:** does `row10` *also* flicker and show red-only under display test? That
   was never checked, so `row9`'s display-test behaviour was read as abnormal with nothing to compare
   against.

⚠️ **`autoConfig` (`h`) was left ON at one point as a workaround.** It re-sends the config every 2 s so
the board self-heals and the LEDs can be exercised. **It masks the fault — turn it off before
measuring anything.**

#### 🔶 Second fin on the chain — Executed, awaiting validation (2026-10-17)

**A second row board is built, and it is being tested behind the first rather than on its own.** The
known-good board (`row10`, validated 2026-10-14/15) stays nearest the Teensy and the new board
(`row9`) hangs off its `MAX_DOUT`. Two things fall out of that choice, and both are the point of it:

- **The known-good row becomes the reference for the new one.** With the `a` all-same-colour cycle
  running, the two rows should be indistinguishable at every one of the seven steps. A die that is
  dead, weak or the wrong colour on the new board is read off against sixteen working neighbours
  *and* a validated row directly beside it — which is exactly the comparison that
  [a rainbow chase destroys](#-a-rainbow-chase-is-the-wrong-colour-test).
- **`MAX_DOUT` is exercised for the first time.** It is the one fin signal that
  [the 2026-10-14 run could not reach](#-row-board-bring-up--validated-2026-10-14), because there was
  no second board for it to feed. Every LED that lights on `row9` has had its data clocked through
  `row10`'s MAX7219 and out of `J15.6`.

⚠️ **The board-to-board cable must be a CROSSOVER, and a straight ribbon is actively harmful.**
`J15` is the fin's **only** connector (verified against the row-board schematic — `J15` is the sole
`J` reference on it), so on the bench there is no bus board to do the routing that the bus board does
in the module: slot *n* pin 6 → slot *n+1* pin 5. Plugging `row10.J15` straight into `row9.J15`
pin-for-pin does two wrong things at once:

| Straight-through does this | Consequence |
|---|---|
| Parallels the two `MAX_DIN` pins (5 ↔ 5) | **Not a cascade.** Both chips see the same stream and latch the same last-16-bits of every frame, so both boards show board 1's content and `row9` can never be addressed separately. It *looks* like it works |
| Ties the two `MAX_DOUT` pins together (6 ↔ 6) | Two push-pull outputs driving one node — the failure mode [the one-net-per-hop section](#-chain-links-must-be-one-net-per-hop--erc-will-not-catch-this) exists to prevent. Benign only while both happen to output identical data |

⚠️⚠️ **The pin numbers in [the connector pinout table](#connector-pinout--fin-20-pin-210) do not match
the fabricated boards — found 2026-10-17, and that table's "verified against the netlist" claim does
not hold.** The human caught this while tracing the cable. Read pad→net directly out of both PCB
files, the connector is numbered **odd/even**, not counter-clockwise:

| Pad | Net | Pad | Net |
|---|---|---|---|
| 1 | `GND` | 2 | `+5V` |
| 3 | `GND` | 4 | `+5V` |
| **5** | **`/MAX_DIN`** | **6** | **`/MAX_DOUT`** |
| **7** | **`/MAX_CLK`** | **8** | **`/MAX_LOAD`** |
| 9 | `GND` | 10 | `+5V` |
| 11 | `GND` | **12** | **`+3V3`** |
| 13 | `/165_SER_IN` | 14 | `/165_QH` |
| 15 | `/165_CLK` | 16 | `/165_SH{slash}LD` |
| 17 | `GND` | 18 | `+5V` |
| 19 | `GND` | 20 | `+5V` |

✅ **The fin and the bus board agree pad for pad.** `J15` on
`kosmo-16-channel-sequencer-row-board.kicad_pcb` and `J1` on
`kosmo-16-channel-sequencer-main-board.kicad_pcb` carry identical nets on identical pad numbers, so
**there is no fin-to-slot mating hazard** and nothing needs rewiring. `U1` pin 1 = `/MAX_DIN` and
`U1` pin 24 = `/MAX_DOUT` were confirmed in the same pass.

**Why the single-board tests still passed:** the *physical* layout is the same under either numbering.
Pad coordinates are odd at x = 0 and even at x = 2.54 mm, positions stepping 2.54 mm in y, so position
3 holds `MAX_DIN`/`MAX_DOUT` either way — the CCW reading puts pins 3 and 18 there, the real board
puts pads 5 and 6 there. Only the numbers are wrong, so every bench result recorded against this
connector stands; only the *written* pin numbers need correcting.

✅ **The +3.3 V hazard is confirmed real, and the doc's "hazard does not exist" line was wrong — both
corrected 2026-10-17** once the human supplied a screenshot of the fin silkscreen. `+3V3` is pad 12
with `+5V` immediately beside it at pad 10 in the same row; pad 12's across-the-connector partner is
pad 11, GND, which is the safe direction. The
[pinout table](#connector-pinout--fin-20-pin-210) and
[the bring-up paragraph that closed open item #9](#-row-board-bring-up--validated-2026-10-14) are both
updated. ⚠️ **`J16`, the step-settings connector, is a different pinout and has not been re-checked.**

The cable to make, then:

| From (`row10.J15`) | To (`row9.J15`) | Note |
|---|---|---|
| **6 `MAX_DOUT`** | **5 `MAX_DIN`** | **the crossover — the one net that is not straight through.** Pads 5 and 6 are directly opposite each other at the same position, so on each board this is the adjacent hole straight across the connector |
| 7 `MAX_CLK` | 7 | shared bus, straight through |
| 8 `MAX_LOAD` | 8 | shared bus, straight through |
| 1/3/9/11/17/19 GND | same | all six — both ends and the middle |
| 2/4/10/18/20 +5 V | same | ~360 mA for two boards all-white. Feed both from the bench supply, not `row9` through one thin jumper off `row10` — a brown-out on the far board reads as a dead cascade |
| — | 6 `MAX_DOUT` | **leave unconnected** — end of chain, as `J10.6` is in the module |
| — | 12 +3.3 V | **leave unconnected** — buttons are not wired on the new board. See the hazard note above |

⚠️ **`row9.J15.5` must not also be fed from the Teensy.** That is the same paralleling mistake,
arrived at by adding a wire rather than by using the wrong cable.

**The sketch now drives a chain.** `tests/row_board_rainbow_test/` writes `CHIPS × 16` bits under one
`LOAD` pulse, emitted **farthest chip first** — the bits sent first end up in the far chip. A short
16-bit frame is not an option on a multi-chip chain: it leaves the data in the near chip and shifts
garbage into the rest, which is why per-board writes pad with `NOOP` instead. Useful side effect:
**a full-length frame sent to a rig with fewer boards still works**, because the last board on it
latches the last 16 bits — index 0's — so this is still the right sketch for a lone fin.

### ✅✅ TEN fins — ALL TEN BUILT AND FITTED, FIVE TESTS PASS — 2026-11-22

**Status: Executed; partly validated, then ⚠️ BLOCKED. The panel is complete at ten fins and the LED
side passes five of the nine sketch commands — but it does not STAY passing.** Reported by the human
2026-11-22: all ten row boards are **built**, all ten are **fitted to the main board**, the sketch was
raised to `CHIPS = 10`, and tests **`o` `c` `r` `e` `a` all pass**.

⚠️⚠️ **READ THE OPEN FAULT FIRST: after a few minutes of running, most fins go ALL WHITE and the rest
lose LEDs** — see [the rig degrades after minutes](#-open--the-rig-degrades-after-minutes-most-fins-go-all-white-the-rest-lose-leds-2026-11-22).
**The five passes below are a snapshot of the first seconds, not a steady state**, and they must not be
read as a validated panel.

🔑 **Cause identified the same day: ONE unstable fin, which had been in CHAIN POSITION 1** — the slot
every other fin's data shifts through, so a single bad board there corrupts all ten. It is out, and a
nine-fin long run is confirming it. **Nine fins is therefore the current rig**, and ten is the current
*build*.

Code state read off the sketch, not taken from the report: `CHIPS = 10`, `BOARD_NAME` = `row1`…`row10`,
`PANEL_ROW` = the identity `{0,1,2,3,4,5,6,7,8,9}`, both `static_assert`s satisfied, and `target` left
`uint16_t` — correct, because [the ceiling is 16](#-row8-validated--three-fins-on-one-chain-2026-10-21)
and ten is inside it. So the tenth fin cost exactly the three constants that section predicted, and no
type change. A frame is now **20 bytes / 10 register-value pairs** per `LOAD` pulse, and `i` should
report **`target mask=0x3FF`**.

#### 🔶 OPEN — the rig degrades after minutes: most fins go ALL WHITE, the rest lose LEDs (2026-11-22)

**Status: 🔑 CAUSE IDENTIFIED 2026-11-22 — ONE UNSTABLE FIN, and it was sitting in CHAIN POSITION 1,
through which every other fin's data passes. Awaiting the nine-fin long-run confirmation.**
Jump to [the finding](#-found--one-unstable-fin-and-it-was-sitting-in-chain-position-1-2026-11-22);
the analysis below it is the route that got there and the candidates it demoted but did not exclude.

**Reported by the human:** running a test — `r` was the one observed — for a **few minutes** ends with
**most fins all white**, while the remaining fins **keep running the test but with some LEDs dark**.
**Then, later the same day: ALL TEN FINS DARK**, with the 5 V checked at the supply and reported OK —
read [the state change](#-state-change-same-day--all-ten-fins-now-dark-5-v-checked-at-the-supply-and-ok)
**before** the analysis below, because three of its candidates are free to exclude and two of them are
firmware states, not faults.

##### ⚠️ STATE CHANGE, same day — ALL TEN FINS NOW DARK. 5 V checked at the supply and "OK"

**Status: Blocked. ❓ Cause not established, and three of the candidates are free to exclude.**

🔑 **Two firmware states produce a completely dark panel and are indistinguishable from a power fault
by eye.** Exclude both before touching a meter, because each is one keystroke:

| # | State | How it happens | How to see it | How to clear it |
|---|---|---|---|---|
| 1 | 🔑 **`intensity` wound down to `0x00`** | `-` decrements while `intensity > 0x00`, so repeated presses bottom out at **`0x00` = 1/32 duty**. At `SCANLIMIT = 0x05` each LED is already at 1/6 scan, so the effective duty is ~**1/192** — plausibly **invisible in room light** while every register is perfectly correct | `i` prints `intensity=0x0` | ⚠️⚠️ **`+` or a Teensy RESET — `g` does NOT fix it.** `writeConfig()` sends `maxWriteAll(REG_INTENSITY, intensity)`, i.e. the **stored variable**, so `0x00` survives `g`, survives every test, and survives for ever. Only `+` raises it, or a reset, which re-initialises the variable to `0x08` |
| 2 | **`mode == 'x'` (idle)** | `0` sets `mode = 'x'`, clears the frame and pushes it. Prints `all off` | `i` prints `mode=x` | Press `r`, `a`, `o`, `e` or `c` |
| 3 | **Power-on shutdown on every chip** | `initChip()` runs **once**, 200 ms after the Teensy boots, and is the only thing that ever clears `SHUTDOWN`. If the fins were re-powered *without* resetting the Teensy — which is exactly what checking a supply tends to involve — **all ten stay in power-on shutdown for ever**, dark, while receiving perfectly good digit writes. The MAX7219 has no register readback, so this is invisible from the Teensy | Nothing prints it. It is excluded only by `g` | `g` |

⚠️⚠️ **Candidate 1 was introduced by this document's own advice.** The `-` keystroke was recommended
immediately above as the `DISPTEST`-versus-digit-data discriminator, and nothing warned that it
bottoms out at an intensity that looks like a dead panel and that `g` will not undo. **Press `i`
first.**

✅ **FIXED IN THE SKETCH 2026-11-22 — `-` is now clamped at `0x01`.** Status: **Executed — awaiting
validation** (one line, not compiled or run here; the human uploads). The change is
`if (c == '-' && intensity > 0x01) intensity--;`, previously `> 0x00`, with the reasoning kept in a
comment beside it. `0x01` is dim but **visible**, further presses simply do nothing, and `0x00` had no
diagnostic use that `0x01` does not cover. 🔑 **Candidate 1 cannot recur on a build from this sketch**
— but it can still bite on an **older binary still flashed to the Teensy**, so check `i` before
trusting it.

⚠️ **Two parts of the trap are NOT fixed and were deliberately left alone**, because both are
load-bearing elsewhere: `g` still re-sends the **stored** `intensity` rather than the default, so
winding down to `0x01` survives `g` (that is correct behaviour — `g` is a register re-send, not a
settings reset, and the 2026-10-17 interim-supply work depends on a chosen intensity surviving it);
and nothing prints a warning at the floor. ❓ **Whether `g` should restore `0x08` instead is left open**
rather than decided here — it is a behaviour change to a diagnostic, not a bug fix.

###### ✅ Narrowed 2026-11-22 — STILL DARK after a fresh upload, so all three firmware candidates are OUT

**Status: Blocked — a real, GLOBAL hardware fault. ❓ Not yet measured.**

The human uploaded the clamped sketch and **all ten fins are still dark**. 🔑 **An upload reboots the
Teensy, and that one action excludes every firmware candidate above**, which is worth spelling out
because it was free:

| Candidate | Why the reboot clears it |
|---|---|
| 1 — `intensity = 0x00` | `static uint8_t intensity = 0x08;` is re-initialised at boot. It is `0x08`, and on this build `-` cannot reach `0x00` anyway |
| 2 — `mode = 'x'` | `static char mode = 'r';` — the sketch **boots into the rainbow** |
| 3 — power-on shutdown | `initChip()` → `writeConfig(true)` runs 200 ms after boot and ends with `SHUTDOWN = 0x01`. ⚠️ **With one residual:** this only wakes a fin that was **powered and stable at that instant**. It does not clear "the fins have no rail at all" |

⚠️⚠️ **So this is no longer a register or a settings state. It is a hardware fault, and because all
TEN are dark it is ONE fault in something COMMON — not ten faults.** The things all ten fins share:
the +5 V distribution to the slots, the GND distribution, `U33` (74AHCT125) buffering
`DIN`/`CLK`/`LOAD` into the head of the chain, and the Teensy's three output pins.

❓ **Open and not yet established: whether the white runaway damaged something on the way here.** The
sequence — fins latching `DISPTEST`, draw climbing toward ~1.8 A, then a dark panel — is consistent
with a fuse, polyfuse, thin supply lead, connector pin or the supply's own OCP giving up, and with
`U33` being stressed while the rail collapsed. ⚠️ **Hypothesis only.** It is recorded because it
changes what to look for first (something that *opened*), not because anything supports it yet.

###### 🔑🔑 THE CURRENT FIGURES, AND WHY 4 A OF PSU DOES NOT CLEAR THE SUPPLY

**Asked by the human 2026-11-22: how much current do all the LEDs white need? The rail is a 4 A PSU.**

**All 160 LEDs white on ten fins = ~1.8 A.** This is not a new estimate — it is
[this document's own power budget](#5-v-rail--design-to-5-a-expect-2-a), row 1: *"Row LEDs — 10 ×
MAX7219 (8 SEG × 22.5 mA, all 160 white) — worst case **~1.8 A**, realistic ~0.68 A."* It
cross-checks against the per-board figure three ways: `R17` = 33 kΩ ⇒ ~22.5 mA per SEG ⇒ **8 × 22.5 mA
= 180 mA per DIG line**, one DIG always active at `SCANLIMIT = 0x05` ⇒ ~180 mA per board ⇒ **×10 =
1.8 A**. At the default `intensity = 0x08` (17/32 duty) it is **~0.96 A**.

| Condition | Ten fins |
|---|---|
| All 160 white, intensity `0x0F` or **any fin in `DISPTEST`** | **~1.8 A** |
| All 160 white, default intensity `0x08` | ~0.96 A |
| Typical UI content | ~0.68 A |
| Whole module worst case, including the 6 display chips and the Teensy | ~3.0 A |

⚠️ **`DISPTEST` ignores the intensity register**, so the white runaway drags the rail to the 1.8 A
figure even on a rig set to `0x08`. That is the link between the two symptoms, and it is why the
worst case — not the operating point — is the number the wiring has to survive.

**So 4 A is sufficient on paper, with ~2.2× margin on the fins alone and ~1.3× on the whole module.**
🔑 **And that is exactly why the PSU's rating is the wrong thing to be looking at.** The question is
not how many amps the brick can deliver; it is **how many volts survive to `U1` pin 19 while the DIG
drivers pulse.**

###### 🔑🔑 The `row9` POR signature explains TWO of the three symptoms with nothing broken

[Fault 1 on `row9`](#fault-1--pin-19-v-the-register-corruption) was diagnosed on 2026-10-19 and its
write-up is a near-exact match for what the ten-fin rig is now doing. The mechanism, quoting it:
*"A resistive `V+` joint is invisible to a voltmeter at the rail and invisible to anything changed
upstream of it, but it collapses under the DIG drivers' ~180 mA pulses… Below POR the MAX7219 reverts
its whole register file to power-on defaults: `SHUTDOWN`=0, `DECODE`=0x00, `SCANLIMIT`=0x00 (DIG0
only)."*

| Today's symptom | `row9`'s POR signature |
|---|---|
| **All ten fins dark** | 🔑 **`SHUTDOWN` = 0 is the power-on default — POR means DARK.** `row9`'s own logged symptom was *"blinked red, then dark forever"*. ⚠️⚠️ **So the all-dark state needs NOTHING to have blown, no fuse, no `U33`, no damage** |
| **Some fins animate with LEDs missing** | 🔑 **`SCANLIMIT` = 0x00 is the power-on default — DIG0 only**, which `row9` presented as *"only `DIG_0` scanning → blue-only on odd columns"*. A partial, tinted fin is the signature, not a coincidence |
| Degrades after running a while, correct at first | *"Correct for a moment after `initChip()`/`g`, degrades within seconds — config lands while the display is quiet; sags once the drivers pulse"* |
| `h` (auto re-send) would mask it | *"`autoConfig` (`h`) self-heals the board — re-arming after each POR"* — invariant 7, written from this fault |
| ❓ **Most fins ALL WHITE** | **NOT explained by POR**, which blanks rather than lights. This one still needs a stray `DISPTEST` or `digits = 0xFF` write, i.e. a corrupted/misaligned word. ⚠️ Recorded as the **one symptom the sag story does not cover**, rather than folded in |

🔑 **What is new is the SCALE, not the mechanism.** `row9` was one resistive joint sagging one chip.
At ten fins the same collapse can come from the **shared feed** instead — 1.8 A through one lead and
one connector sags **all ten at once**, which is precisely why the fault went from per-board to global
when the tenth fin went in.

###### ❗ Correction — the SPI-speed test does not mean what this document said it meant

An earlier revision of the test table above offered *"drop `spiHz` from 1 MHz → if it stops, it is
signalling; if nothing changes, it is supply"*. ⚠️ **The second half was too weak.** `row9`'s
discriminator row reads: *"**Immune to 5.2 V vs 4.7 V and to 1 MHz → 20 kHz SPI** — the discriminator.
Series resistance at the leg ignores rail voltage measured upstream and ignores clock rate."* So
**immunity to both levers is the positive signature of a resistive/sagging `V+`**, not merely an
absence of evidence for signalling. Run both levers and read them together:

| Slower SPI | Lower intensity | Reading |
|---|---|---|
| no change | no change | 🔑 **Resistive `V+` / sag at the leg.** This is `row9` again |
| no change | **fixes it** | Rail or feed impedance — the current is the problem, not the joint |
| **fixes it** | no change | `CLK`/`LOAD` signal integrity on the ten-slot bus |

###### What to measure, given all of the above

1. 🔑 **`U1` pin 19's LEG against pin 9, under load**, on a fin that is dark — not at the slot, not at
   the PSU. ⚠️ **A reading upstream of the joint cannot see the joint**, which is the whole lesson of
   `row9` and the reason pin 19 has been falsely cleared **twice** here. Then the same at the slot
   pads, and only then at the brick.
2. **Press `g` and watch for the few seconds of correct behaviour before it degrades.** 🔑 *"Correct
   for a moment after `g`, then degrades"* is the sag signature; **dark-and-stays-dark through `g`** is
   not, and would push this back toward the feed being open or `U33`.
3. **The feed gauge.** This document specifies **16 AWG** for the 5 V feed (*"18 AWG is the bare
   minimum for 5 A"*). ⚠️ At 1.8 A, a barrel lead and hookup wire can lose several hundred mV before
   the board — and the blue die has the least headroom of the three, so **sag shows up as blue going
   first**, which is also what an open `DIG_0`/`DIG_3` looks like. Do not confuse them.
4. ⚠️ **Are the decoupling caps actually fitted on all ten fins?** This document asks for **10 µF +
   100 nF per MAX7219, close to pin 19 — ten sets** ([Decoupling](#decoupling)). A missing bulk cap is
   *"collapses under the DIG drivers' ~180 mA pulses"* with no bad joint required. ❓ Not verified on
   any fin; ten hand-built boards. ✅ **Fitting STARTED 2026-12-19 with 33 µF in place of the 10 µF**
   — approved, and the substitution is sound. ❓ **The fin COUNT and the 100 nF placement were asked
   and not answered, so this item does NOT close.** See
   [33 µF substitutes for the 10 µF](#-33-µf-substitutes-for-the-10-µf--approved-and-fitted-2026-12-19).
5. ❓ **Which 4 A PSU is this?** ⚠️ The budget table records the Goobay hub as contributing **0 A to
   the Kosmo rail** *because* it has **its own 5 V 4 A PSU** — that was the entire point of the
   2026-10-11 decision. **If the fin rail is now taken from that same brick, the decision has been
   quietly reversed** and the brick is carrying the hub as well as 1.8 A of LEDs. Worth settling
   explicitly rather than by assumption.

###### ✅ The rail is independently supplied — reported 2026-11-22

**With the USB lead to the Teensy disconnected, 5 V is still present from the PSU.** ✅ **That kills
one candidate outright:** the fin rail is **not** being taken from the Teensy's USB, so "ten fins
asked ~0.96–1.8 A of a 500 mA port" is **not** the explanation. The PSU is a genuine separate supply.

⚠️⚠️ **It does NOT clear the rail, and for exactly the reason that keeps catching this rig.** The
panel is **dark**, so it is drawing almost nothing — a 5 V reading taken now is an **unloaded**
reading, and the fault being hunted is a collapse that only appears **under the DIG drivers' ~180 mA
pulses**. `row9`'s entry says it in one line: *"invisible to a voltmeter at the rail … but it
collapses under the DIG drivers' ~180 mA pulses."* 🔑 **An unloaded 5 V reading and a dead rail under
1.8 A are indistinguishable from each other**, and so far every reading taken has been the unloaded
kind. The reading that counts is **pin 19's leg against pin 9 with the panel lit**, or failing that,
the **supply current**.

⚠️ **One thing this observation raises:** does the Teensy run from this PSU, or only from USB? If the
Teensy is USB-powered only, then with USB out **no frames are being sent at all**, every chip stays in
power-on shutdown, and a dark panel is the *expected* result rather than a symptom. ❓ Not established.
**Test with USB connected** — and check the on-board LED on pin 13 (`PIN_CLK`), which flickers when
frames are going out.

###### 🔑🔑🔑 FOUND — ONE UNSTABLE FIN, AND IT WAS SITTING IN CHAIN POSITION 1 (2026-11-22)

**Status: Cause identified, consistent with every symptom. Awaiting the long-run confirmation the
human is running now.**

**Reported by the human:** all ten fins were tested **individually** against the main board. **One —
the physical board they call `fin 9` — is unstable.** During the ten-fin full tests **that board was
in chain position 1 (`row1`)**. It has been removed and a long-duration run is under way with the
other nine mounted.

🔑🔑 **Position 1 is the worst possible place on the panel for an unstable board, and that single fact
explains the global symptom.** The cascade is one continuous shift register: Teensy → `U33` → slot 1 →
slot 2 → … → slot 10, each slot's pad 6 (`/MAX_DOUT`) feeding the next slot's pad 5 (`/MAX_DIN`) in
copper. **Every other fin's data passes through slot 1's shift register.** So a board that POR-resets
or sags in position 1 does not merely misbehave itself — it **corrupts the data stream for all ten**.

| Symptom | How an unstable board in position 1 produces it |
|---|---|
| **Most fins ALL WHITE** | ✅ **This is the symptom POR alone could NOT explain, and it is explained now.** A chip whose `V+` dips disrupts its own 16-bit shift register, so what leaves its `DOUT` is garbage — and worse, a disturbed bit count **misaligns the chain**, after which every downstream chip latches words straddling two intended words. A straddled word's register nibble is arbitrary, so `0x0F` (`DISPTEST`, sticky, all-white at full current) and `digits = 0xFF` both get written. **The garbage originates at slot 1's `DOUT`, not at the Teensy** — which is why the Teensy's own frames are correct and `q` would exonerate it |
| **Some fins animate with LEDs missing** | Straddled words landing as `SCANLIMIT` (`0x0B`) below `0x05`, or the same chips POR-ing to the `SCANLIMIT = 0x00` default — the [`row9` signature](#fault-1--pin-19-v-the-register-corruption) |
| **ALL TEN DARK** | Straddled words landing as `SHUTDOWN` (`0x0C`) = 0, or slot 1's `DOUT` going dead so nothing downstream is ever addressed again. ⚠️ Either way **no fuse, no `U33` and no damage is required** |
| **It took MINUTES** | The instability is intermittent and thermal; the runaway then did the rest |
| **It went GLOBAL when the tenth fin went in** | ❓ **Still not fully explained by this, and left open.** What changed at ten was both the fin count *and* the seating of every board. ⚠️ Do not assume the tenth fin caused it |

🔑 **One fault, in the one position where a fault reaches everything.** That is a far better
explanation than the shared-feed sag hypothesis ranked above it, and it is consistent with this rig's
record: **five of five faults have been solder joints, and `U1` pin 19 `V+` is 2 for 2.**

⚠️ **The shared-feed and signal-integrity candidates are NOT excluded, only demoted.** 1.8 A through
one lead is still 1.8 A, and the long run at nine fins is the test that separates them: **clean for
much longer than "a few minutes" ⇒ the unstable board was the cause**; still degrading ⇒ the feed or
the bus is in it too, and the removed fin was a coincidence.

###### ⚠️⚠️ THE NINE FINS MUST OCCUPY SLOTS 1–9, CONTIGUOUSLY FROM SLOT 1

**An empty slot breaks the chain for everything behind it.** The cascade is in copper, slot *n* pad 6
→ slot *n+1* pad 5, so a vacant slot has **no `DOUT` to give** and every slot downstream of it is
never addressed. 🔑 **Nine fins in slots 2–10 with slot 1 empty is a completely dark panel**, and it
would look exactly like the fault being investigated — a wasted long run and a false result.

✅ **`CHIPS = 10` with nine fins fitted still works, and no code change is needed for the soak.** A
full-length frame sent to a shorter rig is harmless: the word intended for the farthest slot shifts
out past the end and is lost, and the nine chips latch indices 8 down to 0 — the near end stays
correct. ⚠️ **The cost is cosmetic but confusing:** `o` and `i` will name ten rows when nine exist,
and `row10` is unaddressable. **Setting `CHIPS = 9` for the soak makes the log readable**, and it is
the three-constant change (`CHIPS`, one `BOARD_NAME` entry, one `PANEL_ROW` entry) — both
`static_assert`s enforce it. Either is defensible; just do not read a ten-row log against a nine-fin
rig.

###### What the long run should capture

1. **Supply current over time.** 🔑 A climbing current *is* the runaway, and it is the earliest
   warning — it rises before anything looks wrong, because `DISPTEST` adds ~85 mA per fin.
2. **Time to the first anomaly, and which fin shows it.** If nothing happens in **10× the previous
   time-to-failure**, the removed fin was the cause.
3. ⚠️ **`h` must stay OFF.** It re-sends the config every 2 s and would mask precisely this.
   Invariant 7. Confirm with `i` that it reports `autoConfig=off`.
4. 🔑 **Prefer `a` over `r` for a soak.** `a`'s white step lights **all three dies on all 16 LEDs**, so
   it is the genuine worst case — ~0.96 A at `0x08`, ~1.8 A at `0x0F`. `r` never lights more than two
   dies per LED, so it under-loads the rail by roughly a third and is the weaker test. `e` and `c`
   are weaker still.
5. **Record the intensity.** A soak at `0x02` proves much less than one at `0x08`, and the worst case
   the wiring must survive is `0x0F`.

###### ✅ The physical boards now have numbers — the owed item is discharged

**The human referred to "`fin 9` … which was in `row1`", which is a BOARD identity and a POSITION,
kept apart.** ✅ That closes [the marking item](#-board_name-now-collides-with-three-historical-board-names)
raised earlier the same day: repair facts can now follow boards. 🔑 **Record the mapping of
board number → slot for this soak, and again after any re-seat**, because `BOARD_NAME` in the sketch
still labels positions and will keep saying `row1` whatever is plugged in.

⚠️ **`fin 9` the board is NOT the same thing as the dark chain position 9** of 2026-11-17, and the
names will collide in any future reading of this log. ❓ **Whether the board now found unstable is the
same one that made position 9 dark is not established** — that fault vanished on a re-seat, and this
board has since moved. Do not merge the two records.

###### Next on the removed fin

It is isolated, which is the best position it has ever been in. Run it through the
[`row9` procedure](#fault-1--pin-19-v-the-register-corruption), in this order:

1. **`U1` pin 19's LEG against pin 9, under load** — not the pad, not the slot. Pin 19 is **2 for 2**
   on this rig and has been **falsely cleared twice** on upstream readings.
2. **Its decoupling** — this document asks for **10 µF + 100 nF close to pin 19**
   ([Decoupling](#decoupling)). ❓ Never verified as fitted on any fin. A missing bulk cap is
   "collapses under the ~180 mA DIG pulses" with no bad joint required, and would make a board
   *unstable* rather than dead — which is the word the human used.
3. **The handling test**, which this fin now has the strongest claim to of any on the panel: flex it,
   re-seat it, re-run `a`.
4. ⚠️ **Its `DOUT` (pin 24) specifically.** In position 1 that leg carried the data for all nine
   boards behind it. If the instability is there rather than at `V+`, the board would test fine
   *alone* — a lone board latches slot 0's word and **never uses its `DOUT` at all.** 🔑 **So "it
   tested OK individually" does not clear pin 24**, and individual testing is exactly how it was
   just assessed.

###### ✅ The unstable fin was REFLOWED and now works — 2026-11-22. ✅ IT WAS PIN 19

**Status: Executed — awaiting validation.** The human reflowed the fin that had been unstable in
position 1 and reports it **working**.

🔑 **That makes the rig SEVEN faults, and seven for seven a solder joint — never once a design
fault.** The [tally](#-row8-validated--three-fins-on-one-chain-2026-10-21) stood at six after `row7`'s
pad 7 on 2026-11-15.

✅ **CONFIRMED BY THE HUMAN: THE PIN WAS 19 (`V+`).** That makes pin 19 **4 for 4** — see
[4 for 4](#-confirmed--pin-19-is-4-for-4-and-it-is-the-majority-of-every-fault-this-rig-has-had). The
tally is per-pin and the per-pin pattern is the most actionable thing this rig has produced:

| Pin | Times it has been the fault | Note |
|---|---|---|
| **19 — `V+`** | 🔑 **4** — `row9` 2026-10-19 (resistive); the sixth fin 2026-11-10 (bad joint); **this fin 2026-11-22 (confirmed by the human — the reflow WAS pin 19)**; and the dim fin 2026-11-22 (loose) | ⚠️ **4 of the rig's 7 faults, on 4 of the 10 boards. Falsely cleared twice** on upstream readings. **The first thing to inspect on every remaining fin** — see [4 for 4](#-confirmed--pin-19-is-4-for-4-and-it-is-the-majority-of-every-fault-this-rig-has-had) |
| 6 / 7 — `/DIG_2`, `/DIG_3` | 2, and they are **adjacent pads** | `row9` pad 6, `row7` pad 7 |
| `SEG_A` (pad 14) | 1 — the leg broke off | — |
| 18 — `ISET` | 0 so far | ⚠️ **But see the dim-fin entry below** — this is the pin that produces *dim* |
| 24 — `DOUT` | 0 confirmed | Never exercised on most boards; position 1 is the only slot that stresses it hard |

✅ **Asked and recorded: pin 19.** 🔑 **Keep doing this.** A reflow with no pin attached is a fault
that cannot be counted, and this document's whole inspection strategy is built from the per-pin
counts — which is exactly why asking was worth a turn: the answer moved pin 19 from "a recurring
suspect" to **the majority of every fault on the rig**, and that changes what happens to the other
six boards.

⚠️ **The reflowed fin owes the handling test, and owes it more than any other board on the panel** —
it was unstable, it has just been heated and handled, and *"it works on a still bench"* is exactly
what every previous repair here said before the next one was found. Flex it, re-seat it, re-run `a`.

⚠️ **The nine-fin soak result is now confounded** and should be re-run. The rig changed underneath it:
a board was reflowed and a second fault has surfaced. ❓ Whatever the soak showed cannot be attributed.

###### 🔑 A SECOND fin: DIM normally, FULLY LIT when angled — 2026-11-22

**Status: 🔑 SOLVED the same day — `U1` PIN 19 (`V+`) IS LOOSE. It was NOT the socket.** Jump to
[the finding](#-found--u1-pin-19-v-is-loose-on-the-dim-fin-pin-19-is-now-4-for-4) — **pin 19 is now
4 for 4 on this rig.** The reasoning below is kept because it got the *class* of fault right (a power
path, not a data path) while getting the *location* wrong, and because the way the angle test misled
is the reusable part.

**Reported by the human:** another fin's LEDs are *"really dim"* in place, and *"fully lit"* when the
fin is **angled a little**. Their reading was a bad socket. ⚠️ **It was a loose joint on the board —
angling the fin was flexing the PCB and closing pin 19.**

###### 🔑 Why DIM is informative — it points at the POWER contacts, not the data contacts

**This is the useful part of the symptom, and it discriminates on its own.** The fin connector carries
only two classes of signal, and they fail differently:

| If the bad contact is on… | Symptom would be |
|---|---|
| **`MAX_DIN` (pad 5), `MAX_CLK` (pad 7), `MAX_LOAD` (pad 8)** | **DARK, or garbage** — a chip that misses `LOAD` never latches, a chip that misses clock never shifts. **Not dim.** Data is digital; it does not fade |
| 🔑 **`+5 V` (pads 2/4/10/18/20) or `GND` (pads 1/3/9/11/17/19)** | **DIM.** At ~180 mA per board a resistive supply contact drops real volts locally. The MAX7219's segment drivers are **constant-current**, set by `RSET` (`R17` = 33 kΩ) **referenced to `V+`** — so a sagging local `V+` both starves the drivers of compliance *and* raises the effective `RSET`, which lowers the peak segment current. **Uniformly dimmer, all colours.** ✅ **Exactly the reported symptom** |

🔑 **So "dim" is evidence for a power-path fault and against a data-path fault**, and the connector
has **five** +5 V pads and **six** GND pads precisely because this rig's own budget expects ~180 mA
per board — [*"Use multiple GND pins in each fin connector"*](#5-v-rail--design-to-5-a-expect-2-a).
Several of those contacts have to be poor at once for this to show, which is consistent with a
connector that is not seated.

⚠️ **One alternative with the same signature, and it is NOT excluded:** a resistive joint at **`U1`
pin 18 (`ISET`)** or at `R17`'s own pads. That raises the effective `RSET` directly and dims the board
uniformly, with no connector involvement at all. **Pin 18 has never been a recorded fault here, but it
is a hand-wired leg like every other**, and *dim* is specifically its signature.

###### ⚠️⚠️ "Angling it helps" does NOT establish the socket — this rig has already paid for that inference

**Angling a fin changes two things at once, and the symptom cannot tell them apart:**

1. The **contact pressure in the connector**, and
2. The **mechanical strain across the whole PCB**, which can close or open a cracked joint **anywhere
   on the board** — including `U1`'s legs and `R17`'s pads.

🔑 **This is the finger-test error in a new form.** On 2026-11-10 this rig sent a repair to `U1`
pin 12 because pressure near pin 12 made the LEDs flash — and the actual fault was **pin 19**, because
*"force applied at one leg is transmitted through the package to every other joint."* The same logic
applies to flexing a 400 mm board: **a mechanical stimulus localises to "somewhere on this fin or its
connector", not to the connector.** ⚠️ Do not reflow or re-pin anything on the strength of the angle
test.

###### The test that DOES localise it, and it needs no meter

🔑 **Move that fin to a different slot.** This rig has already proved the method:
[the 2026-11-17 swap test](#-the-dark-fin-is-a-position-not-a-board--swap-test-2026-11-17) settled a
dark fin as a *position* rather than a board in one move.

| Result | Conclusion |
|---|---|
| **Dim in the new slot too** | The fault is **on the fin** — its connector pins, `U1` pin 19/4/9, pin 18 `ISET`, or `R17`. The socket is innocent |
| **Fine in the new slot, and the previously-good fin goes dim in the old slot** | The fault is **the slot** — the main board's hand-soldered 20-pin header, which is where a dry joint on this rig would be expected |
| Fine in the new slot and the old slot is fine with another fin | ❓ Intermittent that moved on re-seating. ⚠️ **This rig has done that twice already** (`row8`, and chain position 9) and both times it meant *nothing was fixed* |

⚠️ **Keep the nine fins contiguous from slot 1 while doing this** — an empty slot has no `DOUT`, so
everything behind it goes dark and would be mistaken for a new fault.

###### Then the measurement

**+5 V at that fin's own supply pad, referenced to that fin's own GND pad, while the panel is lit —
dim state versus angled state.** 🔑 **Measure at the fin, not at the main board and not at the PSU.**
A contact resistance is invisible from either side of itself, which is the lesson `U1` pin 19 has
taught twice here. A difference of hundreds of millivolts between dim and angled **is** the fault.

- Compare against the same pads on a fin that behaves.
- ⚠️ Load it properly: a dim panel draws little, so meter during **`a`'s white step**, not while idle.
  `y` puts a single slot at **full ~180 mA** and is the heaviest static load the sketch offers.
- `p<n>` holds one pair static for metering, but it is only 6 dies — roughly an eighth of all-white —
  so it **under-loads** a sag test. Useful for probing a specific `SEG`, not for this.
- If the slot is implicated: probe **connector pins and chip legs, not pads.** A pin not wetted to its
  pad reads perfect pad-to-pad.

###### 🔑🔑🔑 FOUND — `U1` PIN 19 (`V+`) IS LOOSE ON THE DIM FIN. PIN 19 IS NOW **4 FOR 4**

**Status: Cause found by inspection 2026-11-22. Awaiting repair and validation.** The human:
*"7219 pin 19 is loose."*

⚠️⚠️ **IT WAS NOT THE SOCKET.** The symptom was *dim in place, fully lit when angled*, and the
natural reading was a bad connector. **The fault is a loose joint on the board.** 🔑 **Angling the fin
was flexing the PCB and closing pin 19** — which is exactly the failure of localisation
[the warning above](#-angling-it-helps-does-not-establish-the-socket--this-rig-has-already-paid-for-that-inference)
and [the finger-test rule](16-channel-sequencer-dark-fin-diagnosis.md) describe: **a mechanical
stimulus localises to "somewhere on this fin", never to the connector.** The slot-swap test was
offered as the discriminator and would have reached the same answer; direct inspection got there
faster and the answer is the same. **Record this as the third time a mechanical stimulus pointed at
the wrong thing on this rig.**

###### ✅ The DIM mechanism is confirmed, and it is a NEW presentation of pin 19

`RSET` (`R17` = 33 kΩ) is connected **between `V+` and `ISET`**, so the segment drivers' constant
current is referenced to `V+`. A resistive `V+` therefore does **two** things at once:

1. Starves the drivers of compliance — worst on the blue die, which has the highest V_f, and
2. 🔑 **Raises the effective `RSET`, which directly lowers the peak segment current.**

**So "uniformly dim, all colours, no corruption" is a legitimate pin 19 signature** — and it is the
one presentation this document did not have on file. ⚠️ **Pin 19 has now presented three different
ways, and that is the lesson to carry:**

| Fin | Date | How pin 19 presented |
|---|---|---|
| `row9` | 2026-10-19 | **Register corruption** — repeating POR under the ~180 mA DIG pulses: `SHUTDOWN`=0, `DECODE`=0, `SCANLIMIT`=0x00. Logged as *"blinked red, then dark forever"* |
| the "sixth fin" | 2026-11-10 | **Dead — no light at all**, in any mode, at any intensity |
| **this fin** | **2026-11-22** | 🔑 **DIM but otherwise completely correct** — no corruption, right colours, right columns |

⚠️⚠️ **Do not expect a single signature.** Three faults on the same pin produced three symptom sets
that share nothing an observer would group together, and in two of the three cases the pin was
**falsely cleared** before it was found. **The only thing that has ever identified it reliably is a
millivolt drop measured across the joint, at the leg, under load.**

###### 🔑🔑🔑 CONFIRMED — PIN 19 IS **4 FOR 4**, and it is the majority of every fault this rig has had

**Confirmed by the human 2026-11-22: the position-1 fin's reflow was ALSO pin 19.** The question
raised an hour earlier is closed.

**Seven faults on this rig. 7 for 7 a solder joint. `V+` pin 19 is 4 of the 7, on 4 of the 10
boards.** That is a **40 % confirmed failure rate on one leg**, and the remaining six boards are
**untested, not good**.

🔑🔑 **THE SAME DEFECT HAS PRODUCED FOUR DIFFERENT SYMPTOMS AT FOUR DIFFERENT SCOPES**, and the scope
is set by **where the board sits in the chain**, not by the fault:

| # | Presentation | Fin | Scope |
|---|---|---|---|
| 1 | **Register corruption / repeating POR** — `SHUTDOWN`=0, `DECODE`=0, `SCANLIMIT`=0x00; logged as *"blinked red, then dark forever"* | `row9`, 2026-10-19 | That board |
| 2 | **Dead — no light at all**, any mode, any intensity | the "sixth fin", 2026-11-10 | That board |
| 3 | **Uniformly DIM but otherwise perfect** — right colours, right columns, no corruption | the dim fin, 2026-11-22 | That board |
| 4 | 🔑 **Intermittent instability that corrupted and misaligned the data for ALL TEN** — the all-white runaway, the partial fins and the all-dark state | the position-1 fin, 2026-11-22 | **The whole panel** |

🔑 **A fin's POSITION determines the blast radius of its pin 19 joint.** The cascade is one continuous
shift register, so a sagging chip in **slot 1** garbles what reaches all nine behind it, while the same
defect in **slot 10** inconveniences only itself. ⚠️ **So a panel-wide symptom should send you to
slot 1 first** — and the misleading part is that a panel-wide symptom *feels* like a shared-resource
fault (the rail, `U33`, the PSU) when it can be one board with one bad leg.

###### ❓ Reframe — the two "it started working by itself" events now have a plausible mechanism

⚠️ **Marked as inference, not finding.** Two events on this rig were recorded as unexplained:
`row8` going from never-lit to lit with no repair (2026-11-17), and chain **position 9**'s darkness
disappearing on a re-seat (2026-11-22). Both were filed as *"an intermittent that moved"*.

🔑 **A flex-sensitive pin 19 is exactly that behaviour**, and the dim fin demonstrated it directly —
its symptom changed with board angle. So the prior on both events being pin 19 joints has shifted a
long way. ❓ **Neither is established**, both boards have since been moved, and the position-9 fault is
no longer reproducible — **so this is recorded as a reframe, not a resolution.** It does mean the two
events should not be treated as a separate mystery needing a separate mechanism.

###### ⚠️ What 4 for 4 earns — and the trap in the obvious response

1. 🔑 **Pin 19 on all ten fins is no longer an inspection item, it is a rework item.** 4 of 10 have
   failed; the other 6 share one build method, one batch and one assembler. Treating them as good
   because they have not failed *yet* is the error this document has made about pin 19 three times.
2. ⚠️⚠️ **BUT reflowing pin 19 on all ten risks creating new faults on its NEIGHBOURS, and this rig
   has already been bitten by exactly that.** Pads 6 and 7 are adjacent and are 2 for 2
   (`row9`'s `/DIG_2`, `row7`'s `/DIG_3`), which is why `row7`'s repair had to be checked for
   collateral damage to pad 6. **Pin 19's neighbours are worse-chosen than that:**

   | Neighbour | Signal | What disturbing it looks like |
   |---|---|---|
   | **Pin 18** | 🔑 **`ISET`** — `RSET`/`R17` | **DIM.** ⚠️ **The same symptom as a bad pin 19**, so a sloppy pin 19 repair can hand you back the fault you just fixed, wearing the same face |
   | **Pin 20** | `SEG_C` | One **column pair** dark — `D5`+`D6`. Caught by `e` and by `c` |

3. ✅ **So the validation after ANY pin 19 work is `e` then `a`, on that fin**, which is precisely what
   `row7`'s pad-7 repair needed and initially did not get: `e` clears all eight `SEG` lines (pin 20)
   and all six `DIG` lines, and a fin that comes back **dim** rather than bright has had pin 18
   disturbed. ⚠️ *"It lights"* is not the test — `o` lights white and would hide both.
4. **The build method is the root cause, not the assembly care.** `U1` is an SMD package hand-wired
   to a through-hole footprint ([Footprint](#-footprint--the-ordered-boards-do-not-match-the-chips-in-hand)),
   so every leg is a wire under strain and pin 19 is the only one carrying real current. ❓ **Whether
   the remaining six should be reworked, mechanically reinforced, or left alone and monitored is a
   decision for the human** — the trade is a 40 % known defect rate against iron damage to pins 18
   and 20. **Not decided here.**

**What this earns, no longer as caution but as evidence:**

1. 🔑 **Inspect and re-seat `U1` pin 19 on ALL TEN fins as a routine pass**, before any further soak.
   Three confirmed occurrences out of ten boards is a 30 % hit rate on a hand-wired SMD leg; the
   remaining seven have not been cleared, they have merely not failed yet.
2. **Make the under-load pin 19 reading the first measurement on ANY fin symptom** — dim, dark,
   corrupting, or intermittent. All four are now documented presentations of the same joint.
3. ⚠️ **`U1` is an SMD package hand-wired to a through-hole footprint**, so every leg is a wire under
   strain and pin 19 carries the only current that matters. That is the root cause of the pattern, and
   it is a build-method consequence, not bad luck — see
   [Footprint](#-footprint--the-ordered-boards-do-not-match-the-chips-in-hand).
4. **Check the decoupling while there.** 10 µF + 100 nF close to pin 19, ten sets
   ([Decoupling](#decoupling)) — ❓ still never verified as fitted on any fin. ⚠️ `C1` sits on the
   **net** side of the joint, so it cannot hold the die's `V+` up through a bad joint — but its
   absence would make every fin marginal independently.

###### What this resolves, and what it does not

✅ **It very likely resolves the whole 2026-11-22 saga.** Two loose pin 19 joints — one on the fin in
**position 1**, whose disturbed shift register corrupted and misaligned the data for all ten (the
all-white and all-dark states), and one on this fin (the dim state). Both are the `row9` mechanism.
**Nothing was damaged, no fuse blew, `U33` is fine, and the 4 A PSU was never the issue.**

⚠️ **Not resolved, and must not be quietly closed:**

- **The repair is not validated.** Reflow pin 19 on this fin, then re-run the soak **with `h` off**,
  for **10+ minutes**, in **`a`** (its white step is the real worst case, ~0.96 A at `0x08`), watching
  the supply current. The old 60-second standard is too short to have caught any of this.
- **The handling test**, owed on every fin and owed most by the two just repaired. 🔑 **Pin 19 is a
  flex-sensitive joint by demonstration now** — this fin's symptom changed with board angle — so a
  still-bench pass means very little on this particular pin.
- ❓ **Why it went global at ten fins** is still not established. Position 1's fin explains the
  propagation; what made that joint start failing then does not follow from anything recorded.
- **Rail sag and bus signal integrity are demoted, not excluded.** 1.8 A through one lead is still
  1.8 A, and the soak is what tests it.

###### 🔑 The measurement that splits this, and it is still the one never taken

**Read the SUPPLY CURRENT.** Three outcomes, three different investigations:

| Total current | Reading | Go to |
|---|---|---|
| ~**0** (only the Teensy) | **The fins have no rail.** Nothing else explains ten chips drawing nothing | The +5 V / GND path to the slots — including anything that could have *opened* under ~1.8 A |
| **tens of mA × 10** (quiescent) | **The fins ARE powered but are not displaying.** Chips alive, asleep or never configured | The data/latch path: `U33`, and `DIN`/`CLK`/`LOAD` at slot 1 |
| ~**0.96 A** | They are awake and lit — not this case | — |

🔑 **This is [Step 1 of the dark-fin doc](16-channel-sequencer-dark-fin-diagnosis.md), and it has been
skipped on every fault this rig has had.** It costs nothing and it is the only thing that separates
*unpowered* from *powered but silent* — two states that look identical from the keyboard, which is
exactly why `y` dark has never been a verdict here.

###### Order of work

1. **Free, from the keyboard:** does the **boot banner** print (`mode=r (rainbow). CHIPS=10,
   frame=20 bytes per LOAD.`)? Does **`i`** report `intensity=0x8 mode=r target mask=0x3FF`? That
   confirms the sketch is actually running the new build.
2. **Free, by eye:** `PIN_CLK` is **13, which is also the Teensy's on-board LED.** Flickering ⇒ frames
   are being clocked out of the Teensy, so the master side is alive and the fault is downstream.
3. **The current reading** above.
4. **+5 V and GND AT A SLOT, not at the supply** — pads 2/4/10/18/20 against 1/3/9/11/17/19, at
   **slot 1 and slot 10** both. ⚠️ A supply reading taken with the panel dark proves nothing: a dark
   panel draws almost nothing, so of course the rail is clean. Pin 19 `V+` has been falsely cleared
   **twice** on this rig on readings of exactly that kind.
5. **`U33` (74AHCT125)** — its own Vcc and GND first, then its three outputs where they land on the
   chain head: slot 1 **pad 5 (`MAX_DIN`), pad 7 (`MAX_CLK`), pad 8 (`MAX_LOAD`)**, with `r` running so
   there is traffic to see. ⚠️ `U33` was correctly ruled out for the *position-9* fault — that was a
   slot-to-slot cascade fault, which does not pass through it. **A global failure is the opposite
   case, and `U33` is the prime suspect in it.**
6. **How is the 5 V actually fed?** ❓ **Asked, not assumed.** If the fin rail is taken from the
   **Teensy's USB** rather than a bench supply, the fault needs no further explanation: ten fins want
   ~0.96 A at `0x08` and ~1.80 A all-white, and USB cannot deliver either, so collapse is certain and
   the white runaway was the mechanism. The sketch's own figure and
   [the interim-supply note](#-interim-supply-is-an-arduino-uno-5-v-rail--default-intensity-dropped-to-0x02-2026-10-17) both say
   bench-supply it. **This question should be settled before any meter work**, because a "yes" makes
   steps 3–5 a formality.

##### The order to work in, cheapest first

1. 🔑 **`i`.** One keystroke, and it answers candidates 1 and 2 outright — it prints `target mask`,
   `intensity`, `spi`, `mode` and `autoConfig`. **It also proves the Teensy is alive and the sketch is
   running**, which nothing else here does. If `intensity=0x0`, press `+` several times; if `mode=x`,
   press `r`.
2. **`g`, a few times.** Clears candidate 3. **All ten lighting ⇒ the registers had been lost or never
   set, the boards are fine, and this is a retention/power fault rather than a board fault.**
3. **Read the SUPPLY CURRENT, not the supply voltage.** This is the measurement that splits *powered
   but asleep* from *not powered at all*, and it is [Step 1 of the dark-fin
   doc](16-channel-sequencer-dark-fin-diagnosis.md), **skipped on every fault this rig has had.** Ten
   chips in shutdown still draw a quiescent current; ten unpowered chips draw none; ten awake at
   `0x08` draw ~0.96 A.
4. ⚠️⚠️ **"5 V is OK" measured now, with the panel dark, proves nothing about the rail under load.**
   A dark panel draws almost nothing, so of course the rail is clean. This is the rig's most expensive
   recurring error in a new costume: *a rail measurement is not a pin measurement*, and `U1` pin 19
   `V+` has been **falsely cleared twice** here on readings exactly like this one. Re-measure **at a
   slot's pads (2/4/10/18/20 against 1/3/9/11/17/19) while the panel is lit**, and on the fin that
   fails first, at **`U1` pin 19's LEG against pin 9**.
5. **Was the bench supply in current limit?** 🔑 This is the one story that ties the white runaway to
   the dark panel into a **single** fault: fins latch `DISPTEST` → draw climbs toward ~1.8 A → supply
   hits its limit → rail collapses → every chip brown-outs, scrambling registers into shutdown →
   panel dark → **draw falls to almost nothing → rail recovers and now reads a healthy 5 V.** Check
   the limit setting against ~1.8 A worst case, and whether the supply latched or showed CC.
6. **Only if `i`, `+`, `g` and `y` all leave ten fins dark:** suspect the **common head of the chain**,
   because ten simultaneous failures are one fault, not ten. That is `U33` (74AHCT125) and its rails,
   and the Teensy's `DIN`/`CLK`/`LOAD` reaching slot 1 pads 5/7/8. ⚠️ Note `U33` was ruled out for the
   *position-9* fault, and correctly — that was a slot-to-slot cascade fault. **A global failure is a
   different question and `U33` is squarely in it.** Free indicator first: `PIN_CLK` is **13, which is
   also the Teensy's on-board LED**, so a flickering on-board LED means frames are being clocked out.
7. ⚠️ **`y` dark is still not a verdict** — a chip asleep in shutdown and a chip with no `ISET`
   reference are identical from the keyboard. That split needs the current reading in step 3.

##### 🔑 The hard conclusion, from the sketch rather than from a guess

⚠️ **Mode `r` never sends white, and it never writes a control register.** Read off the code:

- `r`'s palette is `WHEEL[6] = { C_RED, C_YEL, C_GRN, C_CYA, C_BLU, C_MAG }`. **`C_WHT` is not in it.**
  White needs all three dies on one LED, and `r` sets at most two.
- While `mode == 'r'` the only frames emitted are `pushFrame()`'s **six digit writes**, registers
  `0x01`–`0x06`. Nothing writes `DISPTEST` (`0x0F`), `SCANLIMIT` (`0x0B`), `DECODE` (`0x09`),
  `INTENSITY` (`0x0A`) or `SHUTDOWN` (`0x0C`) unless the human presses `g`, `h`, `y` or `0`.

🔑 **So an all-white fin in mode `r` is displaying something the Teensy never sent.** That removes a
whole family of explanations before any hardware is touched: it is not a colour-mapping error, not a
`PAIR_BIT`/plane-order mistake, not bad data — those produce *wrong* colours, not *white*, and they
would be wrong from the first frame rather than after minutes.

✅ **The `CHIPS = 10` change is also cleared as the cause, by reading the arithmetic.** Every index in
the `r` path is in range at ten fins: `pos = r * 16 + step` peaks at **159**, `(uint8_t)(pos + 6 - phase)`
peaks at **165**, both inside 255; `target` is `uint16_t` with mask `0x3FF`; `pushFrame`, `maxFrame`
and `clearFrame` are all `CHIPS`-derived with no narrow intermediate. **There is no overflow and no
short frame.** The corruption is therefore **on the wire or in the chips**, not in the firmware.

##### What the two populations mean

One mechanism accounts for both, which is why they should be treated as one fault and not two:
**chips are latching words the Teensy did not send**, and different chips caught different garbage.

| Observation | Register that produces it | Why it looks like this |
|---|---|---|
| **A fin goes ALL WHITE** | `DISPTEST` (`0x0F`) set to a non-zero value | Datasheet p.10: display test turns **all LEDs on at full current**, *overriding but not altering* every other control **and** the digit registers — including `SHUTDOWN` and `INTENSITY`. ⚠️ **And it is STICKY** (invariant 2): the chip stays white for ever, happily receiving digit writes it will not display, until something writes `0x0F = 0x00` |
| **A fin keeps running the test but some LEDs are dark** | `SCANLIMIT` (`0x0B`) set below `0x05`, or `DECODE` (`0x09`) set non-zero | Scan limit below 5 stops the far `DIG` planes being scanned at all, so **whole colour planes go dark** while the rest of the pattern still animates — the same signature as [`row9`'s `SCANLIMIT` never taking](#-diagnosed-row9s-scanlimit-register-never-takes-2026-10-17). A non-zero decode mangles the segment patterns instead |
| **It takes MINUTES, and ends with "most"** | — | ⚠️ **It is a runaway.** Every fin that latches `DISPTEST` jumps from ~96 mA at the default `0x08` to ~**180 mA** at full. More current ⇒ more rail sag ⇒ more corruption ⇒ more fins white. 🔑 **So the end state says nothing about the trigger.** The only informative observation is **which fin goes white FIRST, and whether it is always the same one** |

##### Candidates, in the order the evidence ranks them

| # | Candidate | Fits | Strained by |
|---|---|---|---|
| 1 | **Rail sag / a resistive `V+` joint, made worse as it warms** | The minutes-long onset, the runaway, and this rig's history: **`row9`'s resistive pin 19 `V+` caused register corruption and a `SCANLIMIT` that never took**, and **five of five faults here have been solder joints**. A marginal joint gets worse warm, and a few minutes is a thermal time constant | Would be expected to hit the same fin first every time — testable, and not yet tested |
| 2 | **`CLK`/`LOAD` signal integrity on the ten-slot bus** | `MAX_CLK` and `MAX_LOAD` are bussed **in parallel to all ten slots** off one `U33` (74AHCT125) output on a ~300 mm board. Ten MAX7219 clock inputs plus trace capacitance on one driver invites ringing, and **one extra or lost clock edge misaligns the chain permanently** — every later frame then straddles two words, so each chip's register nibble becomes garbage, which is exactly how a stray `0x0F` or `0x0B` gets written. Scales with fin count, which is what changed | Does not by itself explain a *minutes*-long delay — though it only needs one glitch in millions of edges, so "minutes" may just be the waiting time |
| 3 | **Thermal drift on any of the hand-wired `U1` legs** | `U1` is an SMD package hand-wired to a through-hole footprint (open item #14), so every leg is a wire under strain. Minutes = warm-up | Overlaps candidate 1; the discriminator is whether it is `V+` specifically |
| 4 | **`U33` output driving ten loads out of spec** | One buffer channel per signal into ten inputs | 74AHCT125 is a strong driver; capacitance, not fan-out, would be the issue — so this collapses into candidate 2 |

##### The test order — four keystrokes before the meter comes out

Every one of these is free, and they are ordered so that each result changes what is worth doing next.

1. 🔑 **Press `-` a few times while fins are white.** `DISPTEST` **overrides the intensity register**, so
   an all-white fin that **does not dim** is in display test; one that **does dim** is instead showing
   digit registers full of `0xFF`. ⚠️ **This single keystroke splits a stray control write from stray
   data, and it needs no meter and no disassembly.** Do it before anything else, because it decides
   which of the two tables above applies.
   ✅ **Safe to press freely on a build from 2026-11-22 or later** — `-` is now clamped at `0x01`,
   which is dim but visible. ⚠️ **On an older binary it bottoms out at `0x00`** = 1/32 duty, ~1/192 at
   1/6 scan and **plausibly invisible**, which fakes a dead panel — and **`g` does not undo it**,
   because `writeConfig()` re-sends the *stored* value; only `+` or a reset does. That cost a round of
   diagnosis on 2026-11-22. ⚠️ **`g` still preserves whatever intensity you set**, clamp or no clamp,
   so after winding down, wind back up before reading brightness as evidence. See
   [the all-dark state change](#-state-change-same-day--all-ten-fins-now-dark-5-v-checked-at-the-supply-and-ok).
2. **Press `g` once.** It writes `DISPTEST = 0x00`, `DECODE = 0x00`, `SCANLIMIT = 0x05`, the intensity
   and blanked digits, then `SHUTDOWN = 0x01`. **Everything coming right ⇒ the boards are fine and
   this is register corruption, full stop.** ⚠️ **Press it a few times** — if the chain's bit alignment
   is what slipped, `g`'s own frame can land corrupted too.
3. **Press `q` and read the dump.** Expect **20 bytes, 10 pairs, every `r=0x01`…`0x06`**. A clean dump
   **exonerates the Teensy and the sketch** and puts the fault on the wire or in the chips — the same
   move that cleared the master side on 2026-11-08.
4. **Time it, twice.** How long from a fresh `g` to the **first** white fin, and **is it the same fin
   both times?** A repeatable first fin points hard at candidate 1 or 3 on *that board*; a different
   fin each time points at candidate 2. Also note whether a **warm** rig fails faster than a cold one —
   that is the thermal discriminator, and it costs only the waiting.

Then, and only then, two cheap experiments that each isolate one family:

| Experiment | If it stops the symptom | If it changes nothing |
|---|---|---|
| **Run from boot at low intensity** — press `-` down to `0x02` immediately after reset, then leave `r` running. Draw falls from ~0.96 A to roughly a quarter of it | **Supply** (candidates 1/3). ⚠️ Start from a **reset or `g`**, because a chip already in `DISPTEST` ignores intensity and will keep the runaway fed | Points at **signalling** (candidate 2) |
| **Drop `spiHz` from 1 MHz** (it is a one-line change; the variable exists but no command sets it) to ~250 kHz or lower | **Signalling** (candidate 2) — fewer, slower edges, less ringing. This is the same lever that was tried on `row9` at 1 MHz → 20 kHz | Points at **supply** (candidates 1/3) |

Last, with the meter: **`U1` pin 19 (`V+`) referenced to pin 9, under load, on the fin that goes white
first, compared against one that does not** — and at the slot header as well as at the leg. ⚠️ **A
reading at the supply is not a reading at the pin**: pin 19 has been falsely cleared **twice** on this
rig. See [Step 2c in the dark-fin
doc](16-channel-sequencer-dark-fin-diagnosis.md#step-2c--the-two-checks-a-pin-9-referenced-reading-does-not-cover).

##### ⚠️ Do not "fix" this with `h`

Auto config re-send will make the symptom vanish, because it rewrites `DISPTEST` and `SCANLIMIT` every
2 s before anyone sees them fail. **That is invariant 7, and this is the exact fault it was written
about.** `h` is legitimate only as a *confirmation*: if `h` **ON** is stable and `h` **OFF** reproduces
the fault in minutes, that proves the fault is register **retention** rather than data — then turn it
off again and keep chasing.

##### 🔑 What this costs the 2026-11-10 six-fin result

The six-fin rig was validated with an `h`-off / `g`-once / **stable-for-60-s** hold. ⚠️ **This symptom
takes minutes, so a 60-second window would not have caught it.** It is therefore **not established
that this is new at ten fins** — the six-fin rig may have had the same fault and passed anyway.
❓ Unresolved, and recorded rather than assumed. **The hold time in that validation standard is too
short and should be raised to at least 10 minutes**, which is the first doc change this fault earns.

#### 🔑 THE DARK POSITION 9 IS GONE — AND IT WAS NEVER DIAGNOSED

**Status: ❓ Unresolved, closed by disappearance.** All ten slots light, so position 9 lights. ⚠️ **No
repair was made to it and no fault was ever found.** The meter sequence this document set out on
2026-11-17 — slot 8 pad 6 → slot 9 pad 5, then the rails, then `LOAD`, then `CLK` — was overtaken by
the rig being extended and re-seated, and the fault did not come back.

⚠️⚠️ **An intermittent that disappeared is not a fault that was fixed.** This is now the **second**
time on this rig: `row8` went from never-lit to lit on 2026-11-17 with no work done to it either. Two
of ten positions have changed state on their own. The most plausible mechanisms are all contact
mechanisms — a dry joint on slot 9's hand-soldered 20-pin header re-wetting or re-mating, a fin not
fully home, or contact pressure changing as nine more connectors were pushed down — but ❓ **which one
it was is not established and is not guessable from here.** This is precisely the failure class that
passes a still bench and fails in a flight case.

✅ **The swap test's conclusion still stands and is still the right tool:** the darkness was a
**position**, not a board, and both boards involved were exonerated on their own terms. What is lost
is the ability to localise it — the positional fault is no longer reproducible, so the candidate
table below it cannot now be walked. ⚠️ **Keep that table.** If position 9, or any position, goes dark
again, it is the first thing to read: see
[the dark fin is a POSITION, not a board](#-the-dark-fin-is-a-position-not-a-board--swap-test-2026-11-17).

#### What the five tests establish at ten fins

| Test | What it proves, panel-wide |
|---|---|
| **`o`** one row at a time | Rows 1–10 light **one by one, top to bottom, in order**. So chain order equals panel order for all ten, and **`PANEL_ROW` 0–9 is now read off the hardware** rather than assumed (0–7 were, as of 2026-11-17). It also proves all **nine** slot-to-slot cascade hops — slot *n* pad 6 (`/MAX_DOUT`) → slot *n+1* pad 5 (`/MAX_DIN`), in copper on the main board — and therefore the `MAX_DOUT` (`U1` pin 24) of chain slots 1 through 9, **including the two legs that had never carried data in their lives**. A slot that displays its own correct content also has its `LOAD` tap, its `CLK` tap, `+5 V` and both grounds |
| **`e`** odd/even toggle | All **six `DIG`** lines and all **eight `SEG`** lines good on all ten boards: no open `DIG` (which reads *tinted*, not dark), no dark column pair, no green/blue cathode bridge (which reads as one half going cyan on its own) |
| **`a`** all colours | All seven colours on every LED — **per-die** coverage, so no single dead die inside an LED. 🔑 **This discharges the full `a` pass that has been owed on `row7` and `row8` since 2026-11-15/17**, and it discharges it for all ten rather than those two |
| **`c`** single-LED chase | The only test that lights columns singly, so the only one that finds a bridge between two **adjacent** LEDs — and this rig has produced one before (the old `row10`'s `D2` green/blue cathode bridge, the 0.20 mm pad gap). Clean on all ten ⇒ the panel is free of adjacent-pad bridges today, and `PAIR_BIT` is confirmed on all eight pairs |
| **`r`** rainbow | ⚠️ **Makes no hardware claim.** It is a demo. Cosmetic note at ten fins: 160 positions is not a multiple of the 6-step wheel (160 = 26 × 6 + 4), so there is a two-step discontinuity at the `row10` step 16 → `row1` step 1 seam, as there was at eight and nine. `pos` peaks at 159, inside the 255 ceiling, so the [`r` colour-wrap limit](#-row8-validated--three-fins-on-one-chain-2026-10-21) of 15 fins is not in play |

#### ⚠️ What ten fins does NOT establish

Stated explicitly so this section is not read as a clean bill of health for the panel.

1. **The handling test — still owed on every fin, and the queue now has *two* boards that started
   working by themselves.** Flex the fin, re-seat its connector, re-run `a`. **Position 9 joins
   `row8` at the head of that queue.** Three repaired solder joints and two undiagnosed intermittents
   have only ever been tested on a still bench.
2. **Four of the nine commands were not reported at ten fins: `g`, `h`, `y`, `q`.** The important one
   is the **`h`-off / `g`-once / stable-for-60-s hold** — the only test that catches a chip quietly
   losing its registers, and the one that would catch a resistive `V+`, which is the fault `U1` pin 19
   has produced **twice** on this rig. The six-fin rig of 2026-11-10 passed all nine commands; the
   ten-fin rig has passed five. ⚠️ Say "five tests at ten fins", not "the panel is validated".
3. **The buttons.** This sketch never touches the 74HC165s — see `tests/row_board_button_test/`. No
   fin's buttons are validated beyond two rows, and the old `row10`'s `SW1`/`SW2` fault from
   2026-10-15 is still open.
4. **Slot 10's own `MAX_DOUT` is unexercised** — nothing is downstream of it. ✅ **And nothing ever
   will be, so this is a don't-care rather than a gap:** [the fin connector
   section](#connector-pinout--fin-20-pin-210) records that *"the last fin's `DOUT` goes nowhere
   unless the chain-integrity check is fitted"*, and it is not fitted. Unlike the `row8` DOUT worry of
   2026-11-17, there is nothing owed here.
5. **The main board beyond the fin bus, and the step-settings board, are still unpowered.** The ten
   fin slots, their rails and both serial chains' LED half are what this run exercised.

#### Power at ten fins

~**0.96 A** at the default `0x08` intensity and ~**1.80 A** all-white at full brightness, by the
sketch's own per-board figure. **Bench supply, not USB.** This is also why `g` stays the first
keystroke on any newly extended chain: `initChip()` runs **once**, 200 ms after the Teensy boots, and
it is the only thing that ever clears `SHUTDOWN` — a fin that is not powered and stable at that
instant never leaves power-on shutdown, sits dark for ever while receiving perfectly good digit
writes, and the MAX7219 has no register readback, so the state is invisible from the Teensy.

#### ✅ The total fin count is settled: TEN

The ❓ open item that ran between `README.md`'s *"3 of 10 row boards"*, this document's *"a sixth
fin"* and the dark-fin doc's *"fifteen more to populate"* (which implied **sixteen**) is **closed by
the build**: ten boards built, ten slots filled, and the main board carries exactly ten fin
connectors — which is what [Board Inventory](#board-inventory) has said all along (*Row | 10*, *"All
ten identical, including population"*). **Sixteen was wrong.** The two things that scale with this
number — the remaining inspection-pass scope and the power budget — are now fixed rather than
bracketed. ⚠️ Fixed in the docs on 2026-11-22; the stale "fifteen more" line in the dark-fin doc is
corrected there.

#### ⚠️⚠️ `BOARD_NAME` now collides with THREE historical board names

The sketch labels **chain positions** `row1`…`row10`, and it always has. The three-fin rig of October
called its *physical* boards `row8`, `row9` and `row10`, and the
[2026-11-17 swap](#-the-dark-fin-is-a-position-not-a-board--swap-test-2026-11-17) already parted the
labels from the boards. With ten slots now occupied, **all three of those names are ambiguous**, and
the repair history is a set of facts about *boards*:

| Fact | Board it belongs to |
|---|---|
| `/DIG_3` open at `U1` pad 7, repaired 2026-11-15 | the fin then in position 7 |
| `/DIG_2` open at `U1` pad 6, repaired 2026-10-19 | the October board called `row9` |
| `U1` pin 19 `V+` resistive, repaired 2026-10-19 | the same October `row9` |
| `U1` pin 19 `V+` bad joint, repaired 2026-11-10 | the "sixth fin" — ❓ still has no designator |
| `U1` `SEG_A` leg broken off, soldered to the stub 2026-10-21 | the October board called `row8` |
| `D2` green/blue cathode bridge; `SW1`/`SW2` stuck | the October board called `row10` |

🔑 **A position label cannot carry any of those, and marking the ten physical boards is now the
cheapest item on the whole owed list.** Paint dot, scratched number, label — then record which mark
sits in which slot, before anything is swapped again. Two positions have already changed behaviour on
their own; if a third does, the history has to be attachable to a board or it is worthless.

### ⚠️ EIGHT fins — raised 2026-11-15, `row7` REPAIRED, `row8` OPEN

**Status: `CHIPS = 8` Executed — awaiting validation. `row7` `/DIG_3` fault Validated and
repaired. `row8` Blocked — undiagnosed.**

> ⚠️ **SUPERSEDED IN PART, 2026-11-17 — `row8` IS NO LONGER OPEN.** At `CHIPS = 9`, test `o` lit rows
> 1–8 one by one in order; `row9` is now the only dark fin. See
> [`row8` — CLOSED 2026-11-17](#-row8--closed-2026-11-17-it-lights-first-time-ever) and
> [`row9` — dark, and the fault is isolated to ONE link](#superseded-the-pre-swap-isolation-kept--the-reasoning-was-right-the-conclusion-narrowed).
> The `CHIPS = 8` sections below are kept as the record of that rig; do not read them as current.
>
> ⚠️⚠️ **SUPERSEDED AGAIN, 2026-11-22 — THE RIG IS TEN FINS AND NO POSITION IS DARK.** `CHIPS = 10`,
> all ten boards built and fitted, and `o` `c` `r` `e` `a` all pass. The `a` and `c` passes owed on
> `row7` and `row8` below are **discharged**; the position-9 fault **disappeared undiagnosed**. See
> [TEN fins](#-ten-fins--all-ten-built-and-fitted-five-tests-pass--2026-11-22). Everything below is
> history.

#### ✅ `row7` — `/DIG_3` open at U1 pad 7. Found and repaired 2026-11-15.

`row7` stopped being dark after the `CHIPS = 8` upload, and test `e` then named the fault:
**odd designators white (correct), even designators YELLOW.** Yellow is red + green with **no
blue**, and blue on the even half is driven by exactly one line.

Located by reading pad→net off the row board's `.kicad_pcb` — **not** from a pin table — and
corroborated against the schematic. `/DIG_3` is a nine-node net and nothing else sits on it:

```
/DIG_3 = U1 pad 7 + pad 4 (blue cathode) of D2 D4 D6 D8 D10 D12 D14 D16
```

🔑 **Eight independent cathode joints cannot fail in one colour at one moment, so the single-fault
explanation is the U1 pad** — and U1 is hand-wired to its footprint, which is where all previous
faults on this rig have been. The human reflowed **pad 7** and reports it **fixed**. That makes the
rig **six faults, six for six a solder joint, never once a design fault.**

⚠️ **Pads 6 and 7 are adjacent and are now 2 for 2** — `row9`'s `/DIG_2` open in October and this
one. Inspect both together on every remaining fin; expect the next one in the same place.

❓ **A naming trap cost three wrong guesses before the netlist settled it**, and it is worth
recording because it will recur. The plane numbers are **global 0–5 across both halves and do not
restart on the even triple**, so blue — the *first* plane of each triple — is `DIG_0` on the odd half
but `DIG_3` on the even half. The bring-up sketch was printing bare `DIG_0/DIG_3` pairs with **no
odd/even marker and the odd plane listed first**, which pointed the diagnosis at `/DIG_1` and then
`/DIG_0` before the netlist resolved it to `/DIG_3`. **Fixed the same day:** `colourName()` and
`pushFrame()`'s comments now name the half *and* the U1 pad, since the pad is what gets reflowed.

| plane | colour | half / designators | U1 pad |
|---|---|---|---|
| `DIG_0` | blue | odd `D1 D3 … D15` | 2 |
| `DIG_1` | green | odd `D1 D3 … D15` | 11 |
| `DIG_2` | red | odd `D1 D3 … D15` | 6 ← `row9`'s open, 2026-10-19 |
| `DIG_3` | blue | even `D2 D4 … D16` | 7 ← `row7`'s open, 2026-11-15 |
| `DIG_4` | green | even `D2 D4 … D16` | 3 |
| `DIG_5` | red | even `D2 D4 … D16` | 10 |

⚠️ **What the repair does NOT yet establish**, stated so it is not read as a clean bill of health
for `row7`: a full `a` pass across all seven colours (only `e` has been reported); **the handling
test**, which this joint has less claim to than any other on the rig since the fin was handled and
heated minutes ago; and **pad 6 on this same fin**, adjacent to the pad just worked on — if the iron
disturbed it the odd half would read **cyan** (no red), so re-running `e` and confirming the odd half
is *still white* is the cheap check.

⚠️ **The discriminating test was offered but not run.** `a` on the blue step (even half goes
completely dark) would have confirmed the fault independently. The repair went ahead on the netlist
evidence instead — which was correct — so the fault is confirmed **by the repair working**, not by
the discriminating observation. Recorded for provenance.

#### ✅ `row8` — CLOSED 2026-11-17. It lights. First time ever.

**Status: Validated on the bench 2026-11-17** — superseding everything in the subsection below, which
is kept because its reasoning was sound at the time and the *way* this closed matters.

At `CHIPS = 9`, after one `g`, test `o` lit **rows 1 through 8 one by one, top to bottom, in order**,
with `row9` the only dark fin. For `row8` that settles, on its own terms and for the first time in its
life: its `V+` (`U1` pin 19), **both** ground pins, its `ISET` reference through `R17`, the `LOAD` line
reaching `U1` pin 12, its `MAX_DIN` path, and its LED matrix. The `row7`→`row8` crossover carries data.
`PANEL_ROW` entries 0–7 are now **read off the cable**, not assumed — previously only 0–5 were.

⚠️ **BUT NOBODY REPAIRED `row8`, AND THAT IS NOT GOOD NEWS.** It went from never-lit to lit with no
deliberate work done on it. Something changed by accident between the two runs — the most likely
candidate is the ribbon being re-seated when `row9` was cabled, and the others are the `g` press (the
first since `g` was restored, so `row8` may simply never have been configured) and heat/flex from the
adjacent `row7` pad-7 reflow. ❓ **Which of those it was is NOT established and is not guessable from
here.** A fin that starts working when a cable is disturbed is an **intermittent that moved, not a
fault that was fixed**, and it is precisely the failure class that passes a still bench and fails in a
flight case. `row8` is therefore the **first** fin to put through the still-owed handling test: flex
it, re-seat its connector, then re-run `a`.

#### ✅✅ `row7`'s pad-7 repair is VALIDATED, and `row8` passes `e` — 2026-11-17

**Status: Validated** — the human reports rows 7 and 8 **working** under test `e` at `CHIPS = 9`.

This is the discriminating observation the pad-7 repair had been missing, and it was explicitly owed:
`o` lights white, and a single open `DIG` line reads as **tinted, not dark**, which is exactly how
`row7`'s `/DIG_3` fault presented in the first place. So "it lights under `o`" never validated the
repair; `e` does. What `e` passing establishes on both fins:

- **All six `DIG` lines good.** Neither half dark, and neither half tinted — so no open `DIG`. On
  `row7` specifically that confirms **`/DIG_3` at `U1` pad 7 carries**, which is the repair itself, and
  that the **adjacent pad 6 (`/DIG_2`) was not disturbed by the iron** — the 2-for-2 pattern that
  prompted inspecting them together. An even half reading yellow would have meant pad 7 open again; an
  odd half reading cyan, pad 6.
- **All eight `SEG` lines good** on both fins — `e` lights one LED per `SEG` line in each step, so no
  dark column pair.
- **No green/blue cathode bridge** — that reads as a half going cyan on its own.

⚠️ **Still owed on `row7` and `row8`, so this is not a clean bill of health:**

1. **The handling test, and `row8` is now FIRST in the queue for it.** `row8` lights having had no
   repair done to it (see above) — a connector or joint changed state on its own. Flex the fin,
   re-seat its connector, re-run `a`. A fin that passes a still bench and fails when flexed is the
   exact failure class this rig keeps producing, and `row8` is the strongest candidate on the panel.
2. ~~**A full `a` pass across all seven colours.**~~ ✅ **Discharged 2026-11-22** — `a` passed at
   `CHIPS = 10`, on all ten fins. `e` covers every `DIG` and every `SEG` line; what `a` adds is
   per-die coverage of the mixes, a single die out of three on one LED.
3. ~~**`c`** on both fins~~ ✅ **Discharged 2026-11-22** — `c` passed at `CHIPS = 10`, on all ten
   fins. It is the only test that lights columns one at a time, so the only one that finds a bridge
   between two adjacent LEDs.

⚠️ **Item 1, the handling test, is NOT discharged** and is the one that matters most here — see
[what ten fins does not establish](#-what-ten-fins-does-not-establish).

#### 🔑 THE DARK FIN IS A **POSITION**, NOT A BOARD — swap test, 2026-11-17

**Status: Validated by the swap. Both boards are good; the fault is in the position-9 harness.**

> ⚠️ **THE FAULT IS GONE AND WAS NEVER FOUND, 2026-11-22.** At `CHIPS = 10` every position lights,
> position 9 included, with **no repair made to it** and none of the meter steps below ever run. The
> *reasoning* in this section is unaffected and the candidate table is still the right thing to read
> if a position goes dark again — but it can no longer be walked, because the fault is not
> reproducible. **This is the second position on this rig to start working on its own** (`row8` was
> the first), which moves the handling test from owed to overdue. See
> [the dark position 9 is gone](#-the-dark-position-9-is-gone--and-it-was-never-diagnosed).

The two fins in chain positions 8 and 9 were physically exchanged. Result:

| | Before the swap | After the swap |
|---|---|---|
| **Position 8** | board "row8" — **lights** | board "row9" — **lights, all white** |
| **Position 9** | board "row9" — **dark** | board "row8" — **dark** |

🔑 **The darkness stayed with the position while both boards lit in position 8.** That exonerates both
boards, and it does so on their own terms rather than by inference: each has now been observed
receiving and displaying correctly in position 8, which proves for each one its `MAX_DIN` path, its
`V+` (`U1` pin 19), **both** ground pins, its `ISET` reference through `R17`, `LOAD` reaching `U1`
pin 12, and its LED matrix. ✅ **The new fin added on 2026-11-17 is not faulty** — it drove all
sixteen LEDs white on its first successful run.

So the fault is in whatever the swap left **unchanged**, which is the harness serving position 9:

| # | Candidate | Note |
|---|---|---|
| 1 | The `MAX_DOUT`→`MAX_DIN` **crossover into position 9** (`J15` pad 6 → next `J15` pad 5) | Hand-made, newest on the rig, made 2026-11-17, has never carried data |
| 2 | The **`LOAD` tap** at position 9 (`J15` pad 8) | Straight-through from the Teensy. No `LOAD` = nothing ever latches = dark for ever, with the chip otherwise alive |
| 3 | The **`CLK` tap** at position 9 (`J15` pad 7) | Straight-through. No clock = nothing shifts in |
| 4 | The **+5 V tap** at position 9 (`J15` pads 2/4/10/18/20) | Unpowered reads identical to all of the above |
| 5 | The **GND tap** at position 9 (`J15` pads 1/3/9/11/17/19) | Same |

⚠️ **ONE TWO-FAULT ALTERNATIVE IS *NOT* EXCLUDED, and it is not far-fetched on this rig.** If the
fault were "the `DOUT` of whichever board sits in position 8", it would survive the swap too — because
**neither board's `U1` pin 24 has ever carried data.** Position 9 was the end of the chain for the new
board, and the other board was dark until today, so both DOUTs are unproven. That needs *two*
independent open joints, so a single positional fault is the better explanation and should be chased
first — but pin 24 is a hand-wired leg, and **five of five faults on this rig have been solder
joints**, so do not treat it as ruled out.

⚠️⚠️ **CORRECTION 2026-11-17 — THERE ARE NO CABLES TO SWAP. THIS RIG IS ON THE MAIN BOARD BUS.** An
earlier revision of this section recommended exchanging the two crossover cables. That advice came
from the rainbow sketch's "Wiring, as on the bench 2026-10-20" block, which describes hand-made
`J15`-to-`J15` crossover wires — **a rig that no longer exists.** The fins now plug into the main
board, which routes the cascade **in copper**: slot *n* pad 6 (`/MAX_DOUT`) → slot *n+1* pad 5
(`/MAX_DIN`), confirmed by the human 2026-11-17 and consistent with
[the pad-for-pad fin/bus agreement](#connector-pinout--fin-20-pin-210) (`J15` on the fin,
`J1` on the main board, identical nets on identical pads). 🔑 **That stale comment block is what
produced two turns of unusable advice, and it is the reason the sketch header was cut back to bare
code the same day.**

**So the crossover is a PCB trace, and the candidate list re-ranks.** The highest-prior suspect is no
longer a wire — it is the **slot-9 header's solder joints on the main board**, which are hand-soldered
through-hole, on a rig where **five of five faults have been solder joints**. A fabricated trace
failing open is possible but much less likely than a dry joint on a 20-pin connector.

Meter at the main board, fins removed — easier than probing the fins, and the pad numbering is
identical:

| Order | Measure | Looking for |
|---|---|---|
| 1 | **Slot 8 pad 6 → slot 9 pad 5** | The cascade trace plus **both** headers' joints. This is the single most likely fault |
| 2 | **Slot 9 pads 2/4/10/18/20 (+5 V)** and **1/3/9/11/17/19 (GND)** | A board with no rail cannot do anything, and unpowered reads identical to every other candidate |
| 3 | **Slot 9 pad 8 (`/MAX_LOAD`)** against slot 8's pad 8 | Bussed in parallel. No `LOAD` = nothing ever latches = dark for ever with the chip otherwise alive |
| 4 | **Slot 9 pad 7 (`/MAX_CLK`)** against slot 8's pad 7 | Bussed in parallel. No clock = nothing shifts in |
| 5 | Only then, with a fin fitted: `U1` pin 19 (`V+`) against pin 9, **under load** | A reading at the supply is not a reading at the pin — pin 19 has been falsely cleared twice on this rig |

⚠️ Probe connector **pins and chip legs**, not pads: a pin not wetted to its pad reads perfect
pad-to-pad. ⚠️ Do not use the finger/floating-input test to localise — pressure travels through the
package and localises to the chip, not the pin.

**`U33` (74AHCT125) is not a suspect here.** It buffers the Teensy's `DIN`/`CLK`/`LOAD` into the head
of the chain; the slot-to-slot cascade does not pass through it. It also means the 3.3 V `V_IH`
argument that applies to the bench rig does not apply to the module.

⚠️⚠️ **THE BOARD NAMES AND THE PHYSICAL BOARDS HAVE NOW PARTED COMPANY.** `BOARD_NAME` in the sketch
labels **chain positions**, not boards — slot 7 prints "row8" and slot 8 prints "row9" whatever is
plugged in. After this swap the board the serial log calls "row8" is physically the fin added on
2026-11-17, and vice versa. This is the
[unreconciled board naming](#) problem biting in real time, and it will corrupt the repair history if
left: **mark the two physical boards** (paint dot, label, scratched number) before anything else is
swapped, and record which mark sits in which position. Repair facts — `row7`'s pad 7, the old `row9`'s
pad 6, the `SEG_A` stub, the two pin 19 joints — are facts about *boards*, and a position label cannot
carry them.

---

##### Superseded: the pre-swap isolation (kept — the reasoning was right, the conclusion narrowed)

**Status at the time: Blocked — isolated to at-or-beyond position 8's `DOUT`. The swap then showed it
was the position, not that board.**

`row9` was added at chain position 9 on 2026-11-17 and is the **only** dark fin: rows 1–8 light in
order. 🔑 **That isolates the fault to at or beyond `row8`'s `U1` pin 24 (`MAX_DOUT`).** The reasoning,
which is worth keeping because it is the whole value of test `o`:

In the cascade, the word for the farthest slot is sent **first** and shifts through every chip ahead of
it. So each of rows 2–8 displaying its *own* correct slot proves the `MAX_DOUT` of every chip ahead of
it carries — `row1` through `row7`, seven DOUTs, all proven. **The one link nothing has ever
exercised is `row8`'s own DOUT**, because until today nothing downstream of `row8` existed and `row8`
itself was dark. It is a hand-wired leg that has never carried data in its life, on a rig where **five
of five faults have been solder joints**.

⚠️⚠️ **`g` AND `y` CANNOT SETTLE THIS, and that is a departure from the usual dark-fin flow.** Both
commands have to shift through all eight chips ahead of `row9` to reach it — `DISPTEST` is still just a
register write. So if the data path is broken, `row9` is dark under `y` and was never reached by `g`,
and **neither result says anything about `row9`'s own power, `ISET` or matrix.** The data path must be
settled *first*; any verdict on `row9` itself taken before that is an inference, and this rig has
already had pin 19 `V+` falsely cleared twice by exactly that move.

Candidates, in order — cheapest and most likely first:

| # | Check | Why it is here |
|---|---|---|
| 1 | Continuity, `row8` connector `J15` **pad 6** (`MAX_DOUT`) → `row9` connector `J15` **pad 5** (`MAX_DIN`) | The newest cable on the rig, made 2026-11-17, has never carried data. Pads 5 and 6 sit directly opposite each other. Zero disassembly |
| 2 | Continuity, `row8` `U1` **pin 24 LEG** → `row8` `J15` **pad 6** | The DOUT joint itself. ⚠️ Probe the **leg**, not the pad: a leg that is not wetted to its pad reads perfect pad-to-pad. Hand-wired, never exercised |
| 3 | Continuity, `row9` `J15` **pad 5** → `row9` `U1` **pin 1** (`MAX_DIN`) | The receiving end |
| 4 | `row9` `U1` pin 19 (`V+`) referenced to pin 9, **under load**; both ground pins; `ISET` through `R17` | Only after 1–3 pass. `row9` has never been seen lit, so all of this is unproven — **measure it, do not infer it** |

⚠️ **Do not use the finger/floating-input test to localise this.** Pressure travels through the
package, so a finger localises to the *chip*, not the pin — on this rig that sent a repair to pin 12
when pin 19 was the fault.

**The one-move alternative to metering:** physically **swap the fins in positions 8 and 9**. If the
dark fin follows the board, the board is at fault; if position 9 stays dark with a known-good board in
it, the fault is `row8`'s DOUT or the new crossover. One move, no meter, and it discriminates cleanly.

Pad and pin provenance: `J15` pad 5 = `MAX_DIN`, pad 6 = `MAX_DOUT`, read off the fabricated board and
recorded in the rainbow sketch's `J15` pinout block, which supersedes this document's older table.
`U1` pin 24 = `DOUT`, pin 1 = `DIN`, pin 12 = `LOAD`, pin 19 = `V+`, pin 9 = `GND` — MAX7219 datasheet
(workspace root, Rev 3, 7/97) p.2.

#### The `CHIPS = 6` → `CHIPS = 8` change itself

The sketch was raised from six fins to eight at the human's request: `CHIPS = 8`, `BOARD_NAME`
extended to `row1`…`row8`, `PANEL_ROW` the identity `{0,1,2,3,4,5,6,7}`. Both `static_assert`s are
satisfied and **it compiles clean for Teensy 4.1**. Nothing in the sketch's executable path was ever
hardcoded to six — every test, the frame emitter, the `n` row-select parser and the `target` mask all
derive from `CHIPS` — so **the 8-fin change was code-complete as soon as those three constants moved.**
The comments and help text were not, and that is what the 2026-11-15 pass corrected.

⚠️ **The fins do not work.** Reported by the human, and the before/after pair is the informative part:

| Build | `row7` | `row8` |
|-------|--------|--------|
| `CHIPS = 6`, eight boards cabled | **partially lit** | dark |
| `CHIPS = 8` | **dark** | dark |

🔑 **Why a more correct frame made `row7` worse.** The cascade is *one* continuous 128-bit shift
register, but a `CHIPS = 6` frame is only 96 bits. Those 96 bits never reach slots 6 and 7 inside
their own frame; instead each frame shoves the *previous* frame's contents 96 bits further along, so
the two far fins latched **misaligned fragments of old frames** — effectively random register/value
pairs. A stray `SHUTDOWN` (`0x0C`) `= 0x01` plus a few stray digit writes is all it takes to light
some LEDs. So "`row7` partially on" was **garbage being accidentally decoded**, and that garbage was
*also* acting as an unintended config re-send that kept the chip awake. Raising `CHIPS` to 8 removed
the accidental wake-up. **The chip did not get worse; the lie stopped.** ❓ Inferred from the symptom,
not measured.

⚠️ **A short frame does not leave the far chips idle — it feeds them nonsense.** This is the converse
of the "a full-length frame sent to a rig with fewer boards still works" property noted above, and it
is worth stating explicitly because the two read as symmetrical and are not.

🔑 **The first thing to try is `g`, and it costs one keystroke.** `initChip()` runs **once**, 200 ms
after the Teensy boots, and it is the only thing that ever clears `SHUTDOWN`. A fin that is not
powered and stable at that instant never leaves power-on shutdown — and will then sit dark **for
ever** while receiving perfectly good digit writes it does not display. The MAX7219 has no register
readback, so **this state is invisible from the Teensy** and can only be excluded by re-sending the
config. Going six → eight fins raised the draw at the default `0x08` intensity from ~0.57 A to
~0.77 A (full white: ~1.08 A → ~1.44 A), which makes a sag at switch-on *more* likely, not less.

| Observation | Reading |
|---|---|
| Fins light after `g` | They had never been configured. **The boards are fine** — chase the 5 V rail at the fin and the power-up order |
| Still dark after `g` | They are not accepting config at all → go to `y` (slot probe), which removes shutdown, scan limit, decode, intensity and the whole transpose from the question |
| `o` run next | Reads the **cable** — confirms the two new `row6→row7` and `row7→row8` crossovers carry data and that no slot is paralleled |

⚠️ **The last *n* fins dark, and only the last *n*, is ONE fault — at the crossover *into* the first
dark fin.** Everything behind a dead `DOUT→DIN` is starved too, so two dark fins is still one broken
joint. Fix that before suspecting two boards. The two new crossovers are the only cable that changed.

❓ **What the symptom appears to establish, stated as inference so nobody promotes it.** For `row7` to
have been lit *at all*, bits must have been arriving at its `DIN`, and the datasheet says a chip at
power-on is blanked **and** in shutdown — so something had to write it awake. That argues `row7` has
`V+`, both grounds, `ISET` and a working matrix, and that the `row6→row7` crossover carries data.
⚠️ **It is not a measurement and it clears no pin.** On this rig **five of five faults have been
solder joints**, and **pin 19 `V+` has been falsely cleared twice** by exactly this kind of reasoning.
**`row8` has never been seen lit at all, so nothing whatsoever about `row8` is established** — its
`V+`, its grounds and its `ISET` are all unproven. Meter them; do not infer them.

⚠️ **Also note this cuts *against* blaming logic levels.** `row7` and `row8` are the two fins
*furthest* from the Teensy, so they are the two driven most comfortably in spec on `DIN` — by the
previous chip's `DOUT` at a full 5 V swing. Only `row1` is driven out of spec.

❓ **`PANEL_ROW` entries 6 and 7 are unproven.** A dark fin tells you nothing about its *order*, so if
`row7`/`row8` light after `g` and come up in the wrong position, **that array** is what changes, not
the cable.

⚠️ **Cosmetic, recorded so it is not mistaken for a mapping bug:** at eight fins the `r` rainbow no
longer meets itself cleanly at the wrap. 128 positions is not divisible by the 6-step colour wheel
(128 = 21 × 6 + 2), so there is a two-step discontinuity at the `row8` step 16 → `row1` step 1 seam.
At six fins it was exact (96 / 6 = 16). `r` is a demo and makes no hardware claim.

### ✅✅ SIX fins, ALL NINE COMMANDS — LED SIDE VALIDATED 2026-11-10

⚠️ **Scope: this section covers SIX fins only.** It is the record of the six-deep rig and makes no
claim about `row7` or `row8` — see the open fault immediately above. Every "six" and "96" in it is
deliberate and must not be renumbered to eight.

The sketch was raised from three fins to six at the human's request (`CHIPS = 6`, `BOARD_NAME`
`row1`…`row6`, `PANEL_ROW` the identity `{0,1,2,3,4,5}`), uploaded by the human, and **the whole
suite passed on a six-deep cascade: the five tests `a` `o` `e` `c` `r` and the four diagnostics `g`
`h` `y` `q`.** 🔑 **This is the LED side of six row boards fully brought up.**

**What each one establishes**, with the discriminating observations confirmed explicitly rather than
taken from "it works":

| Test | Observation | What it establishes |
|---|---|---|
| `o` | **Six rows lit one at a time, top to bottom, in order** | ✅ Chain order and `PANEL_ROW` are **read off the cable for all six rows**, not assumed. ✅ **All five `MAX_DOUT` crossovers carry data** and **no slot is paralleled** — a straight ribbon would have lit several rows at once |
| `c` | **One dot, sweeping smoothly left to right, never two LEDs together** | ✅ **No adjacent-pad bridge on any of the six fins** — `c` is the only test that can see one, since `a` and `e` light neighbours anyway. ✅ 🔑 **`PAIR_BIT = {6,5,4,3,2,1,0,7}` is confirmed in full, pairs 3–7 included** |
| `e` | Passes | ✅ **Every `SEG` line and both `DIG` triples good on all six fins** — no dark column pair (a `SEG` line), no dark half (a `DIG` triple), no half reading cyan on its own (a green/blue cathode bridge) |
| `a` | Passes across all 96 LEDs | ✅ Every die lights, in every colour the 3-bit code can make |
| `g` / `h` | **`h` off, `g` once, stable for 60 s** | ✅ 🔑 **The important one.** Two of these fins have a **repaired pin 19 `V+` joint**, and a resistive `V+` *is* the `row9` register-corruption fault — right for a moment after a config write, then degrading below POR. 60 s with the auto re-send **off** is what excludes it. It held |
| `y` | Passes per slot | ✅ `DISPTEST` overrides shutdown, scan limit, decode, intensity and the digit registers, so this confirms `LOAD`, `V+`, **both** grounds, `ISET` and the matrix on their own terms. ✅ It also runs at **full duty, ~180 mA** on the active `DIG` line — so **the two repaired `V+` joints have now carried full per-board current and held** |
| `q` | Passes | ✅ Frame length and slot order on the wire are what the sketch intends |
| `r` | Runs | A demo — no hardware claim either way |

⚠️ **What the 60 s hold and `y` do *not* cover, recorded so it is not re-derived later: neither is a
millivolt measurement.** A repaired joint that is marginal-but-adequate today reads **identically to
a good one** in both tests. For a margin figure rather than a pass/fail, compare pin 19 to pin 9
under `p0` against a known-good fin —
[Step 3](16-channel-sequencer-dark-fin-diagnosis.md#step-3--the-live-test-when-step-1-showed-real-current).
Not done, and not required while it holds.

🔑 **This closes the `PAIR_BIT` question open since 2026-10-21.** The order of pairs 3–7 had never
been walked column by column: the old `b` pair walk was dropped in the four-test refactor and nothing
since lit columns individually. `c` does it per LED, and the sweep was smooth.

🔑 **It also retires the three-fin rig's biggest unknown.** The `row3→row4→row5→row6` crossovers had
never carried a chain, and `PANEL_ROW` for rows 4–6 was an assumed identity on a rig that has had
chain order and panel order disagree before (the 2026-10-19 `row9`/`row10` swap). Both are now facts.

**Still owed — the LED side is validated, the fins are not finished:**

| Owed | Why it still matters |
|---|---|
| ⚠️ 🔑 **The handling test — now the only hardware gap on the LED side** | Three repaired joints on three of these boards — `row8`'s `SEG_A` **stub**, and **two pin 19 `V+` joints** — have only ever been tested on a **still bench**. Flex each fin, then re-run `a`. A joint that passes at rest and fails when flexed is the exact failure class this rig keeps producing, and these fins are destined for a panel that gets handled |
| ⚠️ **The buttons** | Out of scope for this sketch — it never touches the 74HC165s. See `tests/row_board_button_test/`. **No fin's buttons are validated beyond two rows** |
| The main board and the step-settings board | Still unpowered |

**Supply, at the figures the sketch now carries:** ~0.57 A for `a`'s white step at the `0x08`
default, ~1.1 A if intensity is raised to `0x0F`. ⚠️ Bench supply, not USB — and a sagging rail
mimics the register-corruption fault above, so measure 5 V **at a fin, under load** before suspecting
a joint.

❓ **Open — the board naming is unreconciled, and it orphaned three live reliability facts.** The
three fins on the bench to 2026-10-21 were `row8`, `row9` and `row10`; the fourth was only ever "the
dark fin". The six are now `row1`…`row6` and **nothing records which old board is which new name.**
So `row8`'s `SEG_A` stub joint, `row9`'s repaired `/DIG_2`, and the dark fin's pin 19 `V+` joint are
all facts about specific physical boards that can no longer be addressed. ⚠️ **This is why the
handling test above cannot be targeted yet** — whole-block tests like `a` and `c` cover all six at
once and sidestep the gap, but flexing *the board with the stub joint* requires knowing which one it
is. The sketch keeps the old names wherever a comment is about a specific board, flagged. **Settle
the mapping from the boards themselves; do not infer it.**

❓ **Open — how many of the six fins are switch-populated is not recorded.** Three were, as of
2026-10-21. The sketch's help text no longer claims otherwise.

> ⚠️⚠️ **SUPERSEDED AGAIN 2026-11-10 — the sketch is now SIX fins, `row1`–`row6`.** See
> [Six fins, all nine commands validated](#-six-fins-all-nine-commands--led-side-validated-2026-11-10).
> Everything below describes the three-fin rig: `CHIPS = 3`, the ~540 mA figure and the
> `row8`/`row9`/`row10` names are all historical as of that date.
>
> ⚠️ **SUPERSEDED 2026-10-20 — `row8` was fitted and the sketch was refactored to four tests.**
> ✅ **Status: VALIDATED 2026-10-21** — see [`row8` validated](#-row8-validated--three-fins-on-one-chain-2026-10-21).
> The chain was **three** fins,
> `Teensy → row8 → row9 → row10`, with `row8` both the near board and the **top** panel row, so
> `PANEL_ROW` is the identity `{0,1,2}`. `CHIPS = 3`; all-white is **~540 mA** at full brightness and
> the default `intensity` is now **`0x08`** (the rig moved off the Uno 5 V rail onto the bench supply).
> ✅ The chain order and the panel order were **stated by the human here, and have since been
> read off the cable by `o`** (2026-10-21) — they agree, so `PANEL_ROW` is confirmed as the identity.
>
> **The command table and the mode discussion in the rest of this section describe the old sketch.**
> The diagnostic modes were deliberately removed: their job was to chase faults that all turned out to
> be **solder joints**, so the sketch keeps the tests and drops the hypothesis-ranking machinery. The
> mapping, for anyone following an older instruction here:
>
> | Was | Now |
> |-----|-----|
> | `z` chain test, `y` slot probe | **`o`** — one row at a time, top to bottom. Also the row-order check |
> | `a` all-same-colour cycle | **`a`** — unchanged |
> | `p` plane walk | **`e`** — odd/even toggle, the SEG + DIG check |
> | `b` pair walk | **`c`** — the chase, added 2026-10-21. One LED at a time, so it walks columns per LED rather than per pair. See [the fifth test](#-a-fifth-test-added-the-c-chase--executed-awaiting-validation-2026-10-21) |
> | `r` rainbow | **`r`** — unchanged, still a demo and still the wrong colour test |
> | `k` `m` `t` `w` `s` `d<n>` `x` `q` `g` `h` `v` | **removed** — ⚠️ but `g`, `h`, `y` and `q` were **restored 2026-11-08**, because the dark-fin procedure was asking for commands the sketch no longer had. See [Dark fin diagnosis → Tooling](16-channel-sequencer-dark-fin-diagnosis.md#tooling--the-four-diagnostics-restored-2026-11-08). `k` `m` `t` `w` `s` `d<n>` `x` `v` are still gone |
>
> ⚠️ **Two letters were reused with new meanings, which is the trap in following the old column.**
> **`c`** was a removed diagnostic and is now the chase. **`p`** was the plane walk and is now
> `p<n>`, a *static* hold of one column pair for metering — not an animation at all.
>
> Retained from the old sketch because they are live fixes rather than history: the `LOAD`-high
> `delayMicroseconds(1)`, the `PAIR_BIT` map, the B/G/R plane order, and `D1` being the rightmost LED.
> ❓ **Not yet reconciled:** the postmortems and the current-budget tables further down this section
> still assume two boards and the old mode letters.

| New command | What it does |
|---|---|
| `z` | **Chain test — run this first on a new cable.** Board 1 alone white, then board 2 alone, alternating. Deliberately ignores the board target, because the whole question is which board answers which 16-bit slot |
| `y` | **Slot probe — use this when a board is dark.** `DISPTEST` = 0x01 in one slot at a time, which overrides the entire chip and so removes scan limit, intensity, decode, shutdown, the digit registers and the transpose from the question |
| `q` | Dump the next 8 frames to serial byte for byte — proves the frame length and the slot order without a scope |
| `n1` / `n2` / `nb` | Address only the near board / only the far board / both (default) |
| `i` | Print the chain, which index is which fin, and the current target |

**`z` is the only mode that separates the two cable cases**, and the distinction matters because the
wrong cable still lights both boards:

| `z` shows | Verdict |
|---|---|
| One board at a time | ✅ Cascade works, `MAX_DOUT` carries data — **the new result** |
| Both lit together | Straight-through cable. Unplug it — two `DOUT` pins are tied together |
| Board 2 never lights | `MAX_DOUT` link open, or no 5 V / no GND on board 2 |
| Board 1 never lights | Near board or Teensy wiring, not the chain |

⚠️ **The boot-time display test does *not* prove the cascade.** It sets `DISPTEST` on every chip, so a
straight-through cable lights both boards there too. Only `z` tells the two cables apart.

⚠️ **Only board 1 is driven out of spec on this rig.** Board 2's `DIN` comes from board 1's `DOUT`,
which is a real 5 V swing (V_OH = V+ − 1 = 4 V), whereas board 1's `DIN` is the Teensy's 3.3 V against
a V_IH of 3.5 V. **Board 2 therefore has better signal margin than board 1** — so a board 1 that
glitches while board 2 stays clean is that, not a soldering difference. This does not retire `U33`;
see the margin note in [the 2026-10-14 bring-up](#-row-board-bring-up--validated-2026-10-14).

**Not covered by this run.** The new board's `SW1`–`SW16` and its whole 74HC165 chain — **the buttons
are not wired on it yet** (2026-10-17), and this sketch touches no '165 signal. `J15.12` (+3.3 V) is
likewise unused on the new board. The '165 chain's own board-to-board link (`J15.14` `165_QH` → next
`J15.13` `165_SER_IN`) is a second crossover and is **not** part of this test.

#### ⚠️ Interim supply is an Arduino Uno 5 V rail — default intensity dropped to 0x02 (2026-10-17)

**The two-fin bench rig is powered from an Arduino Uno's 5 V, not the module's bus.** A USB-powered
Uno's 5 V arrives through a ~500 mA polyfuse and the Uno itself wants ~50 mA of that, so the
~360 mA that two boards all-white would draw sits uncomfortably close to the limit. The sketch's
default `intensity` is therefore **0x02, down from 0x08.**

The intensity register is a **duty cycle**, (2N+1)/32, so the saving is real and computable:

| `intensity` | Duty | Two boards all-white |
|---|---|---|
| `0x08` (old default) | 17/32 ≈ 53% | ~360 mA |
| `0x02` (new default) | 5/32 ≈ 16% | **~105 mA** |

⚠️ *Derived from this doc's own ~180 mA-per-board figure at the drawn 33 kΩ RSET, not measured on the
bench.* Raise with `+` once the real 5 V bus is in; intensity goes to every chip in one
`maxWriteAll()`, so both boards brighten together.

🔑 **The LEDs are now faint by design, and the sketch says so at boot.** The comment this default
replaced warned that 0x02 is "dim enough to read as *not working*" — that warning still holds, it is
just now the deliberate setting. **Do not call a die dead at 0x02**, and judge colour only at a
brightness where all three primaries read clearly. `setup()` and the `?` help both print this.

⚠️⚠️ **Display test ignores the intensity register, so it is not covered by any of the above.** The
datasheet has display-test mode *override but not alter* all controls, intensity included — every die
lights at full drive whatever `intensity` says. Three places do this:

| Where | Boards lit | Worst-case draw |
|---|---|---|
| The 1.5 s test in `setup()` | **both** | ~360 mA — **the highest-current moment in the sketch** |
| `t` mode | **both** | ~360 mA |
| `y` slot probe | one at a time | ~180 mA |

**So on this rig the boot display test is the most likely thing to brown out the Uno — and a
brown-out there looks exactly like a dead board.** If it happens, shorten or drop that block in
`setup()`; it is a convenience, and `t` runs the same test on demand. Lowering `intensity` will not
help, because display test does not obey it.

#### 🔶 Far board dark while its chip is alive — open, 2026-10-17

**Symptom as reported on the bench.** With the crossover fitted the LEDs do not light; **disconnect
`MAX_DOUT`→`MAX_DIN` and `row9`'s LEDs light and blink.**

✅ **The frame length is not the cause — verified by code audit, not by assumption.** Every write path
in the sketch funnels through one `maxFrame()`, which loops `c = CHIPS-1 … 0` and sends two bytes per
chip inside a single `LOAD` pulse: **4 bytes = 32 bits per frame, 6 frames per refresh**, far slot
first. There is no 16-bit write left in the sketch. The `q` command now dumps the next 8 frames byte
for byte so this can be read off the console rather than trusted.

🔑 **`row9` blinking when its `DIN` is DISCONNECTED is not evidence that the cascade works — it is
evidence of a floating input.** `row9` has `CLK` and `LOAD` (they are straight-through), so with `DIN`
open the chip clocks in whatever its floating input picks up and latches it: random register writes,
which present as flickering LEDs. That reading also establishes three useful facts — `row9` is
powered, its `U1` is out of shutdown, and `CLK`/`LOAD` reach it.

🔑 **`row9` going cleanly dark when the link IS fitted means it is receiving stable data** — a driven
input, latching consistent all-zero or blanking words, rather than noise. So the question is not
"does anything arrive" but "does the *right* 16-bit slot arrive".

✅ **The chain itself is proven good, in both directions — board-swap test, 2026-10-17.** The human
moved `MAX_DIN` to put each board first:

| Chain order | `row10` | `row9` |
|---|---|---|
| Teensy → `row10` → `row9` | ✅ works | ❌ dark |
| Teensy → `row9` → `row10` | ✅ works | ❌ dark |

🔑 **The fault follows the board, not the chain position.** With `row9` first, `row10` lit — which
means `row9`'s MAX7219 accepted data on pin 1, clocked it through its shift register and delivered it
on pin 24 correctly. **This closes `MAX_DOUT`** (both boards' `DOUT` have now carried a working
chain) and retires the pin-24-joint hypothesis below. It also exonerates the crossover cable, the
sketch's slot order and the 32-bit frame length.

**Proven good on `row9` by this test:** pin 1 `DIN`, pin 13 `CLK`, pin 24 `DOUT`, pins 4 and 9 `GND`.

⚠️ **This list used to include pin 19 `V+`, and that was the error that cost two sessions.** `DOUT`
passing a chain proves `V+` is adequate for the logic core at milliamps — it says nothing about
180 mA driver pulses through a resistive joint, which is what pin 19 turned out to be. See
[the 2026-10-19 block](#-solved--row9-was-two-bad-solder-joints-and-one-is-still-open-2026-10-19).

🔑 **`DOUT` vouches for `DIN` and `CLK` only — never for `LOAD`.** `DOUT` is the raw shift-register
output delayed 16.5 clocks; it forwards data whether or not the chip ever latches. `LOAD` (pin 12) is
what moves the shift register into the registers, and **a chip whose `LOAD` never arrives never
latches, so it stays in its power-on state — which the datasheet defines as shutdown with the display
blanked.** Dark while forwarding perfectly. That is exactly the symptom, and it is the one signal the
swap test cannot speak to. `LOAD` is a shared bus line and `row10` latches off it, so the signal is
good at the source; any break is in the path *to* `row9` — the jumper to `J15.8`, the internal trace,
or the pin-12 joint.

#### 🔑 Diagnosed: `row9`'s `SCANLIMIT` register never takes (2026-10-17)

**Running `row9` alone, it displays — but only `DIG_0`.** In the default `a` mode the odd LEDs toggle
blue/dark; in `r` the odd LEDs show blue-or-dark and nothing else. Both decode to the same thing:

| Observation | Reading |
|---|---|
| Blue only | Blue *is* `DIG_0` for the odd/lower half |
| Odd columns only | Only `DIG_0` is getting a scan slot |
| `a` toggles on B, C, M, W and is dark on R, G, Y | Exactly the four `ALL_COLOURS` entries containing blue |
| `r` marches blue along the odd columns | The three `WHEEL` entries containing blue, phase-shifted |

🔑 **The MAX7219's power-on default for `SCANLIMIT` is `0x00` — scan `DIG0` only.** `row9` is sitting
at that default instead of the `0x05` `initChip()` writes.

✅ **It is not open `DIG_1`–`DIG_5` pins — `row9` has been seen blinking RED.** Red requires `DIG_2`
(odd columns) or `DIG_5` (even); it can never come from `DIG_0`. So a non-`DIG_0` line has
demonstrably worked, and five simultaneously-open pins is excluded. At that moment the registers held
garbage *including* a non-zero `SCANLIMIT`, which is why other digits scanned.

**So `row9`'s chip, LED matrix, `DIG` lines, `LOAD`, `R17`/`ISET` and `SHUTDOWN` are all fine. One
config register is wrong.**

🔑 **Why only a config register — the asymmetry that hid this for two sessions.** The loop rewrites the
six digit registers ~50 times a second; `SCANLIMIT`, `DECODE`, `INTENSITY` and `SHUTDOWN` are written
**once**, in `setup()`. So with rare bit corruption on `DIN`:

- a corrupted **digit** write is invisible — one bad frame in fifty, gone in 20 ms
- a corrupted **config** write is **permanent** — there is no second attempt

**Rare errors are invisible on refreshed registers and permanent on one-shot ones.** That single fact
explains this symptom, the earlier "blinked red then went dark" (a corrupted `SHUTDOWN`), and why
`row10` looks perfect on identical code and the same bus.

> ⚠️ **CONTRADICTION FOUND 2026-11-08 — the `0.7 × V+` formula is not in our copy of the datasheet,
> and the diode plan depends on it.** `MAX7219.pdf` in the workspace root (Maxim 19-4452; **Rev 3,
> 7/97**) p.3, LOGIC INPUTS, specifies **`V_IH` minimum = 3.5 V as a flat number**, with no supply
> term, under the table-wide condition `V+ = 5 V ±10%`. Nowhere on that page is `V_IH` given as a
> fraction of `V+`.
>
> **At V+ = 5 V this changes nothing** — both readings give 3.5 V, so every "3.3 V is 200 mV short"
> statement in this document still stands, and so does the case for `U33`.
>
> 🔑 **It changes the diode proposal completely.** Dropping `V+` only lowers `V_IH` *if* the
> threshold tracks the supply. On a flat 3.5 V spec, one diode (V+ = 4.7 V) still faces 3.5 V, and
> the recorded "10 mV of margin" calculation does not hold. Two diodes (V+ ≈ 4.1 V) put the part
> outside the ±10 % window the spec is characterised in, where `V_IH` is simply **unspecified** —
> not 2.9 V.
>
> ❓ **Unresolved, deliberately.** Later Analog Devices revisions of this part are believed to state
> `V_IH = 0.7 × V+`, which would vindicate the formula, but **no such revision is in this workspace**
> and none has been read. Per the ways of working the artifact in hand is the fact: our copy says
> flat 3.5 V. **Before spending bench time on a second diode, pull the current datasheet revision
> and settle which spec applies.** Nothing below has been changed.

❓ **Leading cause: the Teensy's 3.3 V logic against V_IH = 0.7 × V+ = 3.5 V.** ⚠️ **This is a
threshold problem, not a supply problem** — V+ *is* 5 V and that is correct. The MAX7219 specifies its
HIGH threshold as a *fraction of its supply*, so a 5 V-powered chip wants **3.5 V** on `DIN`/`CLK`/
`LOAD` while a Teensy 4.1 pin swings only to **3.3 V** — 0.2 V short. That is precisely the job `U33`
(74AHCT125, TTL inputs / 5 V outputs) does in the module, and the bench rig bypasses it. Already
recorded in [the bring-up note](#-row-board-bring-up--validated-2026-10-14), which accepted it
because one chip at room temperature took every write.

🔑 **It is `CLK` or `LOAD`, not `DIN` — narrowed by the swap test, 2026-10-17.** `CLK` and `LOAD` are
**bussed from the Teensy to every board, so they sit at 3.3 V everywhere.** Only `DIN` gets upgraded,
and only past the first board, because a MAX7219's `DOUT` swings to V+ − 1 ≈ 4 V:

| Chain order | `row9` `DIN` | `row9` `CLK`/`LOAD` | `row9` result |
|---|---|---|---|
| Teensy → `row10` → `row9` | **5 V** (from `row10` `DOUT`) | 3.3 V | ❌ fails |
| Teensy → `row9` → `row10` | 3.3 V | 3.3 V | ❌ fails |

**`row9` fails even with a healthy 5 V `DIN`**, so `DIN` is exonerated and the marginal signal is one
of the two that are 3.3 V in every configuration. A marginal `CLK` is also the best fit for the
observed *rare* corruption: a missed or doubled edge shifts the stream, so register addresses land
wrong. ⚠️ An earlier revision of this section blamed `DIN`; that was wrong and the table above is why.

**The bench fix this doc already proposes is the test: a 1N4148 in series with `row9`'s 5 V feed**
drops V+ to ~4.3 V and V_IH to ~3.0 V — **lowering the threshold to meet the signal, rather than
raising the signal.** If the corruption stops, that also turns `U33` from belt-and-braces into
demonstrably necessary before fifteen more fins get populated.

⚠️ **TRIED AND IT DID NOT FIX IT — but the test was invalid.** One diode gave V+ = 4.7 V, so
V_IH = 0.7 × 4.7 = **3.29 V against a 3.3 V drive: 10 mV of margin, which is none.** The level theory
is therefore **still untested** — it needs a **second** diode (V+ ≈ 4.1 V, V_IH ≈ 2.9 V). See
[the end-of-day status](#-end-of-day-status-2026-10-17--read-this-before-the-sections-below).

⚠️ **Chip provenance was raised here and is retracted.** The counterfeit question was
[settled long ago](#-footprint--the-ordered-boards-do-not-match-the-chips-in-hand) — these are
known-good HGSEMI parts. It should not have been reopened.

**Two new commands for this:**

| Command | What it does |
|---|---|
| `g` | Re-send the full config once. **If a dark or wrongly-scanning board comes good, the config write was the fault.** May need a few presses if the corruption is rare |
| `h` | Toggle an automatic config re-send every 2 s. **Default OFF, deliberately** — it masks the fault. Use it to get a usable LED test on a marginal rig; turn it off to measure whether corruption is still happening. Skips the registers that `t`/`y`/`m`/`f` own on purpose |

#### 🔶 The observation that broke it open — "blinked red, then dark"

🔑 **`row9` blinked red rapidly immediately after upload and then went dark — reported 2026-10-17, and
it disproves every "broken board" hypothesis.** For those dies to light at all, `row9`'s `LOAD`, its
`R17`/`ISET` reference, its SEG/DIG matrix and its ability to leave shutdown must *all* work. Nothing
on that board is dead. **The chip was working and then stopped**, at a specific moment, which moves
the question from "what is broken" to "what changed at that instant".

⚠️ **What happens at that instant is the boot display test, and it was the heaviest moment in the
sketch.** `setup()` ran `initChip()` and then set `DISPTEST` on **both** chips at once —
~360 mA on a ~450 mA Uno rail, with `DISPTEST` being the one thing the 0x02 intensity cannot soften.
A sag there does not merely dim the boards for 1.5 s: **it can leave a chip's `SHUTDOWN` /
`SCANLIMIT` / `DECODE` registers corrupted, and `initChip()` never runs again.** The loop refreshes
only the six digit registers. A MAX7219 whose `SHUTDOWN` register got zeroed is **dark forever while
otherwise behaving perfectly**, including passing `DOUT`. Rapid red flicker followed by permanent
darkness is what that looks like.

**Two changes follow, both 2026-10-17:**

| Change | Why |
|---|---|
| **Boot display test now runs one board at a time**, ~700 ms each | Halves the peak to ~180 mA, keeps the diagnostic, and doubles as a slot check since each board should light alone in chain order |
| **New `g` command re-sends the whole configuration** to every chip | `initChip()` otherwise runs once, in `setup()`, so a chip that loses its registers can never recover. **`g` is the decisive test:** a dark board that lights up after `g` had lost its configuration — the board is fine, chase the 5 V rail |

**Next test, proposed by the human: run `row9` alone.** Teensy → `row9`, `row10` disconnected, so
`row9` has the entire Uno budget (~180 mA peak against ~450 mA) instead of sharing it. 🔑 **No
re-upload is needed and `CHIPS` can stay at 2** — a lone board latches the last 16 bits of the frame,
which is slot 0 — but the target must stay at `nb` or `n1`, because `n2` addresses a slot that never
reaches it. Worth metering 5 V at `row9.J15.2` during the boot test at the same time.

❓ **Test brightness too — the default intensity dropped to 0x02 in the same session.** At 5/32 duty "dark" and "very faint" are indistinguishable, and the timeline fits: `row9`
was seen **blinking at the old 0x08** and reads as dark at 0x02. If `row9` is merely dimmer than
`row10` — wrong `R17` value, or weak dies — it would be visible at one and invisible at the other.

🔑 **That earlier blinking is itself strong evidence against the hardware hypotheses.** For `row9`'s
LEDs to have lit at all, its `LOAD`, its `R17` and its LED matrix must all be *capable* of working.
So raise the intensity first: the new **`m` intensity ramp** sweeps 0x00→0x0F with all 16 red (one
die per LED, so it stays inside the Uno budget at full scale). A board that appears partway up the
ramp is dim, not dead; one still black at 0x0F is dead.

❓ **If it really is dark at 0x0F, the remaining candidate is `R17` / pin 18 (`ISET`).** `R17` is
**33 kΩ from `U1` pin 18 to `+5V`** (verified in the row-board PCB; the ISET net is
`Net-(U1-ISET)`). Open, missing or badly mis-valued, the segment drivers get no current reference and
**all 48 dies stay dark while the chip is otherwise perfect** — registers latch, `DOUT` passes.
Measure `R17` on `row9` and compare against `row10`.

⚠️ **Firmware cannot separate these.** The MAX7219 has no register readback, so a chip in shutdown and
a chip with no segment current look identical from the Teensy — `y` fails on both. From here it is an
ohmmeter job: continuity `row9.J15.8` → `U1` pin 12, and `R17` ≈ 33 kΩ. Supply current also
separates them: an un-latched chip sits in shutdown at well under a milliamp, while an ISET-open chip
is awake and scanning.

❌ **RETIRED — disproved. Moving to a 4 A PSU (rail measured 5.2 V) changed nothing; the fault is
identical on both supplies.** The reasoning below is kept only so it is not re-derived.
*Earlier suspect: the Uno 5 V rail browning out at boot.* See
[the interim supply note](#-interim-supply-is-an-arduino-uno-5-v-rail--default-intensity-dropped-to-0x02-2026-10-17).
The 1.5 s display test in `setup()` lights **both** boards at full drive (~360 mA) and **ignores the
intensity register**, which is the heaviest moment on a ~450 mA budget. A MAX7219 that dips below its
supply minimum there can come back with its configuration lost — wrong scan limit, or back in
shutdown — and a chip in shutdown is **dark while still clocking data through `DOUT` normally**. That
fits "dark but evidently alive" as well as a bad joint does, and it is cheaper to test: the intensity
drop to 0x02 does *not* cover the boot display test, so **shorten or remove that block and re-run**.
If the boards light afterwards, this was it, not pin 24. ⚠️ Untested — recorded as a hypothesis.

❌ **Retired: `row10`'s `U1` pin 24 (`DOUT`) joint.** This was the leading suspect — pin 24 is a corner
pin on a chip hand-mounted onto pads it does not fit
([open item #14](#-footprint--the-ordered-boards-do-not-match-the-chips-in-hand)), and `MAX_DOUT` had
never been exercised. **The board-swap test above disproved it:** both boards' `DOUT` have now carried
a working chain. Kept here because the reasoning was sound and the same argument still applies to
`row9`'s pin 12 and pin 18, which remain untested.

📄 **Written up as a standalone bench procedure, 2026-11-07:** [Dark fin diagnosis](16-channel-sequencer-dark-fin-diagnosis.md) — the same fault seen again on a sixth fin, with the pin numbers re-read from the row board PCB, the supply-current test that separates "asleep" from "no current reference", and the `g`-command gap recorded. ✅ **Resolved 2026-11-10 — `U1` pin 19 `V+` was a bad solder joint. The fin lights, all sixteen LEDs.** Status: **Executed — awaiting validation**; the fin has still never been run through `g`/`y`/`a`/`e`/`c`. ⚠️ **The procedure's own conclusion was wrong** — it diagnosed `LOAD` at pin 12 and reasoned pin 19 out of contention; see [the correction](16-channel-sequencer-dark-fin-diagnosis.md#-correction-2026-11-10--the-fault-was-pin-19-and-this-doc-argued-its-way-past-it).

**Decisive bench steps, cheapest first:**

| Step | What it separates |
|---|---|
| **`g` — re-send the config** | **Do this first.** Costs one keystroke. A board that lights up after `g` lost its registers to a supply sag; the board itself is fine |
| **Run `row9` alone**, `row10` unplugged | Gives `row9` the whole Uno budget. Keep target at `nb`/`n1` |
| ~~`m` — intensity ramp~~, or `+` to 0x0F | ✅ Done — `row9` did not respond at any level, so this is not a brightness difference |
| ~~**Remove the 1.5 s display test**~~ | ✅ Done differently — it now runs one board at a time, halving the peak |
| Continuity: `row9.J15.8` → `row9` `U1` pin 12 (`LOAD`) | The one signal the swap test cannot vouch for. An un-latched chip sits in power-on shutdown: dark, but forwards `DOUT` normally |
| `R17` ≈ 33 kΩ on `row9`, pin 18 (`ISET`) → `+5V` | Open or mis-valued = no segment current, chip otherwise perfect |
| `y` — **slot probe** | Writes only `DISPTEST`, 0x01 in one slot at a time. Bypasses scan limit, intensity, decode, shutdown, the digit registers *and* the transpose, so it asks only whether the far slot reaches the far board. If `y` lights `row9`, the link is good and the fault is in the digit-register path. ⚠️ `y` is itself a full-current mode, though only one board at a time |
| `q` — **frame dump** (new) | Prints the next 8 frames. Confirms 4 bytes per `LOAD` and which slot carries which value |
| ~~**Swap the board order**~~ — Teensy → `row9`, `row9.J15.6` → `row10.J15.5` | ✅ **Done 2026-10-17** — the result is the table at the top of this section. The fault followed `row9`, which is what closed `MAX_DOUT` and retired the pin-24 hypothesis |
| Continuity: `row10` `U1` pin 24 → `row10` `J15.6` | Tests the suspect joint directly |
| DC volts on `row10.J15.6` while `a` runs | A hard 0 V with data flowing points at an open/stuck `DOUT`; a fluctuating mid-rail reading means it is switching |

❓ **`PAIR_BIT` for pairs 3–7 is still unconfirmed** — see the status note above. The `b` pair walk now
lights the same pair on both boards at once, so one pass settles it for the new board and re-settles
it for `row10` after the `DIG_3`/`DIG_4` short was cleared.

#### ⚠️ DIG/SEG routing changes with the current direction

**The copper topology is unchanged — the roles of the two trace groups swap.** At every LED the common pad still goes to a **short local stub shared with its pair partner**, and the three colour pads still go to **three long traces running the length of the fin**. Only the names change: the stub is now a SEG line (was DIG) and the long runs are now DIG lines (was SEG). Still 6 long runs and 8 short stubs, still nothing multiplexed crossing the connector.

Two things do change, and the second is the one that matters.

**1. The fan-out at the chip mirrors.** SEG pins (14–17, 20–23) and DIG pins (2, 3, 5, 6, 7, 8, 10, 11) sit on opposite sides of the 24-pin package. The 6 long runs now escape from the **DIG side** and the 8 stubs from the **SEG side** — the reverse of before. If any trial layout exists, the chip's escape routing has to be reorganised even though the trace pattern along the fin does not.

**2. ⚠️ The DIG current moves from a 25 mm stub onto the full-length runs.** This is the real consequence of reversing the current direction:

| | Common cathode | Common anode (as drawn, 33 kΩ) |
|---|---|---|
| Long runs (6, full fin length) | SEG — **one die each, 30 mA** | DIG — **sum of 8 dies, up to 180 mA** |
| Short stubs (8, ~25 mm) | DIG — sum of 6 dies, 180 mA | SEG — **one die, 22.5 mA** |

The high current used to be confined to a short stub spanning two adjacent columns. It now runs the whole ~400 mm fin, at **180 mA** with the drawn 33 kΩ — the figure this doc originally assumed, restored by the RSET change from 20 kΩ (which would have made it 240 mA). Three follow-ons:

- **Widen the 6 DIG runs — target ≥ 0.5 mm.** Ampacity is a non-issue; *voltage drop* is the point. With the chip near mid-span the worst run is ~200 mm, so in 1 oz copper a 0.25 mm trace is ~0.4 Ω (~72 mV at 180 mA) against ~36 mV at 0.5 mm and ~24 mV at 0.75 mm. The real figure is lower, since current tapers as each LED taps off. Six runs at 0.5 mm is 3 mm of a 25–30 mm deep fin — affordable. At 240 mA (the 20 kΩ operating point) 0.75 mm was the safer call; at 180 mA, 0.5 mm carries the same margin, so the RSET change bought back 1.5 mm of fin depth.
- ⚠️ **That drop comes straight off the blue headroom, and it is pattern-dependent.** The constant-current regulation is on the SEG side, so it holds die current steady *only while it has headroom*. Against a blue V_f of 3.2–3.4 V the margin is already the tightest number on the board; if trace drop eats it, blue dims by an amount that depends on how many LEDs are lit on that plane — which reads as a firmware bug, not a layout one. Widening the runs is the cheap insurance.
- ⚠️ **The aggressor current on the long traces is 8× what the common-cathode variant would have had** — 180 mA switching instead of 22.5 mA, at the same ~6.4 kHz slot rate, now running the full length of the fin alongside 16 high-impedance button signals. This strengthens two existing decisions rather than changing them: keep the button pull-downs at **4.7 kΩ** rather than 10 kΩ, and fit RC caps at the '165 inputs. ⚠️ **The schematic has no RC footprints at the '165 inputs** — the row board carries `C1` (10 µF) and three 100 nF decouplers and nothing else, so the "free unpopulated, annoying to retrofit" DNP caps this doc recommends do not exist yet. Add them during layout or decide against them deliberately. Give the fin a solid ground plane and keep the button traces off the DIG runs where the layout allows.

❓ **Confirm the slot rate against the datasheet before leaning on the 6.4 kHz figure.** The per-digit dwell is set by the internal oscillator, so scanning 6 digits instead of 8 should raise the full-display refresh to ~1.07 kHz while leaving the slot rate at ~6.4 kHz. It only affects the EMC argument above, not the design.

### Population

**One part number, all 160 positions.** Every row board is identical in copper *and* population — a 4-pad RGB **common-anode** 5 mm LED, all four pads wired. There are no per-row variants, no no-connect flags, and no assembly note distinguishing rows. This is a genuine simplification against the superseded R+G scheme, which needed three LED part numbers and a population table.

⚠️ **Common anode and common cathode are physically indistinguishable** — same body, same four legs, same lead lengths, sold from the same-looking bins. A common-cathode batch mixed into 160 positions would light nothing and be miserable to diagnose. **Diode-test every reel on arrival** (long leg to 3V3 through ~150 Ω, colour legs to GND — the dies should light), and note the part number on the build sheet.

⚠️ **Never test a die from 3.3 V without a series resistor.** A red die at V_f ≈ 1.9 V has nothing limiting it and will be damaged or degraded; green and blue survive because their V_f is close to 3.3 V, which is exactly why a resistorless test *looks* like it worked. Use ~150 Ω.

❓ Verify pin order and lead pitch against the actual RGB parts before committing the footprint. Hand-bent leads make both forgiving — a lead can be bent to reach any pad — but the pad that carries the **common anode** must be one of the two centre pads for the body to stay centred in its Ø5.2 mm hole. The usual RGB pinout (R, common, G, B) already satisfies this, with the common in position 2 and identified by being the longest lead. ⚠️ The flange flat is **not** a reliable marker on 4-pin RGB parts — vendors put it at either end. Go by lead length.

Four leads on 2.54 mm centres span 7.62 mm, wider than the 5 mm body, so check whether the actual part's leads exit on that pitch or tighter (~1.27–2 mm) and fan outward. This is the measurement that fixes the footprint.

### ⚠️ Colour mixing is a firmware problem, not a wiring one

The MAX7219 has **no per-segment PWM** — only a per-chip intensity register. So each LED gives you 7 on/off colours, and they will not be the colours you expect:

1. **A water-clear lens will not mix.** You will see three separate dots, not a blend — only diffused/milky lenses combine. Test one LED before committing any mixed colour to the UI; frosting the lens works if yours are clear.
2. **All three dies get the same current**, because the segment drivers are constant-current sources and RSET is global. A series resistor on one colour will *not* reduce it. Green and blue are typically 2–3× more efficient than red per mA, so "white" reads as pale cyan and "yellow" as lime.
3. **The fix is frame dithering** — toggling a channel's bit across successive refresh frames to attenuate it. With three dies this means dithering two channels against a red reference, across all 480 elements. Tunable by eye after assembly, which is the upside, but it is real firmware work.
4. **With common anode the three dies are time-multiplexed, not concurrent** — each sits on its own DIG line, so a "white" LED is three separate 1/6 slices rather than three dies lit together. At ~1.07 kHz refresh the eye integrates it identically, so this changes nothing perceptually. It does make dithering marginally cleaner: each colour already has its own independent time slot, so attenuating one channel means skipping its plane on some frames without touching the others.

❓ **Decide early whether 7 dithered colours is what the UI actually wants.** If genuine colour control matters, per-channel PWM is a better fit than a MAX7219 — the alternative worth pricing is **through-hole WS2812/WS2811 5 mm pixels**: one data line per fin, 24-bit colour per LED, no matrix, no scan-limit or duty question, colour balance becomes a lookup table, and the row boards lose their MAX7219 entirely. Costs are a timing-critical 4.8 kB refresh chain and up to ~9.6 A at full white — both tolerable for a Teensy 4.1 on a 40 A bus. Bent leads work either way. This would replace the whole matrix design above, so it is a decision to take before schematics, not after.

### Connector pinout — fin (20-pin, 2×10)

**Nothing multiplexed crosses the connector.** No SEG line and no DIG line appears here — that is the entire point of putting the MAX7219 on the fin, and it is why neither going from 8 SEG × 4 DIG to 6 SEG × 8 DIG nor reversing to 8 SEG × 6 DIG for common-anode LEDs changed anything at this interface. Only two kinds of signal cross:

- **Serial data** — point-to-point, so each chain needs an in *and* an out pin: the MAX7219 chain enters on pin 3 (`/MAX_DIN`) and leaves on pin 18, and the '165 chain enters on pin 7 and leaves on pin 14 (4 total). Pins 7, 14 and 18 carry a *different net at every slot*, auto-named `Net-(Jn-Pin_n)`.
- **Clock/latch** — one net shared by all ten boards, so one pin each: `/MAX_CLK`, `/MAX_LOAD`, `/165_CLK`, `/165_SH/LD` (4 total, down from 5 now that CLK INH is tied to GND). The bus board distributes; the fin taps.

**The two chains cost the same at the connector and the same at the Teensy** — count them in the right place:

| Chain | At each fin connector | At the Teensy |
|-------|----------------------|---------------|
| MAX7219 row LEDs | **4** — `DIN`, `DOUT`, `CLK`, `LOAD` | **3** — `DIN`, `CLK`, `LOAD`; all outputs. The last fin's `DOUT` goes nowhere unless the chain-integrity check is fitted |
| 74HC165 buttons | **4** — `SER_IN`, `QH`, `CLK`, `SH/LD` | **3** — `DATA`, `SH/LD`, `CLK`; two out, one in |

The connector needs a fourth pin per chain because the daisy chain is point-to-point: serial data enters the fin and leaves it. The Teensy needs only three because it sits at one end of each chain, not in the middle.

✅ **The pinout below is the fabricated board, corrected 2026-10-17.** It is **odd/even** numbered:
pads 1, 3, 5 … 19 in one row and 2, 4, 6 … 20 in the other, **odd and even of a pair directly
opposite each other** — pad 1 opposite pad 2, pad 5 opposite pad 6, and so on. Confirmed three ways:
pad→net read out of `J15` in the row-board `.kicad_pcb`, the same read of `J1` in the main-board
`.kicad_pcb` (identical pad for pad), and the human's screenshot of the fin's silkscreen, which
labels all 20 pads and agrees on every one.

| Pad | Signal | | Pad | Signal |
|-----|--------|---|-----|--------|
| 1 | GND | | 2 | +5 V |
| 3 | GND | | 4 | +5 V |
| 5 | `MAX_DIN` (in, 5 V) | | 6 | `MAX_DOUT` (out, 5 V) |
| 7 | `MAX_CLK` (in, 5 V) | | 8 | `MAX_LOAD` (in, 5 V) |
| 9 | GND | | 10 | +5 V |
| 11 | GND | | 12 | **+3.3 V** ⚠️ |
| 13 | `165_SER_IN` (in, 3.3 V) | | 14 | `165_QH` (out, 3.3 V) |
| 15 | `165_CLK` (in, 3.3 V) | | 16 | `165_SH/LD` (in, 3.3 V) |
| 17 | GND | | 18 | +5 V |
| 19 | GND | | 20 | +5 V |

⚠️⚠️ **This replaces a counter-clockwise table that was wrong, and that claimed to be
"verified against the netlist".** It was not. The earlier table read:
`MAX_DIN` 3 / `MAX_DOUT` 18 / `MAX_CLK` 4 / `MAX_LOAD` 17 / +3.3 V 15 / chain in 7 / chain out 14 /
`165_CLK` 8 / `165_SH/LD` 13, with grounds at 1, 2, 5, 6, 9, 10. **Every signal number in it was
wrong except `165_QH` = 14, which is right by coincidence.**

🔑 **The physical layout was right, so no bench result is invalidated.** Position 3 of the connector
carries `MAX_DIN`/`MAX_DOUT` under either reading — the CCW scheme calls those pins 3 and 18, the real
board calls them 5 and 6. Same two holes. That is exactly why the 2026-10-14 and 2026-10-15
single-board runs passed while the numbers in this doc were wrong, and why the error only surfaced
when a *second* board made someone trace a specific pin.

⚠️ **The step-settings connector (`J16`) has NOT been re-checked** and its
[own pinout table](#connector-pinout--step-settings-20-pin-210) is still the un-reviewed CCW
version. It is a different pinout on a different board; do not assume this correction carries over.

*Net names as drawn.* The schematic uses shorter names than this doc's prose, and two of them differ from what earlier revisions here specified:

| This doc | Schematic | Notes |
|---|---|---|
| `MAX_DIN`, `MAX_CLK`, `MAX_DOUT` | `/MAX_DIN`, `/MAX_CLK`, `MAX_DOUT` | unchanged |
| `MAX_LOAD_ROWS` | **`/MAX_LOAD`** | the fin chain's latch — see the `MAX_LOAD` warning below |
| `MAX_LOAD_DISP` | **`/MAX_LOAD_STEP_SETTINGS`** | the display chain's latch |
| `BTN_CLK` | `/165_CLK` | 11 nodes: `J1`–`J10` pin 8, `J16` pin 8, Teensy pin 4 |
| `BTN_SH/LD` | `/165_SH{slash}LD` | same 11 nodes on pin 13, Teensy pin 5 |
| `BTN_DATA` | `/165_QH` | **only** `J1.14` → Teensy pin 3 — the chain's single return |
| `BTN_SER_IN` | *(no net)* | the chain is fed from GND at the far end; see below |
| `QUAD_CLK`, `QUAD_SH/LD`, `QUAD_DATA` | `/165_ENC_CLK`, `/165_ENC_SH{slash}LD`, `/165_ENC_QH` | |
| `SW_DATA` | *(does not exist)* | the switch chips are in the button chain |

⚠️ **Pins 7 and 14 are per-hop nets, not buses.** Each slot's pin 14 is a private net to the next slot's pin 7 (`Net-(J1-Pin_18)`-style auto-names, or the explicit `/165_QH` on the last hop only). This is the one-net-per-hop rule below, and the netlist confirms it is honoured: no two `Q_H` pins share a net anywhere.

**Six grounds — positions 1, 2, 5, 6, 9, 10 — so both ends *and* the middle.** Every +5 V pin sits directly opposite a ground, which is the point: the MAX7219 draws its ~190 mA as a pattern-dependent pulse train at ~6.4 kHz (see [Power Budget](#-inrush-picks-the-fuse-not-the-4-a-figure)), and pairing supply against return across the connector keeps that loop area at a minimum instead of running it the length of the housing. Both signal groups end up sandwiched between ground pairs: the MAX7219 lines at positions 3–4 between grounds at 1–2 and 5–6, the '165 lines at 7–8 between grounds at 5–6 and 9–10.

**The grounds are still about return path, not ampacity.** 190 mA is trivial for a 0.1″ contact; five 5 V pins is generous even so, and it is the WS2812 headroom below that justifies them.

**2×10 — decided on sourcing, not electrical need.** Angled female 2×8 (16-pin) parts proved hard to buy; 2×10 (20-pin) is stocked. Electrically the interface would fit in **2×6**: eight signals + both rails + two grounds. With direct board-to-board mating the "cable" is ~10 mm of header pin, so loop inductance and 5 V-to-3.3 V crosstalk are negligible even with MHz-class SPI edges on `MAX_CLK` — the interleaving that a 100–300 mm ribbon needs is solving a problem this interface doesn't have.

**The ENC/quadrature signals are deliberately absent from the fin slots.** An earlier revision carried one uniform pinout on all eleven connectors; spending positions 9–10 on grounds and 5 V instead is strictly better, because a fin has no encoders and the return path is what it actually needs. The cost is that fin and step-settings slots are no longer interchangeable — see the [cross-plug warning](#-fin-and-step-settings-slots-are-not-interchangeable).

The spare capacity de-risks **open item #7 (RGB drive method)** rather than merely reserving space for it:

| | MAX7219 | WS2812 |
|---|---|---|
| LED signals per fin | 4 (`DIN`, `DOUT`, `CLK`, `LOAD`) | **1** (data) |
| Current per fin | ~190 mA | up to **~960 mA** (16 × 60 mA, full white) |
| 5 V pins available | 5 | 5 → ~190 mA per contact at WS2812 worst case |

WS2812 frees three signal pins but wants two or three power pins and matching grounds. Both drive methods fit the pinout as drawn, so the choice no longer has to be made before the fins are fabbed.

### ⚠️ Numbering — verify before layout

> ✅ **RESOLVED FOR THE FIN AND THE BUS SLOTS, 2026-10-17 — read this box before the section.**
> The boards are fabricated and the answer is in: **`J15` and `J1`–`J10` are odd/even numbered**, with
> the signal allocation in [the corrected pinout table](#connector-pinout--fin-20-pin-210) —
> `MAX_DIN` 5, `MAX_DOUT` 6, `MAX_CLK` 7, `MAX_LOAD` 8, `+3V3` 12. Fin and bus slot are **identical
> pad for pad**, so the rail-swap failure this section warns about **did not happen**.
>
> ⚠️ **But this section's `+3V3`-next-to-`+5V` conclusion is correct, even though it got there by the
> wrong route.** It predicted the clash at position 8 (pins 15/16) from pairing a CCW symbol with an
> odd/even footprint. That is not what the board does — yet `+3V3` (pad 12) still ends up
> **immediately beside `+5V` (pad 10) along its own row**, confirmed on the fin silkscreen. So the
> hazard, the `J30.2` propagation path and the bent-pin argument below all still apply as written;
> only the pin numbers in the `pos` block are wrong.
>
> ❓ **Still open: `J16`, the step-settings connector** — a different pinout on a different board,
> **not re-checked**. The "use the same variant on all eleven connectors" instruction below is
> therefore still live for that one.

`Conn_02x10_Counter_Clockwise` and `Conn_02x10_Odd_Even` describe the same 20 pins in two different orders, and **the pinout above is only correct under CCW numbering.** Standard 2.54 mm dual-row headers and IDC sockets are almost universally odd/even (pin 1 adjacent to pin 2 across the rows), and every KiCad `PinHeader_2x10_P2.54mm` footprint numbers pads that way.

Pair the CCW symbol with an odd/even footprint and the physical arrangement becomes:

```
pos 1: (1 GND,  2 GND)        pos  6: (11 +5V,      12 +5V)
pos 2: (3 DIN,  4 CLK)        pos  7: (13 SH/LD,    14 DATA)
pos 3: (5 GND,  6 GND)        pos  8: (15 +3V3,     16 +5V)   ← ⚠️
pos 4: (7 SER_IN, 8 CLK)      pos  9: (17 LOAD,     18 DOUT)
pos 5: (9 GND, 10 GND)        pos 10: (19 +5V,      20 +5V)
```

⚠️ **+3.3 V lands directly adjacent to +5 V.** One solder bridge or one bent pin feeds 5 V into the 3.3 V rail and takes out all 25 '165s — and with ~125–250 N of insertion force across ten headers, a bent pin is not hypothetical. Every ground/supply pairing is also lost. ⚠️ **As drawn this is worse than it was**, because `+3V3` has no regulator of its own on this module: it arrives from `J30.2` on the external bus, so a 5 V injection here propagates back out of the module to whatever else shares that rail. See [3.3 V rail](#the-33-v-rail--bus-supplied).

So: **check the actual part's datasheet numbering, make symbol and footprint agree, and use the same variant on all eleven connectors.** A fin drawn CCW mating into an odd/even bus slot swaps rails outright.

⚠️ **Keep grounds at both ends however the pins are finally allocated**, so the fin's ground plane is fed from both sides. These pins are the *only* intentional return path — the fins are held by the bus board and brackets, not screwed to the panel, so there is no chassis return and none should be relied on.

**Both rails are needed and they are deliberately different.** 5 V for the MAX7219 and LEDs; 3.3 V for the 74HC165s so their serial output is directly Teensy-safe with no shifter on the return path. Do not run the 165s from the 5 V pin to save a conductor.

**Level shifting is done upstream** — `MAX_DIN`/`CLK`/`LOAD` arrive at 5 V from `U33`, a 74AHCT125 on the *same* board as these connectors, so there is no interface between the shifter and the first fin. Board-to-board `DOUT`→`DIN` is 5 V to 5 V (V_OH = V+ − 1 = 4 V), so there is no shifter anywhere on the fins either.

✅ **Verified wired as of 2026-09-18.** All four channels are in circuit, the power unit is placed on `/+5V`, and all four `OE` pins are tied low — which cleared all six of the project's ERC errors. ⚠️ `OE` pin 13 is tied low through Teensy GND pad 34 rather than to the `GND` net; see [MAX7219 level shifting](#-max7219-level-shifting) for that and the channel map.

There is no `165_INH` pin — CLK INH is tied to GND on each row board (verified: all seven '165 `CE` pins are on GND). See [CLK INH is tied to GND](#clk-inh-is-tied-to-gnd--decided).

**Chain-integrity check (optional, and not fitted).** The last board's `MAX_DOUT` has nowhere to go, and the netlist confirms `J10.18` (ROW10 `DOUT`) and `J16.18` (step-settings `DOUT`) are both unconnected. The button chain's far end *is* fitted, but as a ground tie rather than a pattern injector: `J16.7` → GND, which reaches `U10.DS` through the mating slot, so the chain shifts in zeros behind the last real bit. To get the integrity check, route the two `MAX_DOUT` pins back to Teensy inputs through a divider — see [the margin caveat](#max_dout-is-the-one-crossing-a-divider-handles-poorly).

### 74HC165 wiring

Two chips per board, cascaded on-board, so only one serial pair crosses the connector. Pin numbers verified against `sn74hc165.pdf` (logic diagram, p.1). KiCad's symbol uses different names from the datasheet's — both are given:

| KiCad | Pin | Datasheet | Connects to (as drawn) |
|-------|-----|-----------|-------------|
| `PL` | 1 | SH/L̄D̄ | connector **13** (`165_SH/LD`) |
| `CP` | 2 | CLK | connector **8** (`165_CLK`) |
| `CE` | 15 | CLK INH | **GND** — tied on-board, not bussed; see below |
| `DS` | 10 | SER | serial in — see cascade |
| `Q7` | 9 | Q_H | serial out — see cascade |
| `Q̄7` | 7 | Q̄_H | **no-connect** (all seven '165s) |
| `D0`–`D7` | 11, 12, 13, 14, 3, 4, 5, 6 | A–H | buttons, pulled **down** to GND via `R1`–`R16` |
| `VCC` | 16 | — | **+3.3 V**, connector **15** |
| `GND` | 8 | — | GND |

⚠️ The parallel-input pins are **not in numeric order** — `D0`–`D3` are pins 11–14, then `D4`–`D7` jump to pins 3–6. This is the detail that bites when drawing the schematic.

⚠️ *Earlier revisions of this table gave connector 14 for `PL`, 13 for `CP` and 10 for `VCC`, and cascaded via connector 11/12.* Those numbers were wrong — they contradicted this doc's own [fin pinout table](#connector-pinout--fin-20-pin-210), which is the correct one. The column above now matches the netlist.

`PL`, `CP`, `CE`, `VCC` and `GND` are identical on both chips — bus them. On the row-board sheet that is `U3` (columns 1–8) and `U4` (columns 9–16).

**Cascade** (data flows toward the Teensy), with `U3` the downstream chip carrying columns 1–8 and `U4` the upstream one carrying columns 9–16:

```
connector 7 (chain in) ──► U4.DS (10)
            U4.Q7 (9) ──► U3.DS (10)
            U3.Q7 (9) ──► connector 14 (chain out)
```

The chip nearest the outgoing end delivers its byte **first**, so putting columns 1–8 downstream makes the module's 20-byte read come out in column order. This is the same convention the Song Manager already uses — its Ops board sits closest to the Teensy and is read as byte 1.

**Bit order needs no reversal.** `Q7` is the `D7` stage, so `D7` shifts out first, then `D6` … `D0`. Standard MSB-first shifting puts the first bit into bit 7 of the byte, so the byte read back is literally `D7..D0`. Wire **column *n* → `D(n−1)`** and bit *n*−1 of the byte is column *n*.

#### CLK INH is tied to GND — decided

**Pin 15 goes to GND on every row board; `165_INH` is not bussed and does not appear on the connector.** The datasheet minimum for reading a '165 is three signals — SH/LD, CLK, Q_H — and the freeze CLK INH buys is worth nothing here: each chain has a dedicated CLK line, nothing else shares it, and buttons poll at ~200 Hz.

⚠️ **CLK INH is a second clock input**, which is the reason not to bus it. Per the datasheet: *"because both CLK and a low-to-high transition of CLK INH also accomplish clocking, CLK INH must be changed to the high level only while CLK is high."* Bussed across 20 chips, one careless toggle injects a phantom clock into all twenty at once.

**This deliberately departs from the other Kosmo modules.** Both drive it as a fourth signal — Song Manager `UI.h:19` (`BTN_LATCH`, pin 8 → `165/15`) and Drum Sequencer `CHANNELS_SWITCH_FREEZE_PIN` (pin 26). Both take it LOW before the read and HIGH after, and both satisfy the datasheet rule because CLK is parked HIGH across the whole sequence — so neither is buggy, but neither achieves anything that tying it LOW would not.

⚠️ **`BTN_LATCH` is a misleading name** and cost real time to unpick: there is no separate latch on a '165, SH/LD *is* the latch, so that define is CLK INH wearing the wrong name. Don't reuse the name in this module's firmware.

The one use that would justify the pin — freezing one chain while fast-clocking another that shares its `SH/LD` and `CLK` — does not arise. The quadrature chain has its own bus, so it never clocks the button chain. The two chains that *do* share a bus (the 160 grid buttons and the 12 encoder push switches) are read together in a single loop by design, so there is nothing to freeze. And even if there were, pulsing `SH/LD` reloads the parallel inputs, so a partially shifted chain costs nothing to recover.

### Decoupling

- Each MAX7219 wants **10 µF + 100 nF** close to V+ (pin 19), per the datasheet. Ten sets across the fins.
- Each 74HC165 wants **100 nF** from pin 16 to pin 8, close to the package. Twenty across the fins.

#### ✅ 33 µF SUBSTITUTES FOR THE 10 µF — approved and fitted *(2026-12-19)*

The human ran out of 10 µF parts and asked whether 33 µF would serve. **It does.** `C1` is a local reservoir, and the datasheet gives 10 µF as a **minimum**, not a maximum. More charge supplies the 180 mA `DIG` pulses better. The part has no resonance or stability role to break.

The human fitted **33 µF at 16 V**, with the 100 nF, and reports the orientation is correct. ✅ **The polarity reading agrees with the artifact:** the row-board `.kicad_pcb` gives `C1` pad 1 on net `+5V` and pad 2 on `GND`, and pad 1 is the roundrect pad while pad 2 is the round one. So the negative stripe goes to the **round** pad.

| Fact | Value | Source |
|---|---|---|
| `C1` footprint | `Capacitor_THT:CP_Radial_D6.3mm_P2.50mm` | row-board `.kicad_pcb` |
| `C1` pad 1 / pad 2 | `+5V` / `GND` | row-board `.kicad_pcb` |
| `C1` to chip pin 19 | between about **14 mm and 29 mm** | placement, see the hedge below |
| `C2`, the nearest 100 nF, to chip pin 19 | between about **23 mm and 38 mm** | placement, see the hedge below |

🔑🔑 **THE 100 nF ON THE ROW BOARD IS NOT A PIN-19 DECOUPLER.** `U1` sits at X 265, Y 145.5 with pad 19 offset 7.62 mm from the package centre. `C1` sits at X 243.5, Y 143.5 and `C2` at X 234.5, Y 142.38. So the nearest ceramic is **further from the pin than the electrolytic is**. ⚠️ The distances above are given as a **range, not a number**, because the rotation transform would be my own coordinate arithmetic, and a claim must not rest on that alone. The range does not depend on the rotation, because pad 19 lies 7.62 mm from the centre in some direction. **A 100 nF fitted at the chip leg is therefore an improvement on the layout, not a like-for-like replacement.**

⚠️⚠️ **A BIGGER RESERVOIR CAN MASK A RESISTIVE PIN 19 JOINT, WHICH IS THIS RIG'S DOMINANT FAULT MODE, 4 FOR 4.** The capacitor supplies the pulse current from the board side of the joint, so a bad joint shows **less** voltage drop under the `DIG` pulses and reads cleaner. ❓ **This is an inference from the circuit. It is NOT measured on this rig.** The capacitor does not change the DC path, so a starved rail still shows in the **supply current** and in the drop across the joint itself. **Take the millivolt reading at the leg, under an all-white load, as before.**

⚠️ **Inrush rises.** Ten fins at 33 µF is 330 µF of new bulk, against 100 µF before. See [Inrush picks the fuse](#️-inrush-picks-the-fuse-not-the-4-a-figure), whose ~160 µF figure for sixteen chips becomes **~530 µF** if every chip gets 33 µF. The slow-blow recommendation already covers this.

❓ **TWO THINGS ARE NOT RECORDED AND THE HUMAN WAS ASKED:** how many fins got the 33 µF, and whether the 100 nF went **at the chip leg** or in the **`C2` footprint**. Those answer whether [open item 4](#open-items) is now closed for some fins or all ten. **Do not read this entry as "the decoupling is fitted on ten fins."**

🔑 **Validate the fitted fins, and `g` comes first.** `initChip()` runs **once**, 200 ms after boot, so a fin re-powered without a Teensy reset stays in shutdown for ever and reads as dark. Press `g`, then `e`, then `a`, and watch **10 minutes or more** — the 60-second standard has produced a false pass on this rig three times. Read the **supply current** before and after, because that is the number this work should move.

---

## Master + Bus Board

One PCB, mounted **parallel to the panel**, lying against the ten fins' rear edges. It is the rearmost thing in the module.

### Shape and position

```
SIDE VIEW  (looking along a row; panel at left, rear at right)

 panel
   |
   |======== fin 1 (row board) ==========#
   |                                     #
   |======== fin 2 ======================#   <- strip at x = 200 mm,
   |                                     #      10 connectors at
   |         ...                         #      29.58 mm pitch
   |                                     #
   |======== fin 10 =====================#
   |                                     #
   |  [step-settings board] ~~~~~~~~~~~~~+   <- lobe, ~20 mm behind
   |                                         the step-settings board
```

- A **strip at x ≈ 200 mm**, spanning the fin rows in Y (10 × 29.58 = 295.8 mm plus margins), carrying the 10 fin connectors and the daisy-chain routing.
- A **lobe extending into the bottom ~100 mm** of the panel — the step-settings region — carrying the master blocks.

The lobe sits **~20 mm behind the step-settings board**. Both are parallel to the panel but at different depths — the step-settings board is right behind the panel because its encoders and displays are board-mounted, while this board is back at the fins' rear edge — so they overlap in X-Y without colliding. Three things converge in that spot:

- the jack flying leads reach up only a short way from the bottom panel edge,
- the master → step-settings ribbon (display chain + quadrature chain + switch return) runs straight forward across ~20 mm,
- the Teensy's USB port and SD card face rearward, reachable with the back cover off.

⚠️ **A strip plus a lobe, not a full lid.** The board *could* cover the whole fin stack — anywhere in that plane it simply rests on the fins' rear edges — but don't. The space between fins carries 160 hand-wired button leads and 160 LED lead sets, and a full lid traps all of it and blocks every fin for service.

### Contents

With the MAX7219s on the fins, no multiplexed LED current crosses this board. Bus portion:

- 10 × 20-pin (2×10) **straight male** headers at 29.58 mm pitch
- Daisy-chain routing: MAX7219 `DOUT`→`DIN` and 74HC165 `SER_OUT`→`SER_IN` between adjacent slots
- Bussed `CLK`/`LOAD`/`SH/LD`/`CLK165`/`INH`
- 5 V, 3.3 V and GND distribution with generous copper

Master portion: see [Master blocks](#master-blocks) below.

**Feed 5 V straight from the Kosmo bus, not through the master section.** Distribution topology need not follow signal topology. The fins want ~2.4 A and the displays ~1.4 A at the RSET as drawn; bring that in on properly sized wire to the board's power entry. This is why the 4–5 A figure in [Power Budget](#power-budget) was never an argument for or against merging.

✅ **The 3.3 V rail is bus-supplied by design** — `/+3V3` comes from `J30.2`, the external-bus connector, and there is deliberately no local LDO. See [3.3 V rail](#the-33-v-rail--bus-supplied).

### ⚠️⚠️ Chain links must be one net per hop — ERC will not catch this

**This is the highest-risk error in the whole schematic**, because every automated check passes and it fails only on the bench, with a symptom that reads as a firmware fault.

`MAX_DIN`, `MAX_DOUT` and the '165 chain links are **point-to-point daisy-chain links, not buses.** Ten fin slots drawn on one sheet with the same four label names would mean one net each — which would tie **ten MAX7219 `DOUT` pins together** and **ten '165 `Q_H` pins together**. `Q_H` is push-pull with no tri-state, so there is no state in which that is survivable, and no chip's output reaches the next chip's input, so nothing propagates at all.

⚠️ **KiCad types connector pins as *passive*, so ERC reports nothing.** The check that normally catches multiple drivers on a net is blind here. It will pass ERC, pass DRC, and fab clean.

✅ **Verified clean in the current schematic.** A duplicate-pin sweep of the flattened netlist finds no pin appearing on two nets, and no `Q_H` or `DOUT` pin sharing a net with another. Each hop is its own net, mostly auto-named `Net-(Jn-Pin_18)` / `Net-(Jn-Pin_7)`. This section stays because the failure mode is silent, not because the mistake is present.

Each hop needs its own net. Eleven nets per chain for ten slots — **as drawn**:

```
MAX7219 chain — row 1 → row 10 (direction is free)

  Teensy 11 ─► U33 (2A→2Y) ─► /MAX_DIN ─► J1.3, J16.3   ← both chains in parallel,
                                                            shifted to 5 V at U33
                      J1.18  ─► Net-(J1-Pin_18)  ─► J2.3
                      J2.18  ─► Net-(J2-Pin_18)  ─► J3.3
                         …
                      J9.18  ─► Net-(J9-Pin_18)  ─► J10.3
                      J10.18 ─► unconnected

'165 button chain — direction is NOT free; step settings → row 10 → row 1

  J16.7 ─► GND                      (the far end is grounded, not driven)
  J16.14 ─► Net-(J16-Pin_14) ─► J10.7
  J10.14 ─► Net-(J10-Pin_14) ─► J9.7
     …
  J1.14  ─► /165_QH          ─► Teensy 3
```

**The '165 direction is fixed by the byte-order convention.** The chip nearest the outgoing end delivers its byte first, so row 1 must be the last hop before the Teensy for `byte 1` to be row 1, columns 1–8. Reverse it and the whole 22-byte read comes back upside down. The MAX7219 chain has no such constraint — digit-register-to-row mapping is a firmware table — but run it the same way for sanity.

Within each fin the two '165s cascade on-board (`U4` upstream carrying columns 9–16, `U3` downstream carrying 1–8), so each slot contributes exactly two bytes and only one serial pair crosses its connector.

⚠️ **`MAX_LOAD` is two different nets sharing one pin position.** The two MAX7219 chains deliberately share `DIN` and `CLK`, so `LOAD` is the *only* thing selecting which chain latches. ✅ Drawn correctly: fin slots take **`/MAX_LOAD`** (Teensy 10, 11 nodes = `J1`–`J10` pin 17 plus the Teensy); the step-settings slot takes **`/MAX_LOAD_STEP_SETTINGS`** (Teensy 9, `J16.17`). A single shared `MAX_LOAD` would merge the chains and every display write would also latch into the row LEDs.

⚠️ **The step-settings board's switch chips are *in* the fin chain, not on a separate return.** There is no `SW_DATA`. `U9`/`U10` feed `J14.14` → `J16.14` → ROW10, so the whole thing is one 22-chip chain ending at `/165_QH`. See ['165 allocation](#165-allocation--the-switch-chips-head-the-button-chain).

✅ **Housekeeping done:** the fin connectors are annotated in row order — `J1 ROW1` … `J10 ROW10`, with `J16 STEP-SETTINGS`.

### Fin mating

The fin carries a **right-angle female socket** near its rear edge, mouth facing rearward; this board carries a **straight male header** pointing forward. All ten mate simultaneously as the board is lowered onto the fin stack.

⚠️ **The gender is the opposite of what an earlier revision of this doc specified**, and it was decided by sourcing: angled *female* 2×10 sockets are buyable, angled male ones in this size were not. It happens to be the better arrangement anyway — the exposed pins end up on the rearmost fixed board rather than on ten fins that get handled repeatedly during bring-up, and straight male pin headers are trivially replaceable in any length if a pin is bent.

**Orient the connector's 10-position axis along the row (X).** A 2×10 body is 25.4 mm of positions, ~27 mm with end walls — nothing on a 400 mm fin, and the bus board's 29.58 mm connector pitch runs in Y so it is unaffected. ⚠️ The fin is only **25–30 mm deep**: rotated 90° the body does not fit, where a 2×8 (20.3 mm) marginally would. This is now a hard footprint-placement constraint rather than a preference.

**This board defines Z for all ten fins.** Nothing else locates them in depth — the LED bodies register against the panel and the bent leads absorb the difference, so fin depth is set here, uniformly, by construction.

⚠️ **Draw it home with the mounting screws, don't push it.** Ten 2×10 headers is **200 contacts**, roughly **125–250 N** of insertion force — 25 % more than the 2×8 it replaced. Place mounting holes so the screws do the work, and use lead-in chamfers on the connectors. This is the one place the wider connector costs something real, and it pushes open item #3 toward per-fin ribbon jumpers if a single-motion mate proves unmanageable on the bench.

**Tolerance — largely relieved by the bent LED leads.** The concern with rigid panel-located fins was that the panel fixes each fin's position (its LEDs must line up with the Ø5.2 mm holes) while a rigid bus board fixes it again, the two fighting until LEDs sit off-centre in their holes. Hand-bent leads make that interface compliant: the LED bodies register against the panel and the leads absorb a few millimetres of fin misplacement. This board can therefore be the rigid, dimensionally-defining part, with its connectors at exactly 29.58 mm. Slotted mounting holes are still worth having — they cost nothing.

### Mechanical support

At x ≈ 200 mm the board restrains all ten fins in Z and against rotation at their mid-span, so each fin cantilevers only ~200 mm each way. That is the bulk of the fin support problem solved by a part that had to exist anyway.

Still add **L-brackets at both ends of each fin**, or a front rail/comb that the fins' front edges seat into, to kill the two 200 mm cantilevers. The 16 LEDs poking through their panel holes locate a fin quite well in Y and Z, but carry no load — don't rely on them.

---

## Step Settings Board

One flat board mounted directly behind the panel's bottom section. **There are no buttons in this region**, so nothing protrudes and there is no depth conflict — a plain parallel board works.

| Item | Qty | Notes |
|------|-----|-------|
| Rotary encoders with push switch | 12 | **EC11**, 5-pin, 20 mm D-shaft. Board-mounted |
| 7-segment displays | 15 windows, 42 digits | Board-mounted behind the panel windows |
| MAX7219 | 6 | 48 digit capacity for 42 digits. ⚠️⚠️ **"BCD decode mode" IS SUPERSEDED — the displays as built have permuted segment pins, so decode mode renders scrambled numerals. Use no-decode with a software font. See [the U28 bring-up](#bring-up--the-u28-display-count-test-2026-12-18) and [the U31 bring-up](#bring-up--the-u31-and-u15-4-digit-count-test-2026-12-19)** |
| 74HC165 | 5 | 40 inputs for 36 signals. **Two chains: U6–U8 = 24 quadrature (own bus, 5–10 kHz); U9–U10 = 12 push switches (button bus, ~200 Hz)** |
| Resistor array, 8 × 4.7 kΩ bussed | 5 | Pull-ups — one array per '165, same part as the fins |

⚠️ **The displays must be common cathode** — a MAX7219 requirement in decode mode, which maps a digit's segments to SEG and the digit common to DIG. Unlike the LED matrix, this cannot be inverted: with common-anode displays you would need one DIG per segment and one SEG per digit, which breaks BCD decode entirely.

⚠️ **The row-board LEDs are common ANODE and these displays are common CATHODE** — two polarities on the same MAX7219 chain. Deliberate, and explained under [LED matrix and scan limit](#led-matrix-and-scan-limit). Do not "fix" one to match the other.

⚠️ **The encoder bodies set this board's distance from the panel, and that recesses the displays.** The EC11's bushing passes through the panel, so the PCB sits back by roughly (body height + bushing length) — typically ~12–13 mm; measure the actual part. A display package is only 8–10 mm tall, so all 15 windows end up looking down a ~12 mm tunnel and lose their off-axis viewing angle, which matters for parameters read while performing. Options are a spacer or daughterboard to bring the displays forward, light pipes, or accepting the recess with chamfered windows. It also shrinks the gap to the master+bus lobe from the ~20 mm assumed in [Shape and position](#shape-and-position) to ~12–17 mm, of which a socketed Teensy is ~10 mm. See open item #2.

Also confirm the **bushing thread** against the part: this doc's Ø8 mm hole is loose for an EC11's ~M7 bushing, and across twelve knobs the off-centre ones show even though the nut clamps fine.

### Display symbol and footprint

The display symbols live in the shared library `custom-symbols` (`C:/Users/tobyd/KiCad/10.0/symbols/custom-symbols.kicad_sym`), registered both globally and in this project's `sym-lib-table` — so the `lib_id` is identical here and in the NTS-1 multieffects project, and sheets can be copied between them. Three symbols:

| Symbol | Pins | Covers | Windows |
|---|---|---|---|
| `2_digit_7_segment_common_cathode-mini_V2` | 10 (1–10) | NOTE 1–4, VOLUME | 5 |
| `3_digit_7_segment_common_cathode-mini_V2` | 11 (1–5, 7–12) | LENGTH/DIVIDER, PROGRAM, CC1–CC3 number + value | 8 |
| `4_digit_7_segment_common_cathode-mini_V2` | 11 (1–5, 7–12) | ENV, TRIGGER | 2 |

The 2-digit symbol is the one the NTS-1 module uses (eight instances). Pin numbering splits the segment lines (`A`–`G`, `dp`) and the digit commons (`en1`…) across the two sides; all commons are **cathodes** — see the common-cathode warning above.

✅ **The window widths are confirmed by the human, 2026-10-06** — 2 digits for NOTE 1–4 and VOLUME, 4 for ENV and TRIGGER, 3 for the rest. The table above is the allocation that follows, and it reconciles with the 15-window / 42-digit inventory: 5 × 2 + 8 × 3 + 2 × 4 = 42.

⚠️ **The `4_digit` symbol was a copy of the `3_digit` one** — same 11 pins, same three `en` commons, same `8.8.8.` body text, so it could not wire a fourth digit. [Open item 6](#open-items) records the missing `en4` as **✅ fixed and netlist-verified on 2026-09-18**, which supersedes the "do not place it as-is" warning this paragraph used to carry. ⚠️ **But that closure was verified in the schematic, not in the library.** The `custom-symbols` library is cloned by hand between projects, so the shared copy may still be the stale 11-pin version — which is why **"Update Symbols from Library" on this project can silently undo the fix**. Check `en4` is present in the library before ever running it, and prefer leaving the in-schematic symbol alone.

⚠️ **None of the three symbols carries a footprint** — the `Footprint` property is empty in the library, so it must be assigned per instance. The NTS-1 module assigns **`Package_DIP:DIP-10_W7.62mm`** to all eight of its 2-digit instances; use the same unless the part differs, and note there is no equivalent precedent for the 3- and 4-digit parts. Verify any generic DIP outline against the actual display's pin pitch and row spacing before layout — a DIP package footprint fixes pin positions but not the body outline or the window position within it, and the window is what has to line up with the panel.

### Encoder part and wiring — EC11

Standard EC11: **20 detents / 20 pulses per revolution**, one full quadrature cycle per detent, 80 transitions per revolution. Mechanical contacts rated 5 V DC / 10 mA max — 4.7 kΩ to +3V3 draws 0.70 mA per closed contact, comfortably inside the rating and enough current for reliable contact wetting.

Per encoder, five pins:

| EC11 pin | Connects to (as drawn) | Sense |
|---|---|---|
| **A** (outer) | '165 parallel input + 4.7 kΩ **pull-up to +3V3** (`R32`…`R63`) | active **low** |
| **C** (centre of three) | GND | |
| **B** (other outer) | '165 parallel input + 4.7 kΩ **pull-up to +3V3** | active **low** |
| **S1** | '165 parallel input + 4.7 kΩ **pull-down to GND** (`R31`, `R36`, `R39`, `R46`–`R48`, `R55`–`R57`, `R64`–`R66`) | active **high** |
| **S2** | **+3V3** | |

⚠️ **The two halves of this part have opposite polarity as drawn, and that is deliberate.** The quadrature lines are active low (pull-up, common to GND); the push switch is active high (pull-down, other contact to +3V3) so it matches the 160 grid buttons it shares a chain with. Neither needs inverting in copper: active-low quadrature traverses the Gray ring in the same direction (see [Polarity](#encoder-reading)), and the switches read like any other button. But **firmware must not use one mask for both** — the 12 switch bits are 1-when-pressed and the 24 quadrature bits are 0-when-closed, in the same 22-byte read.

The push switch contacts are independent of the encoder's C common — separate pins. 36 resistors total (`R31`–`R66`): 24 pull-ups for quadrature, 12 pull-downs for the switches.

### '165 allocation — the switch chips head the button chain

⚠️ **The '165 parallel inputs are not in pin-number order:** `D0`–`D3` are chip pins 11, 12, 13, 14, then `D4`–`D7` jump to 3, 4, 5, 6.

**The five chips split into two buses — decided, and drawn.** `U6`–`U8` carry the 24 quadrature lines on their own bus and are polled at 5–10 kHz; `U9`–`U10` carry the 12 push switches and are polled at ~200 Hz with the grid buttons. They were originally one 5-chip chain read with a short 3-byte pass for quadrature and an occasional 5-byte pass for the switches; splitting the buses makes the fast path carry nothing it does not need.

⚠️ **`U9`/`U10` are not a separate chain — they are the first two chips of the 22-chip button chain.** Earlier revisions of this doc described them as a second chain sharing the bus, returning on a private `SW_DATA` pin. What is drawn is simpler and better: their `Q_H` goes out of the board on `J14.14` and into ROW10, so the whole thing is **one chain, one return pin, one loop**:

```
GND → U10.DS → U10 → U9 → J14.14 → J16.14 → ROW10 → … → ROW1 → Teensy 3 (/165_QH)
```

That costs **zero** extra Teensy pins instead of one, and it removes the `SW_DATA`/`BTN_DATA` cross-plug hazard entirely. The price is that the switches can no longer be read without clocking all 176 bits — which does not matter, since they were always read in the same ~200 Hz pass anyway.

**Byte order in the 22-byte read** (first byte out is the chip nearest the Teensy):

| Bytes | Contents |
|---|---|
| 1–2 | ROW1 columns 1–8, then 9–16 |
| … | … |
| 19–20 | ROW10 columns 1–8, then 9–16 |
| **21** | `U9` — NOTE1–4, LENGTH, VOLUME, CC1, CC2 switches |
| **22** | `U10` — CC3, ENV, PC, TRIGGER switches, then four tied bits |

✅ **`U10.D4`–`D7` are tied to GND** (verified 2026-09-18 — they were previously on +3V3, which read as four permanently pressed buttons). Byte 22's top four bits idle at zero and firmware needs no `0x0F` mask. (Never leave '165 inputs floating either way.)

| Chip | D0 | D1 | D2 | D3 | D4 | D5 | D6 | D7 |
|---|---|---|---|---|---|---|---|---|
| **U6** | E1_A | E1_B | E2_A | E2_B | E3_A | E3_B | E4_A | E4_B |
| **U7** | E5_A | E5_B | E6_A | E6_B | E7_A | E7_B | E8_A | E8_B |
| **U8** | E9_A | E9_B | E10_A | E10_B | E11_A | E11_B | E12_A | E12_B |
| **U9** | BTN1 | BTN2 | BTN3 | BTN4 | BTN5 | BTN6 | BTN7 | BTN8 |
| **U10** | BTN9 | BTN10 | BTN11 | BTN12 | +3V3 | +3V3 | +3V3 | +3V3 |

Two cascades, data flowing toward the Teensy in both — **as drawn, verified against the netlist**:

```
QUADRATURE CHAIN — 3 bytes, polled at 5–10 kHz on SPI1

    (GND) ──► U8.DS(10)   →   U7   →   U6
                              U6.Q7(9) ──► J14.12 ─► J16.12 ─► Teensy pin 1 (MISO1)

SWITCH CHIPS — head of the 22-chip button chain, polled at ~200 Hz

    (GND) ──► U10.DS(10)  →   U9
                              U9.Q7(9) ──► J14.14 ─► J16.14 ─► ROW10.7 → … → ROW1 → Teensy 3
```

**Quadrature: byte 1 = `U6`, byte 3 = `U8`.** `U8.DS` goes to GND and `J16.9` (the pin an earlier revision reserved for `QUAD_SER_IN`) is unconnected — a 3-chip chain read every 100–200 µs does not need a pattern-injection integrity check.

⚠️ **Segregating quadrature onto whole chips is not cosmetic.** Because `Q7` is the `D7` stage, each chip emits `D7` first and `D0` last, so the byte boundary reads `…U6.D1, U6.D0, U7.D7, U7.D6…`. An encoder whose A sits on one chip's `D7` and whose B sits on the next chip's `D0` has its two bits **15 apart** in the stream, not adjacent — so it needs special-casing while its eleven neighbours do not. With this allocation every pair lands on an even offset and extraction is uniform: **encoder `4c + j` is `(byte[c] >> 2j) & 0x03`**, `c` = 0–2. Splitting the chains makes this cleaner, not harder — the 3-byte read is now *entirely* quadrature.

**Assign E1–E12 by physical proximity to each '165 on the PCB**, not by parameter name. The panel groups three-per-column (NOTE1/2/3, NOTE4/LENGTH/VOLUME, CC1/2/3, ENV/PROGRAM/TRIGGER), which will not divide into fours, and index-to-parameter is a firmware table either way. Do not lengthen traces for a naming aesthetic.

**Bussing differs between the two chains** — this is the detail to get right on the schematic:

| Pin | U6, U7, U8 (quadrature) | U9, U10 (switches) |
|---|---|---|
| `PL` (1) | `/165_ENC_SH/LD` → `J14.11` | **`/165_SH/LD`** → `J14.13` |
| `CP` (2) | `/165_ENC_CLK` → `J14.10` | **`/165_CLK`** → `J14.8` |
| `CE` (15) | GND | GND |
| `VCC` (16) | +3V3 | +3V3 |
| `GND` (8) | GND | GND |
| `Q̄7` (7) | no-connect | no-connect |

✅ All six rows verified as drawn. 100 nF from pin 16 to pin 8 on each of the five (the sheet carries eleven 100 nF and six 10 µF in total, covering the five '165s and the six MAX7219s).

### Encoder reading

**Poll the quadrature chain at 5–10 kHz — not the 1–2 kHz originally assumed here.** Worst case is a hard flick: ~10 rev/s × 20 detents × 4 transitions ≈ **800 state changes per second**. At 1–2 kHz that is barely two samples per state, and a skipped state is an illegal diagonal transition with no recoverable direction — you lose counts, or gain them backwards. A 3-byte SPI1 transfer at 4 MHz is ~6 µs, so 10 kHz costs low single-digit percent.

**The 12 push switches are not in this loop.** They ride the button poll at ~200 Hz — see [Reading the switch chips](#reading-the-switch-chips) — which is why the quadrature chain is separate from the button chain: it is polled 25–50× more often, so mixing the two would mean clocking 176 extra bits at 10 kHz for nothing.

**Decode with a state table**, not edge logic. Combine each encoder's previous 2-bit state with its current one into a 4-bit index; valid Gray-code transitions give ±1, the four diagonals and four same-state entries give 0:

```c
static const int8_t QUAD_LUT[16] = {
   0, +1, -1,  0,     // prev 00 → 00 01 10 11
  -1,  0,  0, +1,     // prev 01
  +1,  0,  0, -1,     // prev 10
   0, -1, +1,  0      // prev 11
};
```

**Accumulate to detents.** Four ±1s make one detent, so keep a signed sub-detent accumulator per encoder and emit a UI step at ±`COUNTS_PER_DETENT`. This is what makes the read bounce-proof: contact chatter oscillates the accumulator around zero and never reaches the threshold, so it disappears without a filter.

**`COUNTS_PER_DETENT = 4`** for a standard EC11. The calibration rule, which cannot be misread: *set it to the number of transitions measured in one click.* Confirm by counting raw transitions over exactly ten clicks and dividing — ten rather than one so a single missed sample does not skew it. Set it to 1 when the part actually does 4 and every click moves the value by four.

⚠️ **Do not attempt RC debouncing.** Bounce runs ~1 ms and a real transition at full spin is ~1.25 ms away — they overlap, so any RC slow enough to suppress bounce also eats real counts. Add a *light* RC only (1–10 nF to GND at each '165 input, ~5–50 µs against the 4.7 kΩ pull-up) to shrug off spikes and MAX7219 injection, and let the state table carry the debounce. This does not interact with the shift clock: the parallel inputs are sampled only during the `SH/LD` pulse, never during shifting. Fit the caps as DNP footprints — free unpopulated, annoying to retrofit.

**Polarity.** Active-low needs no inversion: inverting both A and B maps `00↔11` and `01↔10`, a 180° phase shift that traverses the ring in the same direction. Swapping A and B *does* reverse direction — if a knob counts backwards, fix the firmware bit mapping, not the copper.

⚠️ **20 counts/rev is coarse for the parameter ranges.** VOLUME, CC value and PROGRAM are all 0–127, so a full sweep is **6.4 revolutions**. Either velocity-scale the step size or use push-and-turn for coarse — there is a switch under every knob already. This is a functional-doc decision; see open item #5.

### Reading the switch chips

Because `U9`–`U10` are the first two chips of the button chain, **the switches cost nothing to read — they fall out of the button loop for free.** One pin, one loop, 176 bits:

```c
digitalWriteFast(BTN_SH_LD, LOW);        // load all 22 chips' parallel inputs
digitalWriteFast(BTN_SH_LD, HIGH);
for (int i = 0; i < 176; i++) {          // 22 chips × 8
  btn[i >> 3] = (btn[i >> 3] << 1) | digitalReadFast(PIN_165_QH);
  digitalWriteFast(BTN_CLK, LOW);
  digitalWriteFast(BTN_CLK, HIGH);
}
// btn[0..19]  = ROW1.cols1-8 … ROW10.cols9-16   (active high, pressed = 1)
// btn[20]     = U9  switches                     (active high)
// btn[21]     = U10 switches, top 4 bits tied high → mask with 0x0F
```

One pin instead of two, no second `SH/LD` pulse, no extra clock cycles. 176 iterations at ~1 MHz is ~350 µs including the loop overhead, comfortably inside a 5 ms poll period.

⚠️ **The quadrature bits are *not* in this buffer** and they are the opposite polarity — they come off `/165_ENC_QH` on the separate bus, active low. Two reads, two conventions.

⚠️ **The 12 push switches need ordinary debounce**, unlike the quadrature lines. The state-table accumulator that makes the encoders bounce-proof does not apply here — these are plain momentary contacts, so treat them exactly like the grid buttons.

### Connector pinout — step settings (20-pin, 2×10)

**This board touches the button bus.** It used to carry one '165 bus — the 12 push switches belonged to the encoder chain, and the 160 grid buttons lived entirely on the fins. With the [buses split](#165-allocation--the-switch-chips-head-the-button-chain), the switch chips ride `/165_CLK` and `/165_SH/LD`, so both '165 buses reach this connector. That takes it from **8 signals to 10**.

**Same 2×10 part, same `Counter_Clockwise` numbering, and the same power/ground skeleton as the fins** — positions 1–6 are pin-for-pin identical, so one tooling and one convention. Only positions 7–10 differ, carrying this board's two '165 buses where a fin carries grounds and 5 V.

| Pin | Signal | | Pin | Signal | As drawn |
|-----|--------|---|-----|--------|---|
| 1 | GND | | 20 | +5 V | |
| 2 | GND | | 19 | +5 V | |
| 3 | `MAX_DIN` (in, 5 V) | | 18 | `MAX_DOUT` (out, 5 V) | ⚠️ **`J16.18` unconnected** |
| 4 | `MAX_CLK` (in, 5 V) | | 17 | `MAX_LOAD_STEP_SETTINGS` (in, 5 V) | ✅ |
| 5 | GND | | 16 | +5 V | |
| 6 | GND | | 15 | +3.3 V | ✅ |
| 7 | GND | | 14 | **chain out** (out, 3.3 V) | ⚠️ changed — see below |
| 8 | `165_CLK` (in, 3.3 V) | | 13 | `165_SH/LD` (in, 3.3 V) | ✅ |
| 9 | GND | | 12 | `165_ENC_QH` (out, 3.3 V) | ⚠️ **`J16.9` unconnected** |
| 10 | `165_ENC_CLK` (in, 3.3 V) | | 11 | `165_ENC_SH/LD` (in, 3.3 V) | ✅ |

⚠️ **Pin 14 is no longer a return to the Teensy.** With `U9`/`U10` at the head of the fin chain, pin 14 is a **chain link into ROW10's pin 7** — the same function it has on a fin slot, one hop earlier. There is no `SW_DATA`. This is the one line of this table that changed meaning rather than just its name.

Both rails are needed and deliberately different: 5 V for the MAX7219s and displays, 3.3 V for the '165s so both `Q_H` returns are Teensy-safe with no shifter on the return path.

**Pins 7 and 9 are meant to be grounds, not no-connects** — and that placement is the point. Under CCW pairing they sit directly opposite the two outgoing 3.3 V signals (pin 14 at position 7, `165_ENC_QH` at position 9), giving each a local ground beside it. Those nets have no redundancy anywhere else in the system, and they run alongside six DIG lines switching up to 240 mA at ~6.4 kHz.

⚠️ **As drawn, only pin 7 is grounded — pin 9 is unconnected on both `J14` and `J16`.** Pin 7's ground does double duty as the button chain's far-end tie (`J16.7` → GND reaches `U10.DS` through the mating slot), which is why it is present. Pin 9 has no such second job and was left out. **Ground it before layout**: `165_ENC_QH` is a high-impedance 3.3 V return sampled at 5–10 kHz, and it is the one signal in the module with no error detection of any kind behind it.

That would bring this connector to **five grounds and three +5 V pins** (the fins have six grounds, since fin pins 9 and 10 are both GND).

**Three +5 V pins is enough — the earlier separate-feed decision is withdrawn.** Six display MAX7219s is ~1.4 A at the RSET as drawn, so three pins carry ~480 mA apiece, within a 0.1″ contact but no longer with much to spare. An earlier revision cut this to one housekeeping pin and brought the display current in on its own wire, because a cramped pinout left no room; the fin-derived skeleton removes the need. *Feeding this board's 5 V straight from the Kosmo bus remains the electrically kinder option if the rail proves noisy — the pins are simply no longer the reason to do it.*

**Neither optional extra is fitted.** `QUAD_SER_IN` is not on this connector (`U8.DS` → GND), and `MAX_DOUT` on pin 18 is drawn but unconnected at the bus end. Both were open item #9; as built the answer is "neither", which is a defensible choice for the quadrature chain and a missed freebie for the display chain — pin 18 already exists, so only the bus-board end and a level shift are missing.

### ⚠️ Fin and step-settings slots are not interchangeable

Five pins carry different signals on the two slot types:

| Pin | Fin slot | Step-settings slot | Cross-plug result |
|---|---|---|---|
| 7 | chain in (from the slot ahead) | GND | Upstream `Q_H` shorted to ground |
| 10 | GND | `165_ENC_CLK` | Teensy output shorted to ground |
| 11 | +5 V | `165_ENC_SH/LD` | **+5 V into a 3.3 V input** |
| 12 | +5 V | `165_ENC_QH` | **+5 V into a 3.3 V push-pull output** |
| 14 | chain out | chain out | *harmless* — same function on both |

Positions 1–6, 8 and now 14 are identical on both, so power, ground, the button clock and the chain link survive a wrong plug — but pins 11 and 12 do not. **One hazard fewer than the earlier `SW_DATA` arrangement**, which put two Teensy-bound outputs on pin 14 and made a cross-plug a driver fight.

In the final build this is harmless — the boards are mechanically fixed and mate in one motion, and nothing can be plugged into the wrong slot. It becomes a live hazard only if open item #3 falls back to per-fin ribbon jumpers. **Silkscreen the slot names on the bus board regardless**, and if jumpers are adopted, key or differentiate the two connector types.

**A 2×8 could not have carried this board at all.** Ten signals plus both rails plus the grounds is eighteen pins before any integrity return; at 16 pins the split buses simply do not fit, so the sourcing-driven widening turned out to be load-bearing rather than incidental.

**One integrity return fits, and it is the display chain's.** `MAX_DOUT` (pin 18) would let firmware shift a pattern through all six display chips and confirm it returns — worthwhile on a board with 42 digits. ⚠️ It is a **5 V output** and needs level-down before reaching a Teensy input. **Not fitted as drawn**, and Teensy pin 12 — reserved for exactly this — is unused.

##### `MAX_DOUT` is the one crossing a divider handles poorly

The clock tap divides cleanly because a 74HCT14 output is a strong, predictable driver. `MAX_DOUT` is not: the MAX7219 guarantees V_OH only as **V+ − 1 V** (4.0 V at a 5 V rail) while in practice sitting near 5 V at light load, so one ratio has to satisfy two widely separated cases:

| Constraint | Requirement |
|---|---|
| Reach V_IH 2.31 V when the driver is at its 3.75 V worst case | ratio ≥ 0.62 |
| Stay under 3.6 V abs max when the driver is at 5.25 V | ratio ≤ 0.69 |

**1.8K / 3.3K** (ratio 0.647) fits: 2.43 V worst-case high, 3.40 V worst-case peak. It works — but on ~130 mV and ~190 mV of margin, against the 500 mV+ the clock divider enjoys. Divider current at 4 V is 0.73 mA, inside the MAX7219's 1 mA V_OH test condition, so the spec still applies.

**Consequence for item 6j:** with no LVC125 on the board, fitting `MAX_DOUT` means accepting those margins on two nets for a power-on self-test. Leaving 6j unfitted is the consistent choice, and costs only the diagnostic.

✅ **Net naming — resolved.** There are **two** '165 data returns, not three, and the schematic keeps them apart: `/165_QH` (the 22-chip chain, `J1.14` → Teensy 3) and `/165_ENC_QH` (quadrature, `J16.12` → Teensy 1). The per-hop links between slots are auto-named `Net-(Jn-Pin_14)`, so there is no name that could collide. The earlier worry — sheet-scoped `165_QH` labels merging when promoted to globals — does not arise, because only the last hop carries a global label.

The earlier three-nets-on-one-bus hazard is gone with it. `U9`–`U10` sit on the button bus and genuinely do share `/165_SH/LD` and `/165_CLK` with the fins, but they no longer have a private return to keep separate — their data leaves on `J14.14` and joins the fin cascade, so on that bus exactly two nets merge deliberately and every data hop is point-to-point. The only merge rule left to respect in layout: never bus pins 7, 14 or 18 of the fin slots.

### Bring-up — the U28 display count test *(2026-12-18)*

✅✅ **Status: VALIDATED ON HARDWARE 2026-12-18 — the human reports "both 7-segments are counting in base 10 symbols".** `U28`, `U14` and `U19` all work.

The human fitted `U28` (MAX7219) with `C22`, `C23` and `R25`, plus `U14` (a 3-digit display) and `U19` (a 2-digit display), on the **rev2** step-settings board. The test target is a count: `U14` shows 000 to 999 and `U19` shows 00 to 99. Sketch: `kosmo 16 channel sequencer/tests/step_settings_7seg_test/`. It compiles for an Arduino Uno at FLASH **8,704** / RAM **354**.

**The wiring as reported by the human, 2026-12-18:**

| Arduino Uno pin | Step-settings pad | Net |
|---|---|---|
| 8 | `J14` pad 5 | `/MAX_DIN` |
| 9 | `J14` pad 8 | `/MAX_LOAD` |
| 10 | `J14` pad 7 | `/MAX_CLK` |

5 V and ground come from the Arduino.

🔑 **`U28` IS CHIP 1 ONLY BECAUSE OF A PATCH WIRE.** In the rev2 netlist `J14` pad 5 (`/MAX_DIN`) reaches **`U5` chip pin 1**, and `U5` chip pin 24 (`DOUT`) reaches `U28` chip pin 1 on net `Net-(U28-DIN)`. So the design order is `U5` first, `U28` second. The human ran a wire straight from `J14` pad 5 to `U28` chip pin 1, which bypasses `U5`. ⚠️ **One frame of two bytes therefore addresses `U28`. If `U5` is ever fitted, that wire must come out and the frame must grow to four bytes** — and the row-board rule applies here too: a short frame feeds a far chip misaligned fragments rather than leaving it idle.

**The design digit mapping, read from the rev2 `.kicad_pcb` footprint pads:**

| Display | Pad | Pin function | Net |
|---|---|---|---|
| `U14` | 12 | `en1` | `/2_DIG_0` |
| `U14` | 9 | `en2` | `/2_DIG_1` |
| `U14` | 8 | `en3` | `/2_DIG_2` |
| `U19` | 9 | `en1` | `/2_DIG_3` |
| `U19` | 6 | `en2` | `/2_DIG_4` |

`U20`, a third 3-digit display, takes `/2_DIG_5`, `/2_DIG_6` and `/2_DIG_7`. All three displays share one set of segment lines, which a MAX7219 requires.

✅ **The digit mapping above is confirmed as built.** The sketch counted correctly with `digitReg` left at the design values, so `U14` sits on digit registers 0, 1 and 2, and `U19` on 3 and 4. ❓ **The `d0` to `d7` walk was NOT run.** The order is accepted because the count reads correctly from left to right, which a wrong order would break. So **which three registers are unused is an inference, not a measurement.**

⚠️⚠️ **THE SEGMENT MAPPING WAS NOT AS DESIGNED, AND THE TWO DISPLAYS DO NOT SHARE ONE MAP.** The human re-attached the displays by a different method and reported: *"digits are digits and segments are attached to segments"*, but not which was which. The `s0` to `s7` holds measured it on 2026-12-18. With A=top, B=top-right, C=bottom-right, D=bottom, E=bottom-left, F=top-left, G=middle:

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

🔑🔑 **ONE CHIP, ONE SHARED SEG BUS, TWO DIFFERENT MAPS.** The eight `SEG` lines reach every display on the chip, but **each display has its segment pins on different lines of that bus**. A single map cannot serve both, which is why the sketch now carries `segBit[2][7]` and a `posGroup[5]` table that names the display holding each digit position.

✅ **Both columns are a complete permutation of all eight bits, with no bar repeated and none missing, so every segment line on both displays is good** — no bridge and no open joint. That is the positive reading of a clean walk, and it is worth more than "it counts".

🔑 **How to measure the next window.** Send `s0`, look, write down the bar, then `s1` up to `s7`. A hold lights that bit on every digit at once, so the bar's shape is unmistakable. A bar that lights on **two** bit numbers means two segment lines are bridged. A bar that never lights on any of the eight means that line is open. Then send `m 14 <seven bits>` or `m 19 <seven bits>` — the command names the display first and refuses a list that puts two segments on one bit. Digit order uses `d0` to `d7` and `o <five registers>`.

⚠️⚠️ **THIS KILLS BCD DECODE MODE FOR THESE CHIPS, AND THE STEP-SETTINGS INVENTORY TABLE ABOVE STILL SPECIFIES IT.** Decode mode renders the chip's own font onto the `SEG` lines as the datasheet names them, so a permuted display shows a scrambled numeral, and **no register setting corrects it**. The sketch therefore runs no-decode with raw segment bytes and its own font. ⚠️ **`U28` is one of six display chips and carries 2 of the 15 windows. The other 13 are unmeasured, and the cause is the human's rework, so each chip may carry its own permutations.** Firmware consequences and the worst case of 15 maps: `docs/16-channel-sequencer.md` → "The 7-segment displays need a SOFTWARE font and a PER-DISPLAY segment map".

#### ✅ DECIDED by the human, 2026-12-18 — the maps generalise by DISPLAY TYPE, so only the 4-digit window needs testing

The human ratified this reading: **every 3-digit window wires like `U14`, and every 2-digit window wires like `U19`.** The rework used one method for each display type, so the two measured maps cover **13 of the 15 windows** — 8 three-digit plus 5 two-digit. ⚠️ **This is a decision, not a measurement.** It is cheap to check and expensive to assume wrongly, so confirm it on the first window of each type that gets fitted.

The human's reason for stopping the bench work here, recorded because it explains the sequencing: *"I just didn't want to spend the time and components if the board was unresolvable."* The board is resolvable, so the remaining parts can now be fitted.

**That leaves the two 4-digit windows, `ENV` and `TRIGGER`.** One test covers both: `U31` driving `U15`.

| Fact | Value | Source |
|---|---|---|
| Cascade order | `U5` → `U28` → `U30` → `U29` → `U31` → `U32` | rev2 netlist, pad 1 and pad 24 of each chip |
| `U31` position | chip **5 of 6**, DIN from `U29` pad 24 | rev2 netlist |
| `U31` digit lines used | **7, not 8** — `DIG_7` (chip pin 8) is unconnected by design | rev2 netlist |
| `/5_DIG_0`, `_1`, `_2` | **`U25`**, a 3-digit display | rev2 netlist |
| `/5_DIG_3`, `_4`, `_5`, `_6` | **`U15`**, the 4-digit display | rev2 netlist |
| `U15` digit commons | `en1`=`DIG_3`, `en2`=`DIG_4`, `en3`=`DIG_5`, `en4`=`DIG_6` | rev2 netlist, pads 12, 9, 8, 6 |
| `R28` (`U31` ISET) | **33 kΩ**, same as `R25` | rev2 schematic |

⚠️⚠️ **THE `U15` DIGIT-COMMON ROW ABOVE IS A NET LIST, NOT AN ORDER, AND READING IT AS AN ORDER WAS WRONG.** Left to right the registers are **6, 3, 4, 5**, measured on the bench 2026-12-19. See [the U31 bring-up](#bring-up--the-u31-and-u15-4-digit-count-test-2026-12-19).

⚠️ **SUPERSEDED — `U31` did NOT get a bypass wire from `J14` pad 5.** The human wired **`U28` chip pin 24 (DOUT) to `U31` chip pin 1 (DIN)** instead, which makes a **two-chip chain** of the two fitted chips rather than a second one-chip rig. That is the better move: it exercises the cascade as well as the display. The original advice is kept here only so the change is visible.

✅ **`en4` IS WIRED on rev2** — `U15` pad 6 → `/5_DIG_6`. That confirms [open item 6](#open-items) survived into this board. Worth stating, because the `4_digit` symbol was once a copy of the `3_digit` one with no `en4` pin, and the library copy may still be the stale version.

🔑 **Fitting `U31` tests the human's assumption for free.** `U25` is a **3-digit** window on the same chip. If it renders correctly with `U14`'s map, the 3-digit generalisation is measured rather than assumed. ⚠️ A 2-digit window on another chip would still be assumed.

⚠️ **`U31`'s two decoupling caps are NOT identified.** `C7` (10 µF) and `C8` (100 nF) are its nearest of each value, at 11.5 mm and 11.2 mm, and they form a consecutive pair like the `C22`/`C23` the human named for `U28`. ⚠️⚠️ **But the same proximity method run on `U28` returns `C22` and `C17`, not `C23`** — and `C23` comes out nearest to `U29`. Every distance falls between 10 and 13 mm because the caps sit in a uniform row, so **proximity does not decide this**. ❓ Either `C17` is `U28`'s 100 nF and `C23` was a slip, or the method is not usable here. **Read the silk beside `U31` on the board. Do not take a cap designator from this doc.**

**Scan limit starts at 8 digits, not 5.** A re-attached digit may now sit on any register, including `/2_DIG_5` to `/2_DIG_7`, and a digit outside the scan limit never lights at all. Eight digits costs a little brightness and scans `U20`'s lines, which are not fitted. `k` drops it to 5.

**Current.** `R25` is **33 kΩ**, the same value as the fins, so each segment takes about 22.5 mA. One digit lights at a time, so all segments on is about **180 mA** at full intensity. The sketch starts at intensity `0x04` to hold the average near 50 mA, and `-` clamps at `0x01` because `0x00` reads as dead. ⚠️ **`DISPTEST` ignores the intensity register**, so `t` draws the full current from the Arduino's 5 V pin. ❓ **None of these figures is measured on this board.**

⚠️⚠️ **THE CONNECTOR PIN NUMBERS IN [Connector pinout — step settings](#connector-pinout--step-settings-20-pin-210) DO NOT MATCH THE PAD NUMBERS ON THE REV2 BOARD, AND THE CONTRADICTION IS NOT RESOLVED.** That table numbers 1 to 10 down one side and 20 back to 11 up the other, which it calls `Counter_Clockwise`. The rev2 `J14` carries `Connector_PinHeader_2.54mm:PinHeader_2x10_P2.54mm_Vertical`, which numbers pads **1 and 2 across, then 3 and 4 across**. The two conventions agree on the physical position of every signal — the doc's third pair is `MAX_DIN` / `MAX_DOUT` and so is the board's third pair — but they **disagree on every pin number above 2**. The doc calls `MAX_DIN` pin 3; the board calls it pad 5. 🔑 **The human read pads 5, 7 and 8 off the board, which is the artifact, so those numbers are the facts.** ❓ Whether the doc table should be renumbered, or the footprint changed, is the human's call. **Until it is settled, give a pad number with its source every time.**

### Bring-up — the U31 and U15 4-digit count test *(2026-12-19)*

✅✅ **Status: VALIDATED ON HARDWARE 2026-12-19 — the human reports "now it is correct".** `U15` counts 0000 to 9999 beside `U14` at 000 to 999 and `U19` at 00 to 99, all from one counter. **Both 4-digit windows, `ENV` and `TRIGGER`, are now covered by a measured map.**

The human fitted `U31` and `U15` on the rev2 step-settings board and joined the two fitted chips into a chain. Sketch: `kosmo 16 channel sequencer/tests/step_settings_7seg_test/`. It compiles for an Arduino Uno at FLASH **10,244** / RAM **414**.

**The chain as built for the test.** Two chips, not one and not six.

| Link | Detail |
|---|---|
| Arduino pin 8 → `U28` chip pin 1 | the 2026-12-18 patch wire, which bypasses `U5` |
| `U28` chip pin 24 (DOUT) → `U31` chip pin 1 (DIN) | **a temporary solder wire, easy to remove**, the human's own description |
| Arduino pins 9 and 10 | `/MAX_LOAD` and `/MAX_CLK`, parallel to both chips |

🔑 **The frame is four bytes and the FAR chip takes the FIRST word.** `U31`'s word goes out first and `U28`'s last. The chip not being addressed gets a no-op. This is the same rule as the fins' `SendToMaxChainPerChip()`, which sends index 9 first and index 0 last.

⚠️ **The temporary wire puts a SECOND DRIVER on `U31` chip pin 1.** `U29` chip pin 24 already drives that net in copper, because the design chain is `U5` → `U28` → `U30` → `U29` → `U31` → `U32`. The arrangement is safe only while `U29` and `U30` are out of their sockets. ✅ The chain works, so nothing is fighting hard enough to break a frame. ❓ **That is NOT proof that `U29` is out — it was asked and not answered.** Remove the wire before `U29` or `U30` goes in.

#### 🔑🔑 The `U15` digit order is 6, 3, 4, 5 — and the first reading was WRONG

| `U15` pad | net | `U31` chip pin | physical position |
|---|---|---|---|
| 6 | `/5_DIG_6` | 5 | **leftmost** |
| 12 | `/5_DIG_3` | 7 | second |
| 9 | `/5_DIG_4` | 3 | third |
| 8 | `/5_DIG_5` | 10 | **rightmost** |

The netlist part of that table is sound. **The wrong step was the ORDER.** The first version read the four pads against the standard 12-pin 4-digit pinout, in which pad 12 is digit 1 and pad 6 is digit 4, and called the order 3, 4, 5, 6.

🔑🔑 **THE TRAP, AND IT IS REUSABLE: EVERY SEGMENT PAD OF `U15` DOES MATCH THAT STANDARD PINOUT, AND THAT AGREEMENT IS WHAT MADE THE DIGIT ORDER LOOK PROVEN. IT PROVES NOTHING ABOUT THE DIGIT ORDER.** The human re-attached the displays by hand, so the digit commons carry their own scramble, independent of the segment pins. **A consistent reading of one group of pins does not carry over to another group on the same part.**

🔑 **How the order was recovered from one sentence, with no extra bench work.** The human reported the count one place rotated. The wanted digits are T, H, Te and U, and the firmware sent them to registers 3, 4, 5 and 6. A left rotation of the shown number means the display read U, T, H, Te from left to right, so the slots carry registers 6, 3, 4, 5. ⚠️ A scramble of 6, 3, 4, 5 is **not** a reversal of 3, 4, 5, 6, which is a second sign of hand wiring rather than of a different part.

🔑 **The one-glance check, for the next display:** watch which physical digit changes fastest. The units changes on every step, so the **rightmost** digit must be the fastest. Anything else means the order is wrong. `D` settles it outright — it lights one register at a time and names its chip and register, so four presses give the true order.

#### ✅ The `U15` segment map is CONFIRMED, and it equals `U14`'s

```
U15 segBit, order A B C D E F G:  { 4, 0, 1, 5, 6, 3, 2 }
```

The human predicted this before the test — *"I think the segment map of the 4 digit segment is similar to the 3 digit segment"* — and the bench bore it out.

🔑 **The proof is the SHAPE of the fault that remained.** Only the digit order was wrong, and **every numeral read correctly**. The numerals 0 to 9 light all seven segments between them, so a correct numeral on every digit exercises every one of the seven bits. **A wrong segment map gives broken bars, not a rotation.**

⚠️ `U15` sits on a **different chip** from `U14`, so the two segment buses are physically separate and nothing guaranteed the match.

❓ **NOT PROVEN: bit 7, the decimal point.** The sketch never lights it on `U15`.

❓ **`U25` WAS NOT FITTED, so the free test of the 3-digit generalisation did not happen.** `U25` is the 3-digit window on this same chip. That check is still owed.

#### What this settles for the firmware

With `U14`, `U19` and `U15` all measured, **all three display types now have a map**, and the [decided reading](#-decided-by-the-human-2026-12-18--the-maps-generalise-by-display-type-so-only-the-4-digit-window-needs-testing) covers all 15 windows. ⚠️ That reading is still **a decision, not a measurement**, for every window except these three. Confirm it on the first window of each type as it is fitted.

**Scan limit.** `U15` uses register **6**, so the limit must cover **seven** digits. `k` now cycles 8, then 7, then 5 digits, and the sketch prints a warning when the limit hides registers 5 and 6. ⚠️ The old two-way toggle dropped straight to 5 digits and would have killed two `U15` digits with no warning.

**Current.** `R25` and `R28` are both 33 kΩ, so each chip gives about 22.5 mA per segment. One digit of each chip lights at a time, so the all-segments peak is about **180 mA per chip** and about **360 mA for the pair**. The sketch holds intensity `0x04` for an average near 100 mA. ❓ **Not measured on this board.**

**SUPERSEDED on 2026-12-23.** All six chips are now fitted and all six ISET resistors are 33 kOhm, so the figures above describe a rig that no longer exists. See the six-chip entry below.


### Bring-up — all six chips and thirteen of fifteen windows *(2026-12-23)*

⚠️ **Status: Executed — awaiting validation.** The sketch compiles and nothing has run on the bench.

**The human fitted all six MAX7219 chips and every 7-segment display except `U26` and `U27`**, which wait on female sockets that are on order. The human also **removed the short cuts that made the two-chip rig**. So the chain now runs in copper from end to end.

⚠️ **Reported by the human, NOT verified by the sketch:** that all six chips sit in their sockets, that both temporary wires are off, and that only `U26` and `U27` are missing. 🔑 **Confirm both wires are off before power-up** — the Arduino pin 8 wire fights `U5` chip pin 1 at the DIN end, and the `U28` chip pin 24 to `U31` chip pin 1 wire fights `U29` chip pin 24.

#### 🔑🔑 The net prefix is NOT the chain position, and reading it as one is a trap

| Chain position | Chip | Digit net prefix |
|---|---|---|
| 1 | `U5` | `/1_DIG_` |
| 2 | `U28` | `/2_DIG_` |
| 3 | **`U30`** | **`/4_DIG_`** |
| 4 | **`U29`** | **`/3_DIG_`** |
| 5 | `U31` | `/5_DIG_` |
| 6 | `U32` | `/6_DIG_` |

**The two middle chips swap between the two numbering systems.** The prefix is a schematic group number, not a chain index. Read from the rev2 `.kicad_pcb`, pad 1 and pad 24 of each chip. The sketch counts chain position only, and it prints both the position and the designator on every line.

#### The fifteen windows, read from the rev2 netlist and schematic

Each panel label comes from the rev2 schematic text, matched to its display symbol by position. Each digit register comes from the netlist, pad to net.

| Chain | Chip | Window | Panel label | Digits | Registers, left to right |
|---|---|---|---|---|---|
| 1 | `U5` | `U13` | NOTE 1 | 2 | 0, 1 |
| 1 | `U5` | `U16` | NOTE 2 | 2 | 2, 3 |
| 1 | `U5` | `U17` | NOTE 3 | 2 | 4, 5 |
| 1 | `U5` | `U18` | NOTE 4 | 2 | 6, 7 |
| 2 | `U28` | `U14` | LENGTH | 3 | 0, 1, 2 |
| 2 | `U28` | `U19` | VOLUME | 2 | 3, 4 |
| 2 | `U28` | `U20` | CC1 PARAMETER | 3 | 5, 6, 7 |
| 3 | `U30` | `U21` | CC1 VALUE | 3 | 0, 1, 2 |
| 3 | `U30` | `U23` | CC2 VALUE | 3 | 3, 4, 5 |
| 4 | `U29` | `U22` | CC2 PARAMETER | 3 | 0, 1, 2 |
| 4 | `U29` | `U24` | CC3 PARAMETER | 3 | 3, 4, 5 |
| 5 | `U31` | `U25` | CC3 VALUE | 3 | 0, 1, 2 |
| 5 | `U31` | `U15` | **GATE** | 4 | **6, 3, 4, 5** |
| 6 | `U32` | `U27` | PROGRAM | 3 | 0, 1, 2 |
| 6 | `U32` | `U26` | **TRIGGER** | 4 | **6, 3, 4, 5** |

✅✅ **RESOLVED 2026-12-23 — BOTH NAMES ARE REAL, AND THIS DOC WAS NOT STALE.** The fifteen labels above are the complete set of **display text** items on the sheet, and none reads `ENV`. But the **encoder nets** are `/ENV_A`, `/ENV_B` and `/ENV_BTN`, and `SW38` carries `/ENV_A` at x=377.4, y=314.5, beside `U15` at x=349.0, y=320.8 — the GATE window. **So ENV and GATE are one control, named twice on the same schematic.** `PC` and `PROGRAM` are the same case. ❓ **Which name the firmware should use is still the human's call** — `GATE` is what the operator reads. Detail: [the `'165` chain bring-up](#bring-up--both-165-chains-twelve-encoders-and-twelve-push-switches-2026-12-23).

⚠️ **`U26` and `U27` are both on `U32`, so chain position 6 drives no display at all.** A dark position 6 is the expected result, not a fault. The chip still takes a word in every frame, because the frame length must match the chain.

#### What is measured and what is assumed

| Item | State | Source |
|---|---|---|
| 2-digit segment map `{ 0, 7, 6, 1, 5, 4, 3 }` | ✅ **measured** on VOLUME (`U19`) | bench 2026-12-18 |
| 3-digit segment map `{ 4, 0, 1, 5, 6, 3, 2 }` | ✅ **measured** on LENGTH (`U14`) | bench 2026-12-18 |
| 4-digit segment map, equals the 3-digit one | ✅ **confirmed** on GATE (`U15`) | bench 2026-12-19 |
| GATE digit order 6, 3, 4, 5 | ✅ **measured** | bench 2026-12-19 |
| Every other 2-digit window wires like VOLUME | ⚠️ **assumed** | the human's decision, 2026-12-18 |
| Every other 3-digit window wires like LENGTH | ⚠️ **assumed** | the human's decision, 2026-12-18 |
| TRIGGER takes the GATE digit order | ⚠️ **assumed**, and untestable until it is fitted | my reading, same copper structure |
| 2-digit and 3-digit digit orders rise left to right | ✅ the two measured windows agree with the netlist | bench plus rev2 netlist |

🔑 **The copper is not the suspect.** The netlist assigns the correct segment letter to the correct pad on every window, and each chip's SEG bus has the same topology. So any difference between two windows of the same type comes from the **rework**, not from the board.

#### 🔑 One frame now carries one digit register for ALL SIX chips

A frame is **twelve bytes**, and the chip furthest from the Arduino takes the first word. The sketch holds a frame buffer of six chips by eight registers and sends **eight frames** to paint everything, which costs **96 bytes**. The old sketch sent one whole frame for each digit it changed. At 42 digits that would cost 42 frames, or **504 bytes**, for the same picture.

🔑 **This is the same fix that `UI::SetLedRGB()` needed on the fins**, for the same reason: there are only six digit registers to carry any number of changes.

#### ⚠️⚠️ Current is the biggest change of the six-chip rig

`R18`, `R25`, `R26`, `R27`, `R28` and `R29` are **all 33 kΩ**, read from the rev2 schematic. So each chip gives about 22.5 mA per segment, one chip takes about **180 mA** with all eight segments on, and **six chips take about 1.08 A** at full intensity.

The intensity register sets a duty of (2n + 1) / 32. ✅ **The sketch starts at `0x04`, the value the two-chip rig used**, because the [column limit](#-only-one-column-lights-at-a-time--the-uno-cannot-supply-the-panel-the-humans-call-2026-12-23) holds the load down. Without that limit, six chips at `0x04` take about **300 mA**, close to the USB limit.

⚠️⚠️ **`DISPTEST` ignores the intensity register, so `t` draws the full 1.08 A from the 5 V pin. A USB port cannot supply that.** The rail will sag, and **a MAX7219 below its power-on-reset voltage dumps its whole register file to defaults**, which reads as a dark or partial display and looks exactly like a solder fault. **Use an external 5 V supply for the display test.** `t` now prints this warning before it enables. ❓ **None of these figures is measured on this board.**

#### The scan limit must cover EIGHT digits

CC1 PARAMETER (`U20`) sits on registers 5, 6 and 7, and NOTE 4 (`U18`) sits on registers 6 and 7. A digit above the scan limit never lights at all. The sketch starts at `0x07` and `printScanWarning()` now **names every window the current limit hides**, instead of naming two fixed registers.


#### ⚠️⚠️ ONLY ONE COLUMN LIGHTS AT A TIME — the Uno cannot supply the panel *(the human's call, 2026-12-23)*

**The count mode and the identify mode light THREE windows and blank the other twelve.** Send `1` to `5` to pick a column. Send `0` to light the whole panel, which the sketch warns about. The sketch starts on **column 1**.

🔑 **The five columns came out of the rev2 `.kicad_pcb` footprint positions, not out of a choice.** The fifteen displays sit at **five X values and three Y values**, which is exactly five columns of three.

| Column | PCB X | Top | Middle | Bottom |
|---|---|---|---|---|
| 1 | ~49.7 | NOTE 1 (`U13`) | NOTE 2 (`U16`) | NOTE 3 (`U17`) |
| 2 | ~140–145 | NOTE 4 (`U18`) | LENGTH (`U14`) | VOLUME (`U19`) |
| 3 | ~224.5 | CC1 PARAMETER (`U20`) | CC2 PARAMETER (`U22`) | CC3 PARAMETER (`U24`) |
| 4 | ~253.3 | CC1 VALUE (`U21`) | CC2 VALUE (`U23`) | CC3 VALUE (`U25`) |
| 5 | ~349–353 | GATE (`U15`) | PROGRAM (`U27`) | TRIGGER (`U26`) |

✅ **Every column holds a group that belongs together, which supports the reading.** Column 3 holds the three CC parameters and column 4 holds the three CC values, in order. A wrong clustering would not fall out this cleanly.

⚠️⚠️ **THE COLUMN NUMBERS RUN BY RISING PCB X, AND NOTHING HERE PROVES THAT RISING X IS LEFT TO RIGHT ON THE FRONT PANEL.** The board may mount either way round, and the top-to-bottom order carries the same doubt because PCB Y rises downward. ❓ **Not established.** 🔑 **The sketch prints the three window NAMES on every column change, so one command settles it on the bench.** Renumber `WIN_COL` if the panel reads the other way.

🔑 **A COLUMN DOES NOT MATCH A CHIP, and that matters before you read a current figure.** Column 1 sits wholly on `U5`. **Every other column spans two chips.** Column 5 sits on `U31` and `U32`, and `U32` drives nothing yet.

| Column | Chips it reaches |
|---|---|
| 1 | `U5` only |
| 2 | `U5`, `U28` |
| 3 | `U28`, `U29` |
| 4 | `U30`, `U31` |
| 5 | `U31`, `U32` |

#### Why the column limit saves current, and by how much

A MAX7219 lights **one digit at a time** and steps through all eight digit positions. **A blanked digit draws nothing in its own slot.** So blanking twelve windows cuts the average in proportion to the digits it blanks. It also cuts the **peak**, because the peak counts the chips that light a digit at the same moment, and a column reaches **at most two chips instead of six**.

🔑 **The chips free-run.** Each MAX7219 holds its own oscillator, so two chips can light a digit at the same instant. The peak figure assumes they do.

The sketch now computes both figures from the digits that are **actually lit**, and counts a window that is not fitted as drawing nothing:

```
average mA = 180 x (2 x intensity + 1) / 32 x litDigits / (scanLimit + 1)
peak mA    = 180 x (number of chips with any lit digit)
```

| What is lit | Lit digits | Chips | Average at `0x04` | Peak |
|---|---|---|---|---|
| Column 1 | 6 | 1 | ~37 mA | ~180 mA |
| Column 3 | 9 | 2 | ~56 mA | ~360 mA |
| Whole panel (`0`) | 35 | 5 | ~221 mA | ~900 mA |

✅ **Intensity went back to `0x04`**, the value the two-chip rig used, because the column limit holds the load down. `i`, every column change and every intensity change print both figures, and the sketch warns when **more than two chips light at once**. ❓ **Still not measured on this board.**

⚠️ **`DISPTEST` is unaffected by the column limit.** It lights every segment of every digit on every chip, so `t` still takes about **1.08 A**. The warning on `t` stands.

#### ⚠️ The column limit creates a NEW false-fault source, and the sketch guards it

**Twelve windows are blank by design.** That reads exactly like a dead display. Three guards:

- `i` prints the column table with an `on` / `off` mark against every window.
- **Item 0 of the dark-display order is now "CHECK THE COLUMN FIRST."**
- `o` and `m` print a note when the window they just changed sits in a blanked column, so a working map change is not read as a dead window.

🔑 **The diagnostic holds ignore the column and are safe on their own**: `d`, `D`, `s`, `S`, `c` and `y` each light at most one chip's worth of digits, or one bit across the chain. Only the two panel modes and `t` can load the rail.

⚠️⚠️ **THE COLUMN LIMIT IS A PROPERTY OF THE UNO BRING-UP RIG, NOT OF THE MODULE.** The Uno feeds these six chips from its own 5 V pin over USB. **The built module feeds them from its own 4 A PSU through `J14`**, the same rail that already carries ~1.8 A for ten fins. So the firmware has no reason to inherit a column limit. ⚠️ **Do not carry this rule into the Teensy firmware** — ❓ but the whole-panel current has still never been measured, on either rig.
#### New serial commands

| Command | What it does |
|---|---|
| `1` to `5` | **light ONE front panel column of three windows**, and blank the other twelve. It prints the three window names, the chips the column reaches, and the current estimate. |
| `0` | light the **whole panel**. ⚠️ The Uno may not supply it, and the sketch says so. |
| `w` | **identify mode** — every window shows its own designator number. NOTE 1 reads `13`, LENGTH reads `014`, GATE reads `0015`. 🔑 **One look proves the chain order and the whole window map, with no counting to follow.** |
| `c <n>` | hold chain position `n`, 1 to 6, every segment of every digit, and print the windows that must light |
| `y <win>` | hold one window, every segment on — this names a window on the panel |
| `x <win>` | mark a window fitted or not fitted |
| `r` | reset every map to the built-in default |

`o` and `m` now take a **window designator** first, so `o 15 6 3 4 5` sets GATE and `m 14 4 0 1 5 6 3 2` sets LENGTH. `d` covers 0 to 47, and `D` walks all 48 digit registers. **`1` to `5` pick a front panel column and `0` lights the whole panel** — see the column section above. The sketch compiles for an Arduino Uno at FLASH **18,662** / RAM **618**.

#### 🔑 The dark-display order, updated for six chips

`i` prints this. The new item is number 6.

1. Read the supply **current**, not the voltage.
2. Confirm every chip sits in its socket.
3. Confirm **both** temporary chain wires are removed.
4. Send `g` to re-send the config, then `+` to raise the intensity.
5. Send `y 13` to light one window, then `c 1` to light one chip.
6. 🔑 **A dark chain position AND every position after it means the DOUT to DIN link of that chip is open.** The blast radius names the break, exactly as it does on the fins and on the `'165` chain.
7. PROGRAM and TRIGGER are not fitted and must stay dark.

#### ✅ The free cross-checks this rig can now make

❓ **`U25` was not fitted on 2026-12-19, so the 3-digit generalisation was never measured on a second chip. It is fitted now.** Six windows settle the open questions at no cost:

- **`U25` CC3 VALUE** — a 3-digit window on `U31`, the same chip as GATE. It tests the 3-digit map on a second chip.
- **`U13` NOTE 1** — a 2-digit window on `U5`. It tests the 2-digit map on a second chip, which 2026-12-18 left wholly assumed.
- **`U18` NOTE 4** — registers 6 and 7. It is the only window that proves the scan limit reaches eight digits.
- **`U20` CC1 PARAMETER** — registers 5, 6 and 7, the only 3-digit window that does not start at register 0.
- **Chain positions 3 and 4** — `c 3` and `c 4` settle whether `U30` really sits third. ⚠️ Getting this backwards would put CC1 VALUE and CC2 PARAMETER on each other's chips, and **both are 3-digit windows with the same register layout, so a count test would look perfectly correct.** `w` or `c` is the only way to see it.

**The first bench step is `w`.** It names every window at once, and a wrong number points straight at the chain order or the window map.

### ✅✅ VALIDATED ON HARDWARE — all thirteen fitted windows pass, and every fault was a SOLDER SHORT *(2026-12-23)*

**The human walked all five columns, found six faults, and repaired every one. All thirteen fitted windows now read correctly.** `U26` TRIGGER and `U27` PROGRAM are still waiting on sockets.

🔑🔑🔑 **EVERY FAULT WAS A SHORT BETWEEN A SEGMENT PAD AND A DIGIT PAD. I CALLED FOUR OF THEM "INSIDE THE PACKAGE, REPLACE THE DISPLAY" AND THAT WAS WRONG.** My reasoning covered **opens** only: a segment-pad open kills that bar on every digit, a digit-pad open kills every bar of that digit, so I concluded a single digit-and-bar intersection had to be a dead die. **A short between a segment pad and a digit pad hits exactly one intersection, and I missed that case completely.** Four good displays were one step from the bin.

#### 🔑 The mechanism, which is the reusable part

During one digit's slot the MAX7219 pulls that digit's pin low to sink the common cathode. **A segment line shorted to that pin is tied to the active low node, so the segment current runs through the short into the digit sink instead of through the LED.** The bar stays dark. During every other digit's slot that digit pin is off, so the short does nothing and the bar lights normally.

**So the signature of a segment-to-digit short is: one bar, one digit, everything else on the window correct.** That is the exact signature I attributed to a dead die.

#### 🔑🔑 Three shorts, three signatures — the table that solved it

Pad geometry read from the rev2 `.kicad_pcb`: two rows at x=0 and x=7.62, 2.54 mm pitch. 🔑 **Every digit pad sits on the pads 7-to-12 row**, so the 3-digit footprint has exactly **three** adjacent segment-to-digit pairs, and each kills a **different bar on a different digit**.

| Dark bar | Digit | Pads | Bar's data bit | Chip SEG pin |
|---|---|---|---|---|
| bottom-left | 1 | **12 and 11** | 6 | 14 |
| bottom-right | 2 | **9 and 10** | 1 | 15 |
| bottom | 3 | **8 and 7** | 5 | 16 |

✅ **All four of the DARK faults fit this table exactly.** It predicted `U21`, `U22` and `U24` from the one short the human found on `U20`, and the repairs confirmed it.

**Bar to pad, for the whole 3-digit footprint:** top = pad 4, top-right = pad 5, bottom-right = pad 10, bottom = pad 7, bottom-left = pad 11, top-left = pad 2, middle = pad 1, dot = pad 3. **Digit 1 = pad 12, digit 2 = pad 9, digit 3 = pad 8.**

⚠️ **The bar letters do NOT match the net names, and that collision cost a round of clarification.** The net the schematic calls `F` reaches the bar the datasheet calls `C`, because the displays were re-attached by hand. **Work from the pad number, never from the letter.** "Segment A" alone had three readings on this board — the top bar (pad 4), the net `*-A` (pad 11), and what was meant, the bottom bar (pad 7).

#### The six faults as found

| # | Window | Digit | Bar | Symptom | Pads |
|---|---|---|---|---|---|
| 1 | LENGTH `U14` | ❓ not recorded | top-right | **dim** | ❓ not recorded |
| 2 | CC1 PARAMETER `U20` | 2 | bottom-right | dark | ✅ **9 and 10, confirmed by the human** |
| 3 | CC1 VALUE `U21` | 2 | bottom-right | dark | ❓ predicted 9 and 10, not recorded |
| 4 | CC2 PARAMETER `U22` | 3 | bottom | dark | ❓ predicted 8 and 7, not recorded |
| 5 | CC3 PARAMETER `U24` | 1 | top-right | **flickering** | ❓ not recorded |
| 6 | CC3 PARAMETER `U24` | 3 | bottom | dark | ❓ predicted 8 and 7, not recorded |

⚠️⚠️ **ONLY FAULT 2 HAS ITS PADS ON RECORD.** The human reported the rest as "various shorts, all fixed". 🔑 **This rig has paid for that gap before** — the `~PL` patch wires of slots 5 to 8 were never recorded either, so where that net broke is still unknown. **Ask for the pads during the repair, not after.**

#### ⚠️⚠️ A SHORT IS NOT ALWAYS A BLACK BAR, and I claimed it was

I wrote that a short gives black and not dim, "because a short is a hard current bypass". **The dim bar on LENGTH and the flickering bar on `U24` were both shorts as well.** So:

- a **low-resistance** short gives a **black** bar
- a **high-resistance** short gives a **dim** bar
- an **intermittent** short gives a **flickering** bar

🔑 **All three symptoms are one fault class. Symptom severity reports the short's resistance, not its nature.** ⚠️ I used "black, not dim" as a diagnostic discriminator against a resistive joint, and that reasoning is void.

#### ⚠️ Two geometric calls I got wrong, and they share a pad

I said a short could **not** explain LENGTH's dim top-right bar, because its segment pad 5 has no digit pad beside it — pad 4 is another segment and pad 6 is absent on the 3-digit footprint. I also said `U24`'s flickering top-right bar needed pad 12 shorted to pad 5, which sit at **opposite corners 12.7 mm apart**, and called it "not an adjacent-pad short".

🔑 **Both faults were the top-right bar, and the top-right bar is pad 5 on both.** Both turned out to be shorts. ❓ **So pad 5 has a short path that the footprint geometry does not predict, and the mechanism is NOT established.** Candidates, none tested: a bridge across the 7.62 mm package gap to pad 8, a whisker to a neighbouring part or track, or a leg bent under the body. ⚠️ **Until the pads are known, treat pad 5 as a position that shorts in a way this table does not cover.**

#### ✅ What this bring-up settles beyond the repairs

- **All six MAX7219 chips pass**, and every digit line the copper uses is exercised and good.
- **The segment map type rule is now MEASURED, not assumed.** Every correct numeral exercises all seven bits, so thirteen correct windows confirm all three maps. **All five 2-digit windows, seven of eight 3-digit windows, and the 4-digit window.** Only `U27` is unconfirmed, and it is not fitted.
- **Every fault was a map-independent fault.** The maps were right from the start.
- **GATE's `6, 3, 4, 5` digit order still reads correctly** on the full six-chip chain.
- **The column-to-window assignment is confirmed** — column 5 holds the one fitted display, as the netlist predicts. ❓ Whether column 1 is the physically leftmost is still open, because the human may have followed the printed table rather than the panel.

#### ⚠️ One observation that stays open

**Every one of the six faults landed on a 3-digit window.** None of the five 2-digit windows and none of the 4-digit window had one. Counting by digit, the 3-digit windows hold 21 of the 35 fitted digits, so six faults all landing there is about **5%** by chance.

🔑 **Geometry does not explain it.** The 2-digit footprint has three adjacent segment-to-digit pairs as well, and the 4-digit footprint has **four**. ❓ So the cause looks like how those particular parts were soldered, not where their pads sit. **Not established.**

#### Status

✅ **Validated on hardware for the thirteen fitted windows.** ⚠️ Still owed: `U26` and `U27` when the sockets arrive, and the 3-digit map confirmation on `U27`. ⚠️ The whole-panel current has still never been measured.


### Bring-up — both `'165` chains, twelve encoders and twelve push switches *(2026-12-23)*

⚠️ **Status: Executed — awaiting validation.** The sketch compiles. Nothing has run on the bench.

The human wired both chains to the same Uno that drives the displays. The display chain uses pins 8, 9 and 10, so there is no conflict.

| Arduino pin | `J14` pad | Net |
|---|---|---|
| 7 | 14 | `/165_BTN_QH` |
| 6 | 16 | `/165_BTN_SH{slash}LD` |
| 5 | 15 | `/165_BTN_CLK` |
| 4 | 19 | `/165_ENC_CLK` |
| 3 | 18 | `/165_ENC_QH` |
| 2 | 20 | `/165_ENC_SH{slash}LD` |

#### The parts and the two chains, read from the rev2 netlist

**`SW29` to `SW40` are twelve rotary encoders with push switches**, five pads each: `A` and `B` for the quadrature contacts, `C` to GND as their common, `S1` to the button chain and `S2` to `+3V3`.

**The encoder chain is three chips.** `U8` pad 10 is GND, so `U8` is the far end. `U8` pad 9 → `U7` pad 10, `U7` pad 9 → `U6` pad 10, `U6` pad 9 → the Arduino. **So byte 0 is `U6`, byte 1 is `U7`, byte 2 is `U8`.**

**The button chain is two chips.** `U10` pad 9 → `U9` pad 10, `U9` pad 9 → the Arduino. **So byte 0 is `U9`, byte 1 is `U10`.** ⚠️ `U10` pad 10 goes to `J14` **pad 13**, a header pin that reaches nothing else on this board — the chain is built to extend off-board.

#### ⚠️⚠️ THE TWO SETS OF INPUTS HAVE OPPOSITE POLARITY, AND THE BUTTONS ARE ACTIVE HIGH

| Input | Pull resistor | Switch goes to | Idle | Active |
|---|---|---|---|---|
| Encoder `A`, `B` | 4K7 pull-**up** to `+3V3` | GND, via pad `C` | **1** | **0** |
| Push switch `S1` | 4K7 pull-**down** to GND | **`+3V3`**, via pad `S2` | **0** | **1** |

🔑 **A button press reads 1 on this board.** That is the opposite of the row board buttons and the opposite of the usual convention. ⚠️ Any firmware that assumes active-low here reads twelve buttons as permanently pressed.

#### ✅✅ The bit map is a STRAIGHT RUN, and it is VALIDATED ON HARDWARE (2026-12-24)

74HC165 parallel inputs by chip pin: `D0`=11, `D1`=12, `D2`=13, `D3`=14, `D4`=3, `D5`=4, `D6`=5, `D7`=6. Pin 15, `CLK INH`, is tied to GND on all five chips.

🔑 **Pad-to-net was read for all five chips from the rev2 PCB. Every chip carries the same straight run.** `D0` and `D1` are the A and B of the first control of that chip, `D2` and `D3` the second, `D4` and `D5` the third, `D6` and `D7` the fourth. The byte bit number equals the `D` number, because the chip presents `D7` first and the sketch builds the byte most significant bit first.

**So the whole map is arithmetic. Control *n* of a chain has encoder A at bit 2*n*, encoder B at bit 2*n* plus 1, and its button at bit *n*.**

| Chip | Byte | Controls, in bit order |
|---|---|---|
| `U6` | encoder byte 0 | NOTE 1, NOTE 2, NOTE 3, NOTE 4 |
| `U7` | encoder byte 1 | LENGTH, VOLUME, CC1, CC2 |
| `U8` | encoder byte 2 | CC3, ENV, PC, TRIGGER |
| `U9` | button byte 0 | NOTE 1, NOTE 2, NOTE 3, NOTE 4, LENGTH, VOLUME, CC1, CC2 |
| `U10` | button byte 1 | CC3, ENV, PC, TRIGGER, then four GND inputs |

Bit 0 is `D0` of byte 0. Encoder bits run 0 to 23 across three chips, button bits 0 to 15 across two.

✅✅ **VALIDATED ON HARDWARE 2026-12-24.** The human turned all twelve knobs and pressed all twelve push switches. Every control reports the correct name and the correct direction.

⚠️⚠️ **A WITHDRAWN CLAIM. This document carried a table that put `D0` to `D3` on bits 3, 2, 1, 0, and a subsection that said the A and B order FLIPS between the two halves of each chip. BOTH WERE WRONG, and both were my own artifact.** The reversed low nibble swapped the name of each low-nibble pair and reversed its count at the same time. I read that reversal as a wiring fact about the board.

🔑🔑 **THE SIGNATURE THAT FOUND IT, and it is reusable. The faults split EXACTLY along the nibble boundary.** Six controls read wrong and six read right. The six wrong ones were precisely the six on `D0` to `D3` of the three chips — NOTE 1 and NOTE 2 on `U6`, LENGTH and VOLUME on `U7`, CC3 and ENV on `U8`. The buttons split the same way. **A fault set that lands exactly on one half of every chip is a BIT-ORDER error in the reader. It is not a wiring fault in the board.** A real wiring fault has no reason to respect a nibble boundary on three chips at once.

🔑 **A reversed A and B pair and a swapped pair name are ONE fault, not two.** Reading a pair backwards reports the neighbouring control and counts the wrong way together. ⚠️ So do not correct the direction by swapping A and B. That breaks the half that reads correct.

#### 🔑 Two free chain integrity checks, and the sketch runs both

- **Button chain bits 12 to 15 are `U10` `D4` to `D7`, which are tied to GND in copper.** They must read **0**. If they do not, the chain is miswired, unpowered, or a chip is missing. ✅ This is the kind of check that would have caught the fin 6 `QH` break in one command.
- **Every encoder line idles high**, because of the pull-ups. A whole byte of `0x00` means that chip is unpowered, absent, or not loading. ⚠️ A single zero bit is normal — a detent can hold one contact closed.

#### 🔑 The read must come BEFORE the clock, and Arduino's `shiftIn()` gets it wrong

The 74HC165 presents `D7` on `Q7` as soon as the load pulse ends. Arduino's `shiftIn()` raises the clock **first**, which shifts the register, so it **loses `D7`** and returns a byte shifted by one — unless the clock already idles high. ⚠️ That is a silent one-bit rotation, not an obvious failure.

✅ The sketch uses its own loop that reads the pin, then pulses the clock. It does not depend on the idle clock level.

#### ✅✅ This RESOLVES the ENV-versus-GATE contradiction — both names are real

The contradiction flagged earlier in this document was never a stale label. **Both names sit on the rev2 schematic, in different places.** The encoder nets say `ENV` and `PC`. The panel text says `GATE` and `PROGRAM`.

Confirmed by position, not by elimination alone:

| Encoder | Position | Nearest display | Display text |
|---|---|---|---|
| `SW38` `/ENV_A` | x=377.4, y=314.5 | `U15` at x=349.0, y=320.8 | **GATE** |
| `SW39` `/PC_A` | x=377.4, y=336.4 | `U27` at x=353.3, y=342.7 | **PROGRAM** |
| `SW40` `/TRIGGER_A` | x=377.4, y=358.2 | `U26` at x=348.8, y=364.6 | **TRIGGER** |

✅ **The encoders also confirm the column reading.** They sit in **four** clusters, not five, because one CC encoder serves both its PARAMETER and its VALUE window. Each encoder cluster sits just to the rising-X side of the displays it drives, and the three rows line up within about 6 mm. ❓ Which end of the panel is the operator's left is still open.

#### ✅✅ A CC PAIR SHARES ONE ENCODER AND ONE BUTTON, and the button picks the window (the human, 2026-12-24)

🔑 **The human settled this at the bench on 2026-12-24. A press of a CC encoder's push switch changes which of that pair's two windows the knob edits.** The PARAMETER window and the VALUE window each keep their own value, so the knob changes one window and leaves the other window as it was.

✅ That explains the four encoder clusters against five display columns, and it gives the three CC push switches a job. ⚠️ The other nine push switches have **no stated function**. ❓ Not decided.

⚠️ **The test sketch marks the window the knob edits with a decimal point.** All six CC windows have three digits, and the 3-digit segment map leaves data bit 7 free, so the dot costs no segment. ❓ **Whether data bit 7 reaches the decimal point is NOT VERIFIED** on these reworked displays. A dot that never lights hides the marker and nothing else, because both values stay on the panel.

❓ **Which name the firmware should use is still the human's call.** `GATE` is what the operator reads on the panel. `ENV` is the net name. The test sketch prints the encoder names for controls and the display text for windows, side by side, deliberately.

#### The 5 V feed is safe for this test

The human fed the `'165` chips from 5 V instead of `+3V3`. ✅ **The `+3V3` net on this board carries only the five 74HC165 chips, the 36 pull resistors, the twelve switch feeds at pad `S2`, five decoupling caps and `J14` pad 12.** A 74HC165 runs from 2 V to 6 V, and the Arduino reads 5 V logic directly.

⚠️⚠️ **DO NOT CONNECT THE TEENSY WHILE THESE CHIPS RUN AT 5 V.** The `Q7` outputs would present 5 V to a Teensy 4.1 input, which is **not 5 V tolerant**. Put the board back on `+3V3` first.

❓ **Not verified: that the five decoupling caps on `+3V3` are rated above 5 V.** Ceramic parts normally are. Read them if 5 V stays on for long.

#### New serial commands

| Command | What it does |
|---|---|
| `b` | read both chains **now** and print the raw bytes, both integrity checks, and a per-control table of A, B, step count, detents, bad transitions and button state |
| `v` | encoder and button event log on or off, on by default |
| `a` | zero every encoder count and error count |

The sketch polls both chains **every pass of `loop()`**, so a quadrature step is not missed. A full display repaint costs about 5 ms and happens once per step period, by default every 200 ms.

**Decoding.** A standard 16-entry quadrature table turns each A-and-B transition into ±1. Four steps make one detent on most parts. ⚠️ **`UP` and `DOWN` are the net sense, not a proven rotation direction** — nothing here establishes which way is clockwise.

🔑 **A rising "bad transitions" count is a real diagnostic.** It counts samples where both bits moved at once, which means a missed sample, a bouncing contact, or a wrong bit in the table. A count that climbs on one encoder only points at that part.

🔑 **Press and HOLD, then send `b`.** A held button appears in the static dump with no capture window to miss. This rig has had three empty captures that were indistinguishable from dead buttons.

⚠️ The sketch now uses **FLASH 22,662 of 32,256, or 70%**, and RAM 706 of 2,048. Headroom is getting short on the Uno.

---

## Master Blocks

Not a separate board — these live on the lobe of the [Master + Bus Board](#master--bus-board).

| Block | Intended | As drawn |
|-------|----------|----------|
| Teensy 4.1 | `U2`, symbol and footprint already in the project (`teensy:Teensy4.1` / `teensy:Teensy41`) | ✅ |
| External bus pair | *Was:* level shifters to the 5 V Kosmo bus, slave address 11. **Now: the inter-case serial link** *(2026-10-03)* | ✅ **direct, and now correctly so** — `J30.3 → Teensy 16` (`SCL1`/`RX4`), `J30.4 → Teensy 17` (`SDA1`/`TX4`). No shifter needed Teensy-to-Teensy at 3.3 V; no pull-ups on this board. ⚠️ If this pair is ever driven as I2C, the shifter and pull-up objection returns |
| SERIAL-BUS / CAN-BUS headers | — *(not in the original intent; found on the board)* | ⚠️ **`J33` "SERIAL-BUS" (RX/TX/GND) and `J32` "CAN-BUS" (CTX/CRX/GND) have only pin 1 (GND) connected.** Signal pins sit on auto-named nets (`Net-(J33-Pin_2)`, `Net-(J33-Pin_3)`) and reach nothing. See below |
| CLOCK IN → CLOCK OUT | **Hardware pass-through** — 5 V in at `J21`, copied to `J18`, tapped down to an interrupt pin. Teensy not in the path | ⚠️ `J21` exists but its `D20` lands on the **same net as Teensy 6**, which drives the output buffer — input and output are one node. Needs splitting; see below |
| RESET | Jack or button to an interrupt-capable pin | ⚠️ `J19` + `D19` + `R24` 10 K pull-up — the diode faces the wrong way, so the pin can never be pulled low. See below |
| MIDI IN | Opto-isolated (H11L1 or 6N138) | ✅ `U11` 6N138, `R19` 220 Ω, `D17`, `R21` 10 K, `R20` 1 K. ✅ **Receives MIDI, validated 2026-12-09** — ⚠️ it was silent until that date because `U11` **was not in its socket**; see the note below the flying-lead mapping |
| MIDI OUT A + B | **One UART TX** through two independent series-resistor buffers — the outputs are duplicates | ✅ 220 Ω in all four legs (`R22`/`R23` +5 V, `R30`/`R67` driver). ⚠️ both driver legs still share `U12.4` |
| MAX7219 level shifting | 74AHCT125 at 5 V | ✅ **`U33` wired and verified** — four channels, power unit on `/+5V`, all four `OE` tied low (⚠️ pin 13 via Teensy pad 34, not the `GND` net) |
| 3.3 V supply | Bus-supplied; **no local LDO** | ✅ `/+3V3` from `J30.2`, kept separate from `/TEENSY_3V3` by design |
| USB host | Header, **all FOUR wires** — +5 V, D−, D+, GND to the hub. VHST unconnected | ✅ `J20` 4-pin: +5 V, D−, D+, GND; VHST (pad 55) unconnected. ✅✅ **AS-BUILT, VALIDATED 2026-12-16: the hub is BUS-POWERED. `J20` pad 1 IS wired**, fed from the module's 4 A PSU through a **500 mA fuse**. ⚠️ The 2026-10-11 "hub has its own 5 V 4 A PSU" entry was the MODULE's PSU, conflated. ❗ The old "leave `J20.1` unwired" rule is **VOID** |
| SD card | Teensy 4.1's built-in slot — faces rearward on the lobe, reachable with the back cover off | ✅ nothing to draw |
| Schmitt inverter | 74HCT14 | ⚠️ `U12` is a **`74HC14`**, not HCT — see below |

### ⚠️ The SERIAL-BUS and CAN-BUS headers are ground-only

*Found 2026-10-03, reading the fabricated board's netlist rather than the schematic.*

Two 1×3 vertical pin headers sit at the right edge of the root sheet, silkscreened for exactly the two inter-case links this system has considered:

| Ref | Value | Pin 1 | Pin 2 | Pin 3 |
|-----|-------|-------|-------|-------|
| `J33` | `SERIAL-BUS` | GND — ✅ connected | TX — ⚠️ `Net-(J33-Pin_2)` | RX — ⚠️ `Net-(J33-Pin_3)` |
| `J32` | `CAN-BUS` | GND — ✅ connected | CRX — ⚠️ `Net-(J32-Pin_2)` | CTX — ⚠️ `Net-(J32-Pin_3)` |

**The RX/TX/CTX/CRX labels are free text on the schematic, not net labels.** No wire reaches either header's signal pins — the furthest wire endpoint on the sheet is at x = 393.7 mm and the pins sit at x ≈ 400 mm. In the PCB both signal pads carry auto-named single-pad nets, which is the unambiguous signature of an unconnected pin.

So on the boards as ordered, both headers are **ground breakouts with a misleading silkscreen**. The working serial pair is the dual-purpose one on `J30` (pins 16/17), which is where the link should land.

⚠️ **Two things follow, and both are cheap now and annoying later:**

1. **Do not make up a link cable against the `J33` silkscreen.** It will have continuity on one conductor and nothing on the other two, and the fault will look like a firmware problem at the far end.
2. **Decide which header the link uses before populating.** Either accept `J30`'s pair and treat `J33` as unused, or add two wire links from `J33.2`/`J33.3` to Teensy pads 39/38 so the labelled connector is the real one. The second is tidier mechanically and is two short wires on a board that is already going to need a few.

*This is a good example of why the netlist is the fact and the schematic is the intention: visually, both headers look placed and labelled.*

### Teensy 4.1 — footprint and build notes

**Socket it on female headers**, don't solder it down: the module stays replaceable and its USB port stays usable. Costs ~10 mm of stack height — check that against the ~20 mm the lobe has behind the step-settings board, and mount it on the lobe's *rear* face so USB and the microSD slot face the back cover.

⚠️ **Cut the VUSB/VIN pads on the underside of the module.** The Teensy is powered from the 5 V Kosmo bus on VIN, and USB gets plugged in for programming — without the cut, a PC's USB 5 V is tied to a 40 A rail. PJRC documents the pad pair for exactly this case. It is a knife job on the Teensy itself, not something the PCB does, so it belongs on the build checklist.

#### ✅ PSRAM fitted and validated — 2026-10-09

One **8 MB PSRAM chip** (QSPI, `APS6404L`-class) is soldered to the **first** of the two bottom-side
footprints — the one on `FLEXSPI2_A_SS0_B` / `GPIO_EMC_24`. Verified with
[`teensy41_psram_memtest`](https://github.com/PaulStoffregen/teensy41_psram_memtest): **8 Mbyte detected
at 105.6 MHz, and the full sweep of 57 patterns (44 pseudo-random, 13 fixed) across the whole 8 MiB
passed with zero errors in 29.60 s** — ~31 MiB/s aggregate, including per-word `volatile` access and a
full cache flush every pass. This is the hardware the sequencer's
[memory model](16-channel-sequencer.md#memory-model--decided) rests on.

⚠️ **Which footprint matters, and the failure mode is silent.** The core's `configure_external_ram()`
(`cores/teensy4/startup.c`) probes position 1 first and **gives up entirely if it is empty** — it never
looks at position 2. A chip soldered to the second (flash) footprint therefore reports `0 Mbyte`,
indistinguishable from no chip at all. The core also **whitelists the vendor ID**: only `0x5D0D`
(AP / Ipus / ESP / Lyontek) and `0x5D9D` (ISSI) are accepted, so an unlisted or counterfeit part reads 0
even if perfectly soldered.

⚠️ **The first attempt here read `0 Mbyte` and was fixed by reworking the joints** — so treat a 0 as a
solder fault before suspecting the part. Check **CS and SCK first**: the ID read is a plain SPI-mode
command, so an open CS or SCK fails detection outright, whereas a bad `SIO2`/`SIO3` would usually detect
fine and then fail the pattern tests.

The chip adds ~1 mm on the underside, within the clearance the female headers already provide, so it does
not change the stack-height budget above.

⚠️ **The footprint in the project has 14 pads too many, all wrongly through-hole.** `teensy.pretty/Teensy41.kicad_mod` has 67 `thru_hole` pads:

| Pads | What | Verdict |
|---|---|---|
| 1–48 | The two edge headers, y = ±7.62 (0.6″ rows on a 0.7″ board) | ✅ correct |
| 55–59 | 5-pin USB host header, 2.54 mm pitch | ✅ keep — needed for the internal synths |
| 49–54, 60–67 | Ethernet header (2.0 mm pitch), SD / bottom-side pads, VUSB-VIN pair | ❌ delete |

The real module has 42 breadboard-accessible I/O on the edges plus **bottom-side SMT pads** — those cannot be through-holes, and with the module socketed they are unreachable anyway. Trim footprint and symbol together to **53 pins**. The design uses 18 GPIO of 42, so nothing is lost.

*The `jenschr/Teensy-4.1-example` repo is not a fix for this — MIT licensed, so reuse is permitted, but it is a carrier-board example whose symbol is for the bare IMXRT1062 (its own README calls it "really clumsy"), and it deliberately brings out all 55 pins except D41. More pins exposed, not fewer.*

### Panel I/O wiring — decided

The jacks and the three MIDI DIN sockets are **panel-mount, wired directly to this board** as flying leads, in the same style as the 160 buttons — `J13`, `J17`, `J31` are drawn as generic 2- and 3-pin headers for exactly that. The lobe's position at the bottom of the panel keeps the runs short, but they still pass ten fins each switching 6 DIG lines at up to 240 mA / ~6.4 kHz, so:

1. ⚠️ **A clock or reset input needs hysteresis at the board end, not just a buffer.** These are the only leads where injected noise becomes an *audible* fault — a phantom edge on the 24 PPQN interrupt is a timing glitch, not a cosmetic one. Use a Schmitt trigger or a comparator with hysteresis, plus a small input RC, and a minimum-interval guard in the ISR.
2. **Twisted pair with its own ground return for every jack** — clock, reset and each MIDI socket. Do not use chassis ground as the return. Route the bundle along a panel edge, and cross the fins at right angles if it must cross at all.
3. **Keep the MIDI OUT series resistors at the driver end**, on this board, so the run is already current-limited rather than a bare 5 V edge on unshielded wire.
4. **Leave pin 2 (shield) unconnected at the MIDI IN socket**, per the MIDI spec — grounded only at the OUTs. Otherwise you build a ground loop into a module sitting behind a 40 A bus.

##### Flying-lead mapping — which header pad goes to which DIN pin

**Read from copper, not from the schematic** *(2026-11-03)*. `J13`, `J17` and `J31` are generic headers, so the symbol does not say which DIN pin each lead belongs to. The mapping below is pad→net→first part, taken from `kosmo-16-channel-sequencer-main-board.kicad_pcb`.

| Header | Silk | Pad | First part on the net | DIN pin |
|--------|------|-----|-----------------------|---------|
| `J13` MIDI IN | `D4` | 1 (square) | `R19` 220 Ω → `U11.2`, 6N138 LED anode | **4** |
| `J13` MIDI IN | `D5` | 2 | `U11.3` LED cathode + `D17` anode | **5** |
| `J13` MIDI IN | — | — | not brought out — 2-pin header by design | 2 — **leave open** |
| `J31` MIDI OUT 1 | `GND` | 1 (square) | `GND` | **2** |
| `J31` MIDI OUT 1 | `D5` | 2 | `R30` 220 Ω → `U12.4`, gate B output | **5** |
| `J31` MIDI OUT 1 | `D4` | 3 | `R22` 220 Ω → `/+5V` | **4** |
| `J17` MIDI OUT 2 | `GND` | 1 (square) | `GND` | **2** |
| `J17` MIDI OUT 2 | `D5` | 2 | `R67` 220 Ω → `U12.10`, gate E output | **5** |
| `J17` MIDI OUT 2 | `D4` | 3 | `R23` 220 Ω → `/+5V` | **4** |

⚠️ **The silk order differs between the three headers.** MIDI IN reads `D4, D5`; both OUTs read `GND, D5, D4` — D4 and D5 are reversed on the OUTs relative to the IN. Pin 1 is the square pad on all three. Read the silk per socket rather than copying the pattern.

**Socket orientation when making the cables.** DIN-5 (DIN 41524) numbers run **1–4–2–5–3 left to right facing the holes**. The leads are soldered from the other side, where that mirrors to **3–5–2–4–1 left to right** — pin 2 is the centre lug, pin 4 the lug immediately clockwise of centre (right, arc apex up), pin 5 immediately anticlockwise (left). Most panel sockets carry moulded numbers beside each lug; those beat any drawing.

**The MIDI OUT `GND` lead goes to DIN pin 2 — the centre lug — and nowhere else.** Do not also bond it to the socket shell or the panel: the shell is chassis, and tying signal ground to it recreates the loop that item 4 above exists to avoid. Grounding pin 2 at the OUTs and leaving it open at the IN is the MIDI spec's asymmetry, and it is deliberate.

✅ **Swapping 4 and 5 is not destructive.** On the IN, `D17` clamps the reverse and the port simply receives nothing; on an OUT the loop just never completes. It fails silently, so check it at bring-up rather than assuming.

###### ✅ MIDI IN receives — and the fault was a missing chip *(2026-12-09)*

**`U11`, the 6N138 opto-coupler, was not fitted.** The human inserted it and the input
received MIDI at once. ✅ That also clears the `J13` socket wiring as built, so the
reverse-bias theory above did **not** cause this fault. ⚠️ The silk difference between the
three headers is still real — keep reading the silk per socket.

🔑🔑 **A missing chip and a mis-wired net give the same symptom: total silence, no damage.
So confirm that every socketed chip sits in its socket before you meter a net.** One
diagnosis session on 2026-12-08 ran against a part that was not there. ❓ Which other chips
on this board sit in sockets is **not recorded** — check the board before you trust a net
reading on any of them.

⚠️ **Note entry from a keyboard is not validated.** The port receives bytes. The firmware
gesture is a separate claim.

###### ✅ The received bytes were corrupt — the opto was a tired salvaged part *(2026-12-09)*

**Resolved. `U11` was a 6N138 salvaged from a system that last ran more than ten years ago.
It passed current and it switched, but too slowly. A second 6N138 fixed it, and the loopback
is clean at 31250 baud.**

🔑🔑 **An optocoupler that "was working" in an old system is not a known-good part.** The
LED loses output over years, the current transfer ratio falls with it, and the output stage
then switches marginally instead of cleanly. ⚠️ The mechanism inside the old part is **not**
established. What is established is that the fault followed the part.

**The bit-level signature, and it is the reusable part of this.** One G# key press printed a
stream of `C1` status bytes with one data byte each, plus `11 30 40` and many `00`. The
loopback then showed the rule:

| On the wire | Arrived as | The lost bit |
|---|---|---|
| `90` note-on | `80` note-off | bit 4, an isolated 1 |
| `F8` clock | `F0` | bit 3, the first 1 of a run of five |
| `30` note 48 | `20` | bit 4, the first 1 of a run of two |
| `29` note 41 | `21` | bit 3, an isolated 1 |
| `67` velocity 103 | `47` | bit 5, the first 1 of a run of two |

🔑 **Every loss is the FIRST 1 of a run, and runs of 1s survive.** That is one fault and one
direction: the rising edge at the opto output arrives late, so a 1 that follows a 0 has not
crossed the logic-high threshold when the Teensy samples it. Read that pattern and you do not
need a scope.

⚠️ **The firmware was never at fault, and it looked as if it was.** A received `0x80` is a
note-off, and the parser drops note-offs by design, so note entry never saw a note-on.

**Three tests did the work, and each one is reusable.**

1. 🔑 **The DIN loopback.** One cable from MIDI OUT A into MIDI IN. The Teensy drives both
   ends, and its transmitter was already proven, so this excluded the keyboard, its cable and
   its settings in one step.
2. 🔑🔑 **The slow-baud A/B.** It moves the transmitter and the receiver together, 31250
   against 3125. Clean at 3125 and corrupt at 31250 proves the input cannot follow the edges,
   and it excludes every static fault at once — a wiring, polarity or parser fault corrupts
   at any rate. **No instrument talks at 3125, so this works only with the loopback cable
   in.** ⚠️ A serial command `b` did this on the day. **It was REMOVED on 2026-12-09 at the
   human's request.** To repeat the test, change `MIDI_BAUD` in `src/MidiController.h`. A
   comment at that constant records the method.
3. **The passives, metered before the part was blamed.** `R20` 1 kΩ **in circuit** from
   Teensy pin 7 to the 3.3 V rail, which proves both joints and not just the part.
   `R21` 10 kΩ. `R19` 220 Ω.

⚠️⚠️ **One trap cost a whole round of wrong analysis.** `benchPattern()` printed "notes 57,
60, 63, 66" while writing 45, 48, 41 and 43. I compared the received bytes against that
message and read a clean capture as corrupt. 🔑 **Take the expected values from the code that
writes them, never from the message that describes them.** The message is fixed.

✅ **The input circuit is correct. Read pad to net from `kosmo-16-channel-sequencer-main-board.kicad_pcb`:**

| Net | Pads on it |
|---|---|
| `Net-(D17-K)` | `J13` pad 1 → `R19` 220 Ω → `U11` pad 2, the LED anode |
| `Net-(D17-A)` | `J13` pad 2 → `U11` pad 3, the LED cathode, plus `D17` |
| `/MIDI_IN_POST_OPTO` | `U11` pad 6 → `R20` pad 2 → Teensy pad 9, which is pin 7, RX2 |
| `/TEENSY_3V3` | `R20` pad 1 — so **`R20` 1 kΩ is the pullup to 3.3 V**, not a series resistor |
| `GND` | `R21` pad 1 — **`R21` 10 kΩ runs from `U11` pad 7 to ground** |

That matches the MIDI specification's own circuit. Current ON is logic 0, the LED pulls
pin 6 low, and the pullup gives the idle mark. `R21` on pin 7 is the 6N138's turn-off
speed-up resistor, and `R20` at 1 kΩ to 3.3 V is a fast pullup at a safe level.

✅ **Also proven:** the baud is 31250 at both ends, and the working MIDI OUT proves that same
Serial2 clock. The flying-lead polarity at the socket is right, and a reversed LED would give
silence rather than bytes.

🔑 **The loop current, for the next time this circuit is in question.** The loopback drives
about **5.4 mA** through the opto LED: (5 V − 1.3 V LED − 0.1 V driver) ÷ 660 Ω, across
`R22` 220 Ω, `R19` 220 Ω and `R30` 220 Ω. ⚠️ `R19` matters in **both** directions. Too large
starves the LED. Too small is also bad, because a 6N138 driven hard saturates its Darlington
deeply and then takes **longer** to turn off.

❓ **Still never verified on this input:** the switching times against a datasheet for the
part in hand, and whether the panel's LED drive injects anything into these flying leads. The
hardware doc asks for twisted pair with its own ground return on every jack lead, and the
fins switch up to 1.8 A at about 6.4 kHz nearby. **The intensity A/B was never run** — with
the loopback in and the monitor on, press `-` down to `0x01` and `+` back up, and watch
whether the byte pattern moves. It is the cheapest noise test this module has.
#### What is actually drawn — the panel I/O item by item

##### Clock — a hardware pass-through, decided 2026-09-18


✅ **The firmware takes this input as of 2026-12-13.** `src/Clock.h` attaches a RISING interrupt to
**pin 15** and sets `pinMode` to `INPUT`. 🔑 **Never `INPUT_PULLUP` here** — the internal pull-up
would fight `R71`, the 3.3 kΩ lower leg of the divider. `R69`, the 100 kΩ to ground on the 5 V node,
already gives a defined low with nothing patched. See
[the main doc](16-channel-sequencer.md#-the-clock-in-jack-is-implemented-and-validated-2026-12-13). ⚠️ **Not yet
validated on hardware** — no edge has been seen in firmware.

**The clock output is a copy of the clock input, and the Teensy is not in the path.** `J21` (`CLOCK-IN`) receives a 5 V clock from the Tempo module; `J18` reproduces it; the Teensy taps it as an interrupt. All the conditioning happens on the **5 V side**, and only the Teensy branch is shifted down — the opposite of the earlier arrangement, which had Teensy pin 6 driving the output.

✅ **The expected level is now stated in the specification, and it agrees with what is drawn.** The user manual's 2026-10-06 revision asks for a "**+5 V** clock signal with 24 ppqn" — the level this conditioning chain was designed around, so nothing here changes. ⚠️ It does not answer [main doc open question 6](16-channel-sequencer.md#open-questions): *where* Case 2's clock comes from is still open, and a patch cable from Case 1's Tempo module is still ruled out.

```
J21.2 ──[D20]──┬──[R 1K]──► U12.5  (gate C in, HCT Schmitt, 5 V)
               └──[R 100K]── GND        U12.6 ──► U12.9 (gate D in)
                                        U12.8 ──┬──[D18]──► J18.2   5 V copy, non-inverted
                                                 │
                                                 └──► level-down ──► Teensy pin 15 (interrupt, RISING)
```

Why each part is there:

- **`D20` in series** blocks negative swing from anything patched into the jack.
- **1 kΩ series** limits current into the HCT input clamp if a 10 V gate arrives: (10 − 0.7 − 5.5) / 1 kΩ ≈ 3.8 mA against a ±20 mA clamp rating.
- **100 kΩ to GND** gives a defined low with nothing patched, so the output never floats.
- **HCT earns its place here.** After `D20` a 5 V clock arrives at 4.3 V; HCT's V_IH is 2.0 V, so the margin is wide, and the Schmitt hysteresis cleans up a long patch cable's edges before anything downstream sees them — which is [item 1](#panel-io-wiring--decided) above, satisfied in hardware.
- **Two inversions** (C then D) give a non-inverted copy, so the jack reproduces the input polarity and the Teensy triggers on RISING.
- **Tap the Teensy branch from `U12.8`, before `D18`** — full 5 V swing, predictable ratio, and `D18` goes on blocking anything patched into the *output* jack.

**Level-down: a resistor divider, decided 2026-09-18.** No second logic package.

```
U12.8 (74HCT14 out, 5 V) ──[R 2.2K]──┬──► Teensy pin 15  (interrupt, RISING)
                                      │
                                    [R 3.3K]
                                      │
                                     GND
```

5 V × 3.3/(2.2 + 3.3) = **3.00 V**, source impedance 2.2K∥3.3K = **1.32 KΩ**.

| Check | Value | Limit | Margin |
|---|---|---|---|
| High level, 5 V nominal | 3.00 V | V_IH 2.31 V (0.7 × 3.3) | +690 mV |
| High level, rail at 4.75 V | 2.85 V | 2.31 V | +540 mV |
| High level, rail at 5.25 V | 3.15 V | abs max 3.6 V | −450 mV |
| Edge into ~25 pF | ~33 ns | 4 ms between pulses at 300 BPM | negligible |

Two properties make the divider the right choice here rather than a compromise. The source is a **74HCT14 output** — a strong CMOS driver reaching within ~100 mV of its rail, so the ratio is predictable in a way a weak driver's would not be. And the tap is **downstream of the Schmitt gate**, so the divider sees an already-clean fast edge; the slower RC slope cannot produce multiple interrupts from one clock pulse.

⚠️ **Do not substitute a series resistor alone**, relying on the Teensy's ESD structures to clamp the excess. The i.MX RT1062 I/O is not specified for continuous overvoltage; that path degrades the pin over time rather than failing visibly.

⚠️ **And if a buffer is ever fitted instead, it is not a second HCT125.** Up-shifting and down-shifting need opposite rails and opposite input thresholds: `U33` is a **74AHCT125 at 5 V** (TTL inputs, V_IH = 2.0 V, so 3.3 V reads high and the output swings to 5 V), whereas a down-shifter must be a **74LVC125 at 3.3 V**, whose inputs are specified to 5.5 V *regardless of V_CC*. Powering an HC/HCT125 from 3.3 V does not make it a down-shifter — absolute-max input is V_CC + 0.5 V, so a 5 V signal forward-biases the input protection diode and injects current into the 3.3 V rail. 5 V-input tolerance is a property of the LVC family, not of the rail chosen.

⚠️ **Rename the net.** `/CLOCK_IN` currently spans what are now two nets — the conditioned 5 V node and the divided Teensy node. `CLOCK_5V` and `CLOCK_TEENSY` say what each one is; the present name describes an output.

**Consequence: the module can no longer generate a clock**, only repeat one. That is the intent — it keeps a single timebase for the whole system. Teensy pin 6 is freed. If the option is ever wanted back it is cheap: gate F is spare, so `Teensy 6 → U12.13 → U12.12 → a second diode → J18.2` diode-ORs a Teensy-generated clock onto the same jack alongside `D18`. Worth leaving the pads even if they stay unstuffed.

`U12` then has every gate placed: **A, B, E** for MIDI OUT, **C, D** for the clock, **F** spare or the optional OR.

##### Isolated clock from Case 1 — the hand-wired 6N138 board

✅ **Decided 2026-10-06: Case 2's clock comes from Case 1 through an opto, tapped from Case 1's existing
clock splitter.** This is transport C of [open question 6](16-channel-sequencer.md#where-the-clock-crosses),
built as a small hand-wired board, with the barrier at the **Case 2 end**.

⚠️ **The cable does carry Case 1's ground — and that is fine.** An earlier revision of this section said it
"carries no ground reference", which was wrong. Conductor **B** *is* Case 1 GND; if the Case 1 end is a TS
plug into the splitter, B is literally the sleeve. The invariant that makes this isolated is narrower and
more useful:

> **No conductor is common to both grounds.** Case 1's ground enters the cable, crosses into Case 2's
> enclosure, and **dies on the 6N138's LED cathode (pin 3)** — the input side of the optical barrier. It
> never reaches Case 2's ground, Case 2's +5 V, or anything referenced to them.

So what separates the legal version from the prohibited patch cable is **only what the far end lands on**:

| Far end of the same two wires | Result |
|---|---|
| The **opto's LED** (pins 2–3) | ✅ Isolated. The loop stays entirely Case-1-referenced |
| Case 2's **CLOCK IN jack** | ❌ Bonded. That jack's sleeve is Case 2 ground, so the two chassis are tied — the thing [rule 2](inter-case-interconnect.md#rules-that-hold-regardless-of-the-link) forbids |

⚠️ **Which makes the connector choice a safety interlock, not a preference.** The Case 1 end may perfectly
well be a TS plug — it is only a tap. But the **Case 2 end must not be**, and the two ends must be
*different* connector types, so that the cable physically cannot be plugged into a patch jack. Give it a
plug that fits nothing on either panel except its own socket.

⚠️ **And treat the LED side of the board as a floating island.** Pins 2 and 3, their traces and the two
cable cores are at Case 1 potential inside Case 2's enclosure. A pinched wire, a solder whisker or a
mounting screw touching that side creates the bond silently, with nothing to see and no symptom but hum.
Keep a visible clearance gap from Case 2's ground pour, its chassis and any hardware.

This is the same arrangement a MIDI input uses — which is exactly what this circuit is, and MIDI has the
identical property: the sender's ground travels in the cable and stops at the receiver's opto.

**The cable and the LED loop:**

```
  CASE 1                       │  cable: 2 cond. + shield  │  CASE 2 — hand-wired board
                               │                           │
  splitter ──[R_LED]───────────┼────────── A ──────────────┼──┬──────────► pin 2  (LED anode)
  (Tempo clock, 5 V)           │                           │  │
                               │                           │ [D_rev]  1N4148, cathode to pin 2
  CASE 1 GND ──────────────────┼────────── B ──────────────┼──┴──────────► pin 3  (LED cathode)
                               │                           │
        shield ─ Case 1 only ──┘   (NOT at both ends)       │
```

**The board**, with the 6N138 drawn as the DIP it is — pins 1–4 down the left, 8–5 down the right:

```
                        6N138  (DIP-8)
                      ┌──────────────────────┐
         (NC)   1 ────┤ •                    ├──── 8  (VCC) ── +5V
    LED anode   2 ────┤                      ├──── 7  (VB)  ── open
  LED cathode   3 ────┤                      ├──── 6  (VO)  ──► see below
         (NC)   4 ────┤                      ├──── 5  (GND) ──── GND
                      └──────────────────────┘
                         C_byp 100n across pins 8–5

        pin 6 (VO) ──┬── [R_PU 2k2] ── +5V
                     └──► 74HC14 in ──► 74HC14 out ──[D_inj 1N4148]──► CLOCK IN jack, tip terminal
```

⚠️ **Build from the connection list, not the sketch.** This is the artifact to wire against:

| 6N138 pin | Goes to |
|---|---|
| **1** | nothing — NC |
| **2** (LED anode) | cable conductor **A**, which is `R_LED` from Case 1's splitter node; also `D_rev` **cathode** |
| **3** (LED cathode) | cable conductor **B**, which is Case 1 GND; also `D_rev` **anode** |
| **4** | nothing — NC |
| **5** (GND) | Case 2 GND, and one end of `C_byp` |
| **6** (VO) | `R_PU` 2.2 kΩ up to +5 V, **and** the 74HC14 gate input |
| **7** (VB) | open |
| **8** (VCC) | Case 2 +5 V, and the other end of `C_byp` |

74HC14: pin 14 → +5 V, pin 7 → GND, 100 nF across them at the chip, chosen gate's output → `D_inj` → the
jack's tip terminal. ⚠️ **Tie the five unused gate inputs to GND.** A floating CMOS input oscillates,
draws supply current and couples into its neighbours — on a hand-wired board it is the most likely cause
of a circuit that works on the bench and misbehaves in the case.

⚠️ **Verify the pinout against the datasheet for the parts you have.** The standard 6N138 is 1 NC,
2 anode, 3 cathode, 4 NC, 5 GND, 6 `V_O`, 7 `V_B`, 8 `V_CC` — the MIDI-input pinout — but a part number is
not a promise, and this is the one error that costs a chip.

**Bill of materials — five parts.**

| Part | Value | Why |
|---|---|---|
| `R_LED` | **2.2 kΩ** to start, **680 Ω** if the node is strong | Sets LED current: 1.6 mA at 2.2 kΩ, 5.1 mA at 680 Ω, from `(5 − 1.5 V) / R` |
| `D_rev` | 1N4148, **anti-parallel across pins 2–3** (cathode to pin 2) | The 6N138's LED is rated **5 V reverse**. A negative swing on a patched node would exceed it; this clamps to ~0.7 V |
| `R_PU` | 2.2 kΩ, pin 6 to +5 V | The output is open-collector. 2.2 kΩ gives a faster rise than MIDI's usual 4.7 kΩ, and nothing here needs the current saving |
| `C_byp` | 100 nF, **pin 8 to pin 5** — not to the +5 V rail somewhere else on the board | Standard, and the output is a Darlington switching into a pull-up |
| `74HC14` + `D_inj` | one gate; 1N4148 | Inverts (see polarity below) **and** Schmitt-conditions the Darlington's lazy rising edge. `D_inj` lets the panel jack and this feed coexist |

⚠️ **Why a 6N138 is the right part here, and not a 4N35.** The output is a **split Darlington**, so CTR is
specified at **≥400 % at `I_F` = 1.6 mA** — that is ≥6.4 mA of sink against the 2.1 mA the 2.2 kΩ pull-up
asks for, **3× margin at the lowest LED current**. That is what lets the circuit work from a *weak* source,
which matters because Case 1's splitter node may well have a series diode or resistor in it. A plain
phototransistor opto at CTR ≈ 100 % would be marginal at 1.6 mA.

**Polarity — the one thing that will silently misbehave if it is wrong.** The opto inverts and the 74HC14
inverts again, so the chain comes out non-inverted and the Teensy's **RISING** interrupt is unchanged:

| Stage | Clock HIGH in Case 1 | Clock LOW |
|---|---|---|
| LED | current flows | off |
| 6N138 pin 6 (open collector) | **LOW** | HIGH (pulled up) |
| 74HC14 output | **HIGH** | LOW |
| `D_inj` → jack tip → `D20` → 1 kΩ → `U12.5` | HIGH | LOW |
| `U12.6` (gate C) / `U12.8` (gate D) | LOW / **HIGH** | HIGH / LOW |
| Teensy pin 15 via the divider | **HIGH** | LOW |

⚠️ **Skip the 74HC14 and the clock still runs** — on the falling edge, offset by one pulse width, and
offset *differently* if the source's duty cycle changes with tempo. It looks like a working clock that is
mysteriously late against Case 1's drums. Fix it in hardware, not with a `FALLING` in firmware.

**Where it lands: the CLOCK IN jack's tip terminal, internally, through `D_inj`.** No main-board
modification at all — the existing `D20` → 1 kΩ → 100 kΩ → HCT Schmitt conditioning does its usual job.
⚠️ This is **not** the thing the isolation rule prohibits: the rule is against an external patch cable
*between the cases*, because of its sleeve ground. An internal wire to the same terminal adds no ground
path. Two series diodes (`D_inj` + `D20`) drop ~1.4 V, so ~3.6 V reaches the 1 kΩ node against HCT's 2.0 V
`V_IH` — still comfortable, and the 100 kΩ pulldown already defines the idle low for both sources.

**Three things to get right in the cable and connector:**

1. ⚠️ **Ground the shield at ONE end only — Case 1.** A shield bonded at both ends *is* the second chassis
   bond this whole circuit exists to avoid. This is the easiest way to build the fault you are preventing.
2. ⚠️ **The Case 2 end must not be a 3.5 mm jack, and must not match the Case 1 end.** This is an
   interlock, not a style choice: the two conductors are harmless on the LED and a chassis bond on a jack
   sleeve, so the cable has to be physically incapable of reaching a patch point. A TS plug at the Case 1
   tap is fine — it is only a tap — provided the other end fits nothing but its own socket.
3. ⚠️ **And think twice before using a 5-pin DIN**, tempting though it is — this *is* a MIDI input stage
   electrically, and the sequencer has a real MIDI IN on the same panel. A DIN-shaped clock-link socket
   invites someone plugging a keyboard into it, which would inject note data as clock edges. If a DIN is
   used anyway, label it unmistakably.

✅ **Nothing here is wasted if transport 6a is ever preferred instead.** This board *is* a MIDI input
stage: feeding it MIDI clock bytes rather than a raw gate changes what drives the loop in Case 1 and what
reads pin 6 in Case 2, and not one component on the board.

**Before wiring it to the sequencer — two measurements, both quick:**

1. ⚠️ **Load the splitter node with the LED and check it still drives.** This is the one real unknown: if
   that node has a series diode or resistor, pulling even 1.6 mA may sag it. Start at 2.2 kΩ, confirm pin 6
   swings fully 0 → 5 V, and only then consider 680 Ω for margin.
2. **Count edges at the 74HC14 output** against Tempo's BPM — 24 PPQN at 120 BPM is 48 Hz, at 300 BPM
   120 Hz. Also check the DC level with the clock stopped, which catches a polarity error before it reaches
   the sequencer.

**Jitter is a non-issue at this rate.** The 6N138's propagation delays are sub-microsecond to a few
microseconds and asymmetric between edges; against **8.3 ms** between pulses at 300 BPM that is under
0.05 %. What little edge *variation* the Darlington contributes is in its slow rising edge, which is
precisely what the Schmitt at its output removes. ⚠️ Check the delay figures in the datasheet for the parts
you actually have, rather than taking those magnitudes on trust. Pin 7 (`V_B`) is left **open**, as MIDI
inputs do; a 100 kΩ–1 MΩ resistor from pin 7 to pin 5 sharpens turn-off at some cost in CTR, and is
unnecessary here.

##### `J19` RESET cannot register a reset as drawn

```
J19.1 ── GND      J19.2 ──► D19 anode … cathode ──► /RESET ──► Teensy 14 (pad 36)
                                                      └── R24 (10 kΩ) ──► /TEENSY_3V3
```

`R24` holds the pin **high** at idle and `D19`'s **cathode** faces the pin, so conduction would need the anode 0.7 V above the cathode — 0 V above 4.0 V. Pressing the button does nothing; the pin sits at 3.3 V permanently.

Note also that **Teensy 4.1 has no reset pin**, so pin 14 can only mean a *soft* reset in firmware — which is the right approach. (`PROGRAM`, pad 53, currently unconnected, is the on-board button's line; grounding it enters the bootloader, not a restart. Not what belongs on a panel button.)

If `J19` is a **button**, delete `D19`:

```
/TEENSY_3V3 ──[R24 10K]──┬── Teensy pin 14 ──[100nF]── GND
                         └── J19.2 ──(button)── J19.1 ── GND
```

`pinMode(14, INPUT_PULLUP)` makes `R24` belt-and-braces; LOW = pressed; reboot with `SCB_AIRCR = 0x05FA0004;`. ⚠️ Guard it in firmware — require ~50 ms held, or a double press, so one sampled LOW cannot reboot the sequencer mid-song. If `J19` is instead a **panel jack** anyone can patch into, it needs the clock input's treatment above, since pin 14 is not 5 V tolerant.

##### MIDI OUT — resistors ✅ fitted, one shared node left

```
Teensy 8 (TX2) ──► U12.1 (A in) ──► U12.2 (A out) ──► U12.3 (B in) ──► U12.4 (B out) ──┬──[R30 220]──► J31.2
                                                                                        └──[R67 220]──► J17.2
+5V ──[R23 220]──► J17.3          +5V ──[R22 220]──► J31.3
```

✅ **Both legs of both sockets now carry 220 Ω** (`R22`/`R23` in the +5 V legs, `R30`/`R67` in the driver legs), which is the standard current loop, ~8.4 mA per socket. The double inversion is also correct: MIDI idles with *no* current, so TX high must give a high at the socket.

⚠️ **Both sockets still share gate B's output at `U12.4`** — ~17 mA out of one pin. That is inside the '14's 25 mA absolute maximum but far past the 4–6 mA at which V_OL is specified, so the low level sags and the two sockets interact. Gates **E** and **F** are unplaced, so the fix costs no parts:

```
Teensy 8 ──► U12.1 (A in)
            U12.2 (A out) ──┬──► U12.3  (B in)  ── U12.4  ──[R30 220]──► J31.2
                            └──► U12.11 (E in)  ── U12.10 ──[R67 220]──► J17.2
```

One loop per output, a shorted panel jack no longer disturbs the other socket, and the two `missing_unit` warnings clear.

### ✅ MAX7219 level shifting

A MAX7219 at 5 V has **V_IH = 0.7 × V+ = 3.5 V**, above the 3.3 V a Teensy can output. Driving it directly is out of spec — it often appears to work and then fails intermittently or over temperature.

✅ **`U33` (74AHCT125, quad, 5 V) is wired and verified against the netlist, 2026-09-18.** All six of the ERC errors this symbol used to raise are gone. As drawn:

| Teensy pin | Pad | `U33` in → out | Net | Reaches |
|---|---|---|---|---|
| 11 (MOSI) | 13 | 5 → 6 | `/MAX_DIN` | `J1.3` and `J16.3` — both chains in parallel |
| 13 (SCK) | 35 | 12 → 11 | `/MAX_CLK` | all eleven slots' pin 4 |
| 10 | 12 | 2 → 3 | `/MAX_LOAD` | `J1`–`J10` pin 17 (10 fin chips) |
| 9 | 11 | 9 → 8 | `/MAX_LOAD_STEP_SETTINGS` | `J16.17` (6 display chips) |

✅ Power unit on `/+5V` (pin 14) and GND (pin 7). They are active-low enables, and a floating one would leave its channel tri-stated and the corresponding chain dead, so all four are tied low — but **not all four to the same net:**

| `OE` pin | Net | |
|---|---|---|
| 1, 4, 10 | `GND` | ✅ |
| **13** (4`OE`) | `Net-(U2-GND-Pad34)` — a private two-node net shared only with Teensy GND pad 34 | ⚠️ |

⚠️ **`U33.13` reaches ground only through the Teensy.** Pad 34 *is* ground on a real Teensy 4.1, so the gate is enabled and the circuit works — but the board's `GND` net does not include either node. Two consequences in layout: the router will not absorb that pin into the ground pour, so 4`OE` gets a point-to-point trace whose return path runs through the Teensy's internal ground; and Teensy GND pad 34 is left off the board ground net, losing one of its return connections. **Fix:** place a `GND` power symbol on that wire. One symbol merges all three nodes and the trace disappears into the pour.

**Why the rail must be 5 V, not 3.3 V.** The translation works because the input threshold and the output swing are referenced differently: at V_CC = 5 V an HCT input reads high from 2.0 V (3.3 V clears it by 1.3 V) while the output swings to 5 V (clearing the MAX7219's 3.5 V by 1.5 V). At 3.3 V the output would swing only to 3.3 V — still under 3.5 V — and the design would also sit outside the 4.5–5.5 V window in which the 2.0 V threshold is specified at all. AHCT rather than plain HCT for the drive, which keeps the edges sharp into 16 chips and ~300 mm of bus trace.

⚠️ **Decoupling.** The root 5 V rail carries `C3` 10 µF, `C5` 100 nF, `C24` 100 µF and `C26` 100 nF — two 100 nF serving three chips (`U11`, `U12`, `U33`). Add a third so each gets its own within a few millimetres of its V_CC pin.

**One quad instead of the octal this doc previously specified.** The earlier argument for a 74HCT244 was per-branch buffering: fanning out *after* a single buffer puts all 16 `CLK` inputs on one output, and 16 CMOS inputs plus ~300 mm of bus-board trace plus the step-settings ribbon is roughly 250–350 pF. At **AHCT** drive (~±24 mA, roughly 4× HCT) that load gives ~8–10 ns edges rather than ~30 ns, which is comfortable at the 1–2 MHz this design clocks at. The '125 is the right call as long as the clock stays there; if the SPI rate is ever pushed toward the MAX7219's 10 MHz ceiling, split `CLK` across two channels and drop one of the `LOAD`s onto the second package.

**Clock at 1–2 MHz regardless.** There is no use for 10 MHz here: a full eight-digit refresh of all ten fins is 1280 bits, about 640 µs at 2 MHz, against a 125 ms step at 120 BPM.

⚠️ **`U12` is a `74HC14`, not the `74HCT14`.** It is powered at 5 V (`U12.14` on `+5V`) and driven at both inputs by the 3.3 V Teensy — `U12.1` from pin 8 and `U12.5` from pin 6. Plain HC has **V_IH = 0.7 × V_CC = 3.5 V**, so both are out of spec by the same margin as the MAX7219s. Swap the symbol to `74HCT14`: HCT's V_IH is 2.0 V, valid for V_CC 4.5–5.5 V, which is exactly this case. The rule for the whole module is **HCT wherever a line crosses the rail boundary, HC wherever it stays on one rail** — which is why the '165s can stay plain HC (they are 3.3 V in, 3.3 V out, never crossing).

*The shifters are easy to overlook because the NTS-1 module drives its MAX7219s from a 5 V Nano and needs none.*

### The 3.3 V rail — bus-supplied

Run the 165s at **3.3 V** (74HC works from 2–6 V) so their serial output is directly Teensy-safe with no shifter on the return path. Buttons pull to +3V3 against 4.7 kΩ pull-downs on this rail — see [Button wiring](#button-wiring).

✅ **Bus-supplied, and the two 3.3 V nets are deliberately separate — confirmed 2026-09-18.** There is no LDO on this board and there should not be one.

| Net | Source | Loads |
|---|---|---|
| `/+3V3` | **`J30.2`** — the external bus, which delivers 3.3 V | all 25 '165s, all 196 pull resistors, 7 decouplers, eleven slots' pin 15 |
| `/TEENSY_3V3` | Teensy pad 46 (its own regulator's output) | `R20` (1 kΩ, MIDI-IN pull-up) and `R24` (10 kΩ, RESET pull-up) — nothing else |

**Do not tie them together.** Pad 46 is an *output* — the Teensy 4.1's onboard LDO, good for ~250 mA of external load — and bonding it to a rail that already has a regulator puts two LDOs in parallel: the one with the higher setpoint sources everything and pushes current back into the other's output stage. You cannot power a Teensy 4.1 *through* that pin either.

The split as drawn is right for a second reason: `R20` and `R24` pull **Teensy inputs** high, so they belong on the Teensy's own rail. A pull-up referenced to a foreign rail is a pull-up whose idle level depends on another module's regulator.

Three things this rail needs at the system level rather than on this schematic:

- **Budget ~45 mA** on the bus 3.3 V for this module. 196 pull resistors at 4.7 kΩ draw 0.70 mA *each while closed*, but the 172 button pull-downs idle at zero and only conduct while pressed, while the 24 quadrature pull-ups idle at 0.70 mA each whenever a contact is closed — about half the time at rest. So ~8–17 mA of resistors plus ~25 chips × ~1 mA of '165 supply current: **~30 mA typical, ~45 mA normal peak**, and ~130 mA in the absurd case of all 160 grid buttons held at once.
- **Do not switch or fuse one rail without the other.** If the bus 3.3 V were absent while the Teensy was powered, the Teensy would drive `/165_CLK` and `/165_SH/LD` into unpowered inputs and current would flow through the '165 input clamps. Both rails come off the same bus, so they rise together — this is a note about not adding a per-rail switch later, not a present fault.
- ⚠️ **`J30.1` is unconnected.** A five-pin bus connector with 3.3 V, SCL, SDA and GND — pin 1 looks like a missing +5 V.

---

## USB Host Hub Board

Drives the internally mounted synths (K-2, PRO-800, one spare). The functional decisions are in [`16-channel-sequencer.md`](16-channel-sequencer.md#usb-midi-host--internal-synths) — internal only, no panel connector, VBUS from the Kosmo rail, identity bound to VID:PID rather than enumeration order. This section is the circuit.

**Staged — revised 2026-09-17.** Buy an off-the-shelf hub module first and prove the whole USB-MIDI path with it. Design the custom board only if that path turns out to need something the bought module cannot give.

This replaces an earlier decision that went straight to a custom board and recorded "off-the-shelf hub: rejected". That rejection leaned on one argument that does not survive scrutiny: *a split ground plane cannot be retrofitted, so isolation must be laid out now.* True of a board you fab — but with a bought hub the isolation retrofit is buying a second bought thing (inline full-speed USB isolators are finished products, ~£30–60, and one drops between the Teensy and the hub). The decide-now pressure was an argument about the custom board, and it should not have been applied to the buy-or-build choice.

What is genuinely lost by buying is **mechanical integration and long-term sourcing**, not function. Neither of those needs validating to find out whether this design works, and neither is knowable until the instrument is assembled.

### ✅✅ Bring-up result — the hub works, and the power-on order was the fault *(2026-12-27)*

**Status: Validated on hardware.** All three internal synths enumerate. Two of the three play.

#### The fault that stopped everything

The three synths were connected to the hub and nothing played. **The module itself was never at
fault.** Its 5-pin DIN output sent correct MIDI throughout, and was **audible on a test instrument**.

🔑 **The module stalled in its own start-up code whenever powered synths were present at boot.** It
printed no banner and answered no serial command, while the serial port still enumerated — because
the Teensy USB **device** stack starts before `setup()` runs. ⚠️⚠️ **A live COM port is therefore NOT
evidence that the sketch runs.** The reset button did not help, because a reset reran the same
start-up code into the same bus.

The three-condition table that located it:

| Hub cable on `J20` | Synths | Result |
|---|---|---|
| connected | on | Firmware stalls. No banner. |
| removed | on | Firmware runs. |
| **connected** | **off** | **Firmware runs.** |

Condition 3 cleared the hub, the hub cable and `J20` in one step. Only the synth power changed.

#### 🔑 The measurement — the synths back-feed the hub

**2.97 V, measured on the hub with the module fully disconnected.** The only sources were the three
synths, each on its own external supply. A self-powered device pushes voltage backwards into a hub,
and this hub takes its power from `J20` pad 1 through `F1`. So powered synths hold part of the
module 5 V rail up before the module starts.

🔑 2.97 V is close to 3.3 V less one diode drop, which fits leakage from a synth internal 3.3 V rail
through a protection diode onto its USB power pin. ⚠️ **That path is a reading of the number, not a
proven mechanism.** It predicts a small current, which is consistent with `F1` not blowing.

`F1` measured **5.1 V on the `J20` side, unloaded**, so it is **not open**. ⚠️ It is **not cleared**.
This rig has two recorded false clears of chip pin 19 from unloaded readings. Only a millivolt drop
across the part under load clears it.

#### 🔑🔑 The cause — `usbHost.begin()` has no timeout

Read it in the library, `USBHost_t36/ehci.cpp` line 107. On a Teensy 4.1 it holds two loops with no
time limit:

```c
while (1) { ... if (!(n & CCM_ANALOG_PLL_USB2_LOCK)) continue; ... }   // USB2 PLL lock
while (USBHS_USBCMD & USBHS_USBCMD_RST) { reset_count++; }            // EHCI reset
```

A bus or supply condition that upsets the host controller therefore stops the sketch for ever.

⚠️ **A retry of that call is unreachable.** A call that never returns never reaches a retry counter.

🔑 The same function holds `GPIO8_DR_SET = 1<<26`, which switches the Teensy's **own** USB host 5 V
output on pad 55, through its onboard current-limited switch. **This board leaves pad 55 unconnected**
and feeds the hub from `J20` pad 1 instead. ❓ Moving the hub 5 V wire to pad 55 would let the library
power the hub at exactly the right moment, with no path to the 40 A rail. Three things are
unverified: that switch's current limit, whether it tolerates the 2.97 V back-feed on its output, and
whether pad 55 is reachable on the assembled board. **Not adopted — the firmware fix made it
unnecessary.**

#### ✅ The fix — a deferred USB host start, firmware only

`setup()` no longer calls `usbHost.begin()`. The sketch prints its banner first, keeps the 5-pin DIN
output working, and starts the host from `loop()` at **2000 ms**, with a maximum of **5 attempts**,
retrying **only while no device has bound** *(the human's decision, 2026-12-27)*.

✅ **Validated on a cold power-on with the synths switched on FIRST** — the worst order, because the
rail sits pre-charged at 2.97 V before the module starts. All three synths bound on **attempt 1 of
5**. **No hardware change was needed.**

⚠️ The retry guards the `devices=0` fault only. It can never guard the stall.

⚠️ `USB_HOST_RETRY_MS` is **3000 ms and that value is mine, not the human's and not a document's**.
The gap must exceed one enumeration or a retry fires while a device is still binding. No enumeration
time has been measured. **If slots appear and then vanish, raise it.**

#### The three device identities

| VID:PID | Device | MIDI channel | USB output |
|---|---|---|---|
| `1397:121C` | K-2 | 1 | ❌ **freezes the module** |
| `1397:125F` | PRO 800 | 2 | ✅ **plays** |
| `26A0:0040` | Neutron | 3 | ✅ **plays** |

⚠️ A slot fills in **arrival order**, not by device. Bind identity to VID:PID, never to the slot.

#### ⚠️⚠️ The K-2 freezes the module, and the loop is in library code

`MIDIDeviceBase::write_packed()`, `USBHost_t36/midi.cpp` line 292:

```c
if (!txpipe) return;                     // an EMPTY slot is harmless
while (1) {
    ... if (tx1 < tx_max && ...) { ... return; }    // room in buffer 1
    ... if (tx2 < tx_max)        { ... return; }    // room in buffer 2
    // TODO: call yield() ??                        <- the library author's own comment
}
```

**When both transmit buffers fill, that loop spins for ever.** A device that does not service its USB
MIDI input never lets the host's output transfers complete, so the buffers never drain.

🔑🔑 **ONE NUMBER SEPARATES A GOOD DEVICE FROM A BAD ONE: `messages read` in `i`.** The PRO 800 reached
49 and the Neutron 1,786. **The K-2 stayed at 0 in every reading.** A device that talks back services
its endpoints, and so it also drains the host's output.

Evidence, each with the clock output off:

- **K-2 alone** — froze. ⚠️ It also made no sound, but the K-2 is a semi-modular MS-20 clone, so its
  silence is plausibly its own patch and envelope settings. **The silence is not evidence.**
- **PRO 800 alone** — six bars, no stall, **and it played**.
- **Neutron, with the PRO 800 still bound** — five bars, two devices together, no stall, **both played**.

⚠️⚠️ **FOUR READINGS WERE WRONG AND ARE WITHDRAWN.** The 24 PPQN clock flood to USB — notes alone froze
it at four notes a bar. The hub's split transactions. The `Transfer_t` pools. The device count. One
device plays and another freezes on the same hub, so none of the four survives.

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

#### ❓ Open — and this one matters for a finished instrument

A frozen `write_packed()` takes down the **whole** instrument: the panel, the DIN output and the
transport, recoverable only by the reset button. Our firmware cannot see it coming, because the block
happens inside the library before any of our code runs.

- ❓ **Whether to guard it in firmware.** It can be done, but not cleanly.
- ❓ **Whether the K-2 has a USB-versus-DIN mode setting** that would make its USB input work. Not
  checked against its manual.
- 🔑 **The recommended split, NOT yet adopted: PRO 800 and Neutron on USB, K-2 on the 5-pin DIN
  output.** The K-2 has a DIN MIDI IN, and the DIN path is proven audible. No hardware change and no
  firmware change.
- ❓ **Whether to remove `F1` and give the hub its own supply.** The back-feed is real and measured,
  and the doc's original rule — external hub supply, `J20` pad 1 unwired — is vindicated by it. The
  firmware fix makes it unnecessary for operation. ⚠️ **Removing `F1` alone CANNOT work**: the hub
  takes all its power from `J20` pad 1, so the hub would go dead. `F1` is a soldered Bourns
  **MF-RHT050**, not a clip-in part.
- ⚠️ **Untested: everything switched on together** on one feed, which is the shipped condition. The
  worst order passed, and simultaneous is gentler, but it has not been run.

---
### Stage 1 — buy a hub module

⚠️ **Buy one with an external 5 V input.** This is the criterion that matters, because it removes the VHST unknown entirely rather than answering it: connect **only D+, D− and GND** to the Teensy header, power the module externally, and leave VHST unconnected. That is the same architecture as the custom board below, so anything learned in stage 1 transfers.

#### ✅ Bought — Goobay GB-74456 *(2026-10-11)*

| | |
|---|---|
| Part | **Goobay GB-74456**, 4-port slim USB hub with captive USB-A cable — [av-connection.dk](https://www.av-connection.dk/?PNo=GB-74456) |
| Ports | 1× USB 3.2 Gen 1 (5 Gbit/s) + 3× USB 2.0 (480 Mbit/s) |
| Power | ✅ **External PSU, 5 V 4 A** *(stated by the human)* |
| Shell | Aluminium, consumer slim form factor |
| Hub IC | ❓ **not published** |

✅ **It meets the criterion above**, so the VHST unknown stays closed.

✅ **And it changes the power architecture: the hub does NOT feed from the Kosmo rail.** It runs from its
own brick. This **supersedes** the "5 V from the Kosmo rail through a 500 mA polyfuse" wiring stated above
and repeated below, and it is a real improvement — see
[the rail hazard](#-a-40-a-rail-reaching-usb-connectors).

❗❗ **VOID — SUPERSEDED BY THE AS-BUILT, 2026-12-16.** ❗ *Build rule that replaces the polyfuse: leave
`J20.1` unwired. The connection to the hub is **D−, D+ and GND only**. `J20.1` is on the 40 A `+5V` net,
so wiring it would reintroduce the exact hazard the external PSU removes, and the polyfuse would become
mandatory again.*

🔑🔑 **What is actually built, confirmed by the human and validated on the bench: the hub is
BUS-POWERED.** `J20` pad 1 **IS** wired. It carries the hub's upstream +5 V from the module's own
external **4 A** PSU, through a **500 mA fuse** — which is exactly the mitigation the bus-powered branch
of this document always required, so the as-built is a *different valid branch*, not a violation.

⚠️ **The 2026-10-11 premise was wrong.** The GB-74456 has **no brick of its own** — the photos in
`kosmo 16 channel sequencer/hardware/usb-splitter/` show one captive cable and **no DC input jack**. The
"external 5 V 4 A PSU" on record was the **module's** 4 A PSU, conflated with the hub's. Consequences:

- ✅ The **500 mA fuse is mandatory and it is fitted.** It is the whole mitigation. 500 mA is the ceiling
  for the hub **and** anything bus-powered across all four ports together.
- ✅ **The upstream VBUS detect problem is avoided, by luck of the as-built.** A self-powered USB device
  asserts its D+ pull-up only when it sees host power, and the hub is a device on its upstream side.
  🔑 **Had pad 1 been left open as the void rule demanded, the hub might never have enumerated.** This
  document applied the VBUS-detect rule to the downstream synths and never to the hub itself.
- ⚠️ **The rail reaching the USB sockets is the module's 4 A supply.** The 40 A figure belongs to Case 1.
- ✅ **VHST (pad 55) stays unconnected**, so nothing back-feeds the TPD3S014 on the Teensy. That part of
  the original reasoning is untouched and still correct.

✅✅ **Validated on hardware 2026-12-16:** a KeyStep Pro enumerated through the hub as
`VID:PID 1C75:0218` in slot 1 and streamed 3,870 MIDI messages. 🔑 **Enumeration is the test** — it is a
two-way control transfer on D+ and D−, so it proves the pair. ⚠️ **A powered device proves only the
+5 V wire**, because a hub feeds every port whether or not the data pair is connected at all.
🔑 The clock backlog read **1** with USB streaming and the monitor off, and **7** only while the serial
monitor printed — so `usbHost.Task()` did not disturb the clock loop. ⚠️ **One device, not three synths.**

⚠️ **Two of this project's own *avoid* criteria were accepted here, and neither has been bench-checked.**
It is a **USB 3.x** hub and a **consumer hub in a shell** — both in the avoid column of the table below.
A SuperSpeed hub presents a separate USB 2.0 hub to a USB 2.0 host, which the Teensy 4.1 is, so the 2.0
path should be the one that enumerates and the `Device_t`/`Pipe_t` budget should be unchanged — but
**that is reasoning, not a measurement**. ✅ **Measured 2026-12-16: it DOES enumerate.** Remaining open items:
❓ does it have per-port current limiting; ❓ how does an aluminium shell with a captive cable mount inside
the case. ⚠️ **The Class II and the "where does its mains come from" items are VOID — there is no brick.
The hub is bus-powered from the module 4 A PSU through a 500 mA fuse** *(as built, 2026-12-16)*. Tracked as
[OQ 39](16-channel-sequencer.md#raised-by-the-humans-2026-10-11-inputs).

**✅ This is what is drawn.** `J20` is a 4-pin header wired exactly to the stage-1 architecture:

| `J20` | Net | Teensy |
|---|---|---|
| 1 | `+5V` — ✅ **WIRED, as built 2026-12-16.** It feeds the bus-powered hub from the module 4 A PSU through a **500 mA fuse**. ⚠️ The *"leave unwired, the hub has its own PSU"* rule of 2026-10-11 is **VOID** | — |
| 2 | `Net-(J20-Pin_2)` | pad 56, `D−` |
| 3 | `Net-(J20-Pin_3)` | pad 57, `D+` |
| 4 | `GND` | pad 58, `GND` |

VHST (pad 55) is unconnected.

⚠️ **The polyfuse question — resolved differently on 2026-10-11, and the resolution is a build rule, not a part.** This paragraph previously read: *"the polyfuse is missing … `J20.1` ties straight to the same `+5V` net as all sixteen MAX7219s, which is the 40 A rail … one 500 mA polyfuse in series with `J20.1` closes all four."* That is still an accurate description of the schematic. But with an **externally-powered hub**, `J20.1` is **not used at all**, so:

- ✅ **No polyfuse is required** — the rail never reaches the hub or its USB connectors.
- ❗ **Instead, `J20.1` must be left unwired** (and ideally depopulated). This is cheaper than a polyfuse and strictly safer, but it is a **wiring discipline rather than a part**, which makes it easier to get wrong. Put it on the build checklist.
- ⚠️ **If a future hub is ever bus-powered or rail-fed, the 500 mA polyfuse becomes mandatory again** and all four cross-references below come back into force: [Stage 1](#stage-1--buy-a-hub-module) (here), [A 40 A rail reaching USB connectors](#-a-40-a-rail-reaching-usb-connectors), [Parts](#parts) and the [per-port limiting note](#-datasheet-items-to-settle-before-layout).

A bus-powered module would also have worked electrically, but it puts the hub's supply on VHST — and after the VUSB/VIN pads are cut, whether VHST is still live with no USB cable attached is [an open question](16-channel-sequencer.md#usb-host-wiring--internal-only). ✅ **The purchased hub is externally powered, so that question stays shut.**

⚠️ **Metering the module's 5 V pad is no longer the relevant check**, since its supply is a sealed brick and `J20.1` is unwired. What replaces it: confirm with a meter that **`J20.1` really is unwired** before first power-on, and that the hub's GND and the Teensy header GND are common.

| Buy | Avoid |
|---|---|
| **Bare 4-port module**, USB 2.0, with mounting holes and an external 5 V input | **USB 3.x** — two logical hubs in one package, no benefit at MIDI rates. ⚠️ **The hub actually bought is USB 3.2** — exception accepted 2026-10-11, now a bench check, see [Bought](#-bought--goobay-gb-74456-2026-10-11) |
| **FE1.1s** or **GL850G** — both thoroughly proven; **CH334F** fine and usually cheapest | **Combo hubs** with a built-in card reader or Ethernet — that peripheral is a real USB device and eats a `Device_t` and a `Pipe_t` for nothing |
| **Two of them, different listings** — a few pounds each, and enumeration behaviour on no-name boards varies | **USB-C / PD / "fast charge"** — charge negotiation logic near a 5 V rail you control |
| Vertically stacked or right-angle USB-A — routes far better inside a case than four sockets facing one way | Consumer hubs in a shell, unless nothing else is available — better silicon, but the PCB is not designed to be mounted. ⚠️ **The hub bought is a consumer unit in an aluminium shell** — exception accepted 2026-10-11; ❓ mounting unsolved |

All of these are single-TT high-speed parts, and `USBHost_t36` accepts `bDeviceProtocol` 0, 1 and 2 (`hub.cpp:57`), so any of them enumerates.

⚠️ **That guarantee does not extend to the hub actually bought**, whose IC is unpublished. `bDeviceProtocol` acceptance is why a USB 3.x hub's 2.0 side is *expected* to work, but it remains the **first thing to verify on the bench**.

**Also order:** PJRC's USB host cable for Teensy 4.1 — it mates with the 5-pin header and terminates in a USB-A female socket. Using it closes out [the header pin order item](#-verify-the-header-pin-order-before-committing-the-footprint) without a continuity check, because the adapter comes from the people who define the pin order. Then an A-to-A cable (or solder the module's upstream directly to the PJRC cable's conductors), and four short A-to-B cables — most hardware synths use USB-B.

**The two things to check the day it arrives**, both of which are risks no amount of PCB design would have removed:

1. **Does it enumerate reliably?** Hub plus all three synths, power-cycled ten times, watching for consistent `USBHub` detection and stable VID:PID binding.
2. **Does `myusb.Task()` disturb step timing?** All three synths streaming while the sequencer clocks. This is [the timing risk already flagged](16-channel-sequencer.md#usb-midi-host--internal-synths), and it is the single most important unknown in the whole USB plan.

### Stage 2 — the custom board, if it earns its place

Build this if stage 1 shows a real problem: unreliable enumeration on cheap silicon, hum that needs a designed-in barrier rather than a dongle, or simply that four loose cables and a zip-tied module are not acceptable in a finished instrument.

**If it is built, it stays its own small board.** A 4-port hub means a high-speed hub IC, a crystal and five 90 Ω differential pairs — precisely the class of thing the [fab sequencing warning](#board-inventory) says to keep off the ~300 mm master board. It does not need to be there either: the only thing the master board owes the hub is three wires. A ~40 × 50 mm 2-layer board costs a few pounds to re-fab if it is wrong.

Everything from here down describes that stage-2 board.

### Block design

```
   Teensy 4.1 host header            ISOLATION BARRIER              hub island
   (3 wires, VHST unused)          (split plane, 4 links)
        ┌──────────┐                        ┃
   55   │ VHST  ─── not connected           ┃
   56   │ D−    ────────────┐               ┃
   57   │ D+    ──────────┐ │               ┃
   58   │ GND   ────────┐ │ │               ┃
   59   │ GND           │ │ │               ┃
        └──────────┘    │ │ │               ┃
                        │ │ │      ┌────────╀────────┐
                        │ └─┼──────┤ D+  ADuM4160    ├── D+ ──┐
                        │   └──────┤ D−  (DNP)       ├── D− ──┤
                        └──────────┤ GND1      GND2  ├── GND ─┤
                                   └────────╀────────┘        │
                                            ┃            ┌────┴──────┐
   Kosmo 5 V ──── F ──┬─────────────────────╀────────────┤ upstream  │
                      │   ┌──────────┐      ┃            │           │
                      └───┤ B0505S   ├──────╀── iso 5 V ─┤ 4-port    │
                          │  (DNP)   │      ┃            │ hub IC    │
                          └──────────┘      ┃            │ + 12 MHz  │
                                            ┃            │ + 3V3 LDO │
                                            ┃            └─┬─┬─┬─┬───┘
                                            ┃              │ │ │ │
                                            ┃      per-port current limiters
                                            ┃              │ │ │ │
                                            ┃          4 × USB-A (internal)
```

### Parts

| Block | Part | Notes |
|---|---|---|
| Hub IC | **FE1.1s** (SSOP-28) | 4-port USB 2.0 HS, 12 MHz crystal, 3.3 V with internal 1.8 V core rail. ~£0.60, and it is the chip inside almost every cheap hub — proven, and **hand-solderable at 0.65 mm pitch**, which matters for a one-off |
| — alternative | **USB2514B** (QFN-36) | Better datasheet, per-port `PRTPWR`/`OCS` power control and overcurrent reporting, ~£3. Choose this if the board gets assembled rather than hand-built — QFN-36 at 0.5 mm pitch is not a hand job |
| — alternative | **CH334F** | Cheapest, but Chinese-primary documentation. Only if the other two are unobtainable |
| Port power | **4 × AP2553 / TPS2044 / MIC2026** | Current-limited switches, ~200–500 mA each. **Required — see the rail hazard below** |
| Isolator | **ADuM4160** (SOIC-16), DNP | Full speed, 12 Mbit — ample for MIDI |
| Isolated supply | **B0505S-2W** or similar, DNP | Powers the whole hub island when isolation is fitted |
| Sockets | 4 × USB-A, through-hole | Internal only, never reachable with the case closed |

### The isolation barrier — build it in, populate it later

Isolation is a **DNP option, and if this board is fabbed it is laid out for it from the start.** Within this board the barrier is a *split ground plane*, and a split plane is the one thing you cannot retrofit — the ICs are just footprints.

*This is a stage-2 argument only.* On the stage-1 bought module there is no plane to split and nothing to lay out, and the retrofit if hum appears is an inline full-speed USB isolator dongle upstream of the hub. So the split plane is a reason to lay this board out carefully **if** it gets built; it is not a reason to build it.

Two build configurations, four link positions:

| | Links `LK1`–`LK4` (D+, D−, GND, 5 V) | ADuM4160 | B0505S | Ground |
|---|---|---|---|---|
| **Bypassed** (build this first) | fitted, 0 Ω | not fitted | not fitted | one plane, fed from the Kosmo rail |
| **Isolated** (if hum appears) | removed | fitted | fitted | split — hub island floats |

⚠️ **This is the loop the isolation exists to break.** Each synth is mains-powered and earthed through its own inlet. Its audio ground also reaches the mixer. Connect its USB ground to the Teensy and there are now two paths from that synth's ground to earth — its own, and via the sequencer to the Kosmo chassis bolt. That loop sits next to a 40 A switching supply, and induced current in it appears as hum across the audio ground return. **MIDI DIN is opto-isolated specifically to avoid this; going to USB gives that up deliberately.**

The mitigating factor is real: everything is inside one case, so the loop area is small — much smaller than the external Pi/UMC1820 path that is the more likely cause of the hum already logged against this system. So build bypassed, and keep this as the known first thing to try.

⚠️ **Populating the isolator changes what the hub can be.** The ADuM4160 is a full-speed part, so a high-speed hub behind it falls back to 12 Mbit. That is fine for MIDI and only for MIDI — do not later hang a mass-storage device off this hub and expect useful throughput.

### ⚠️ A 40 A rail reaching USB connectors

✅ **Largely dissolved on 2026-10-11 — the hub has its own 5 V 4 A PSU.** The purchased
[Goobay GB-74456](#-bought--goobay-gb-74456-2026-10-11) is externally powered, so provided `J20.1` is left
unwired **the Kosmo rail does not reach the USB connectors at all**. This is a better outcome than the
mitigations below, because it removes the hazard instead of bounding it. ⚠️ **Everything below becomes
live again** if a bus-powered or rail-fed hub is ever substituted, or if `J20.1` is wired by mistake —
which is why it is kept rather than deleted.

⚠️ **What remains: 4 A, not 40 A.** Four unprotected USB-A sockets now sit behind a 4 A brick, against a
load the [power budget](#power-budget) puts at ~0.15 A typical. A pinched cable inside the case is still a
short, and **the brick's own internal protection is the whole of the mitigation** — ❓ this hub is not
known to have per-port current limiting. A large improvement, not an elimination.

In the *old* configuration — and in the stage-2 custom board if it is ever built — the hub's VBUS comes straight off the Kosmo 5 V bus, which is backed by a 40 A supply. A pinched cable or a bent USB-A shell inside the case is then a dead short with 40 A behind it, and a fuse alone lets a lot of energy through before it opens.

1. **Fit the per-port current-limited switches.** They are the actual protection, not the fuse. They also stop one bad synth cable from collapsing the rail that is driving 1,600 LED dies.
   - ⚠️ **On a stage-1 bought module you do not get these**, and that is the one substantive objection to buying. Answer it at the upstream feed instead: the **500 mA polyfuse** in the module's 5 V input bounds the whole island to a current the rail can survive and a cable can survive being shorted at. It is coarser than per-port limiting — one bad cable takes all four ports down rather than one — but it removes the 40 A hazard, which is the part that matters.
2. **Keep the upstream fuse as well**, sized for the hub island only — hub logic plus VBUS sensing, not device operating current. The synths are mains-powered and draw nothing here.
3. Populating the isolation option solves this for free as a side effect: a 2 W isolated converter physically cannot deliver a dangerous fault current.

### Routing

- **Five differential pairs**: one upstream (to the Teensy header), four downstream. Route all as **90 Ω pairs, matched length, on a continuous reference plane**, no stubs, no vias where avoidable.
- **The link cable to the Teensy is part of the pair.** Three conductors — D−, D+, GND — kept short and with D+/D− twisted together. USB full speed is tolerant, but the synths negotiate 12 Mbit and a sloppy pair gives intermittent enumeration failures that are miserable to diagnose later.
- **No ESD protection needed on the upstream pair.** Per the functional doc's reading of the official Teensy schematic, `U5` = TPD3S014 already clamps the host D+/D− on the Teensy itself.
- The downstream pairs go to internal sockets that are only touchable with the case open, so ESD there is a judgement call rather than a requirement.

### ⚠️ Verify the header pin order before committing the footprint

The project's symbol and footprint agree on the 5-pin host header:

| Pad | 55 | 56 | 57 | 58 | 59 |
|---|---|---|---|---|---|
| Net | VHST | D− | D+ | GND | GND |

2.54 mm pitch, pad 55 rectangular as the pin-1 marker. **But both were derived from the same schematic net order, which is not proof of physical order** — and PJRC's pinout card is a PDF that could not be read to confirm it.

**Buzz it out instead, it is conclusive in thirty seconds.** The two GNDs are adjacent and at one end: find the pad pair with continuity to a known GND pin and the whole order is fixed. What is left is only a D+/D− swap, which costs an enumeration failure and nothing else.

**Or sidestep it: use PJRC's own host cable.** In [stage 1](#stage-1--buy-a-hub-module) the adapter comes from the vendor who defines the pin order, so nothing needs verifying. This item only becomes live again if a stage-2 board is fabbed with its own header footprint — and by then the cable itself is a reference to buzz against.

*Risk here is low by construction — because VHST is not connected, a mis-order cannot put 5 V anywhere harmful. ✅ As of 2026-10-11 this is stronger still: with the hub on its own PSU and `J20.1` unwired, **no 5 V source is present on the host connection at all** — only D−, D+ and GND.*

### ⚠️ Datasheet items to settle before layout

Verify against the chosen hub IC's datasheet rather than from this doc:

1. ❓ **The bias/reference resistor** — most hub ICs need a precision resistor to an `RREF`/`TEST` pin to set internal current references. Value and tolerance from the datasheet.
2. ❓ **Crystal load capacitors and tolerance.** 12 MHz for FE1.1s, 24 MHz for USB2514B — the two are not interchangeable.
3. ❓ **The 1.8 V core rail** — FE1.1s regulates internally but the pin still needs its own decoupling, and it must not be fed externally.
4. ❓ **Downstream port count strapping.** Some hub ICs need unused ports explicitly disabled, or they report a port that never populates and slow enumeration down.
5. ❓ **Self-powered vs bus-powered descriptor strapping.** *(Stage-2 item only.)* A rail- or PSU-fed hub should describe itself as self-powered — a bus-powered descriptor advertises only 100 mA per port. Harmless here since the synths draw nothing, but get it right so it stays true if a bus-powered device is ever plugged in. ⚠️ **On the bought GB-74456 this is not settable**, and whatever it reports is what the firmware will see; worth reading off the descriptor during bring-up rather than assuming.

### Firmware resource budget

Non-obvious, and it fails silently. `MIDIDeviceBase::init()` contributes `Pipe_t` and `Transfer_t` to the host stack's pools but **not `Device_t`** — only `USBHub` does, `MAXPORTS = 7` of them (`USBHost_t36.h:616,652`). The base pool in `memory.cpp` is a single `Device_t`.

With the declaration set in the functional doc (1 × `USBHub`, 4 × `MIDIDevice_BigBuffer`):

| Pool | Available | Needed — hub + 3 synths |
|---|---|---|
| `Device_t` | 1 + 7 = **8** | 4 |
| `Pipe_t` | 1 + 2 + (4 × 3) = **15** | 11 — 4 control, 1 hub status, 6 bulk |
| `Transfer_t` | 4 + 4 + (4 × 7) = **36** | comfortable |

Comfortable, but the pools are sized by **what you declare**, and under-declaring does not raise an error — enumeration just stops partway. Two consequences:

- **Declare a second `USBHub` object** if a synth ever ends up behind a nested hub. Nothing about the hardware tells you this is needed.
- **Keep the spare 4th `MIDIDevice_BigBuffer`.** It costs ~4 KB of the Teensy's 1 MB.

`USBHost_t36` claims hubs with `bDeviceProtocol` 0, 1 or 2 (`hub.cpp:57`), so full-speed, HS single-TT and HS multi-TT hubs are all accepted — the FE1.1s and USB2514B both qualify.

⚠️ **Confirm each synth is class-compliant USB-MIDI** (Audio class, MIDIStreaming subclass) before relying on this. `MIDIDevice` claims at interface level, so a composite audio+MIDI device is fine, but a synth that needs a vendor driver will not work at all and no amount of hardware fixes it.

---

## Signal Chains

**Four chains on three buses** — the two MAX7219 chains share one, the 22 button-chain chips have another, and the quadrature chain stands alone:

| Chain | Devices | Bus | Signals (as drawn) |
|-------|---------|-----|--------------------|
| Row LEDs | 10 × MAX7219 | MAX7219 | `/MAX_DIN`, `/MAX_CLK` + `/MAX_LOAD` |
| Displays | 6 × MAX7219 | MAX7219 | `/MAX_DIN`, `/MAX_CLK` + `/MAX_LOAD_STEP_SETTINGS` |
| Buttons + encoder switches | **22 × 74HC165** (172 inputs, 22 bytes) | button | `/165_CLK`, `/165_SH/LD` + `/165_QH` |
| Quadrature | 3 × 74HC165 (24 inputs, 3 bytes) | quadrature | `/165_ENC_CLK`, `/165_ENC_SH/LD` + `/165_ENC_QH` |

Polling rates: quadrature at **5–10 kHz**, the button bus at **~200 Hz**, and that difference is the entire reason for the arrangement.

*172 inputs, not 176: `U10`'s top four bits are tied off. All 22 bytes are clocked regardless.*

⚠️ Earlier revisions of this doc counted **five** chains, treating `U9`/`U10` as a separate chain on the button bus with its own `SW_DATA` return. As drawn they are simply the first two chips of the button chain, so there is no fifth chain and no third '165 return pin.

### Why the switch chips join the button chain, and the quadrature chain stays alone

**MAX7219 chains are write-only**, so one buffered output fans out to both chains and `LOAD` decides which latches — **4 pins instead of 6**. Per the datasheet (p. 6), a MAX7219's shift register clocks *regardless of the state of LOAD*, so the unselected chain shifts the traffic through and discards it, latching nothing. (The MAX**7221** differs — there `CS` gates the clock. Confirm the part before the firmware leans on this.)

⚠️ **Shift-and-latch must therefore be atomic.** Never pulse a `LOAD` unless you have just shifted that chain's own full frame, or it latches whatever the other chain's traffic left behind. A true chip select would give you that protection in hardware; the '7219 does not. Also from p. 6: *"LOAD/CS must go high concurrently with or after the 16th rising clock edge, but before the next rising clock edge or data will be lost."*

**'165 chains are read-only**, and `Q_H` is a push-pull output with no tri-state — CLK INH does not release it — so tying two chains' outputs together is a bus conflict. **A private `DATA` pin per chain is mandatory, always.** That is the one rule that admits no trade-off. The way to avoid paying for it is not to have a second chain: cascade instead of parallel, which is what is drawn.

**`CLK` and `SH/LD` are broadcast, so sharing them is decided by polling rate alone.** Two chains polled together should share; two chains polled at different rates must not.

✅ **Buttons + switches are one chain.** Both are momentary contacts read at ~200 Hz in the same ISR, so there was never a reason to keep them separable — and cascading `U9`/`U10` into ROW10 costs **no** Teensy pin where a second chain would have cost one. One 176-clock loop, one return, one buffer. See [Reading the switch chips](#reading-the-switch-chips).

⚠️ The two halves are opposite polarity, though: the grid buttons are active high (pull-down), the quadrature lines active low (pull-up), and the 12 push switches active high like the buttons they share a chain with. See [Encoder part and wiring](#encoder-part-and-wiring--ec11).

⚠️ **Quadrature does not share, and this is the pin that must not be economised.** Putting it on the button bus would mean:

- Every encoder poll clocking all 22 button-chain chips as well — 176 edges at 10 kHz is **1.76 MHz of pointless switching** across the bus board and ten fin connectors, where 200 Hz would do.
- One ISR owning everything — quadrature every tick, buttons every 50th — or the two collide mid-shift. An independent bus lets the quadrature poll sit in a timer ISR and the button poll anywhere convenient, with no locking.
- Losing SPI1 full-duplex, and with it the one-command integrity check across 24 hand-verified signals.
- Neither group scopeable without the other during bring-up.
- Polarity: the quadrature lines are active low and everything on the button chain is active high, so one shared read would need two masks over one buffer.

Three pins for the quadrature bus is a trivial price at **16 of 42 used**.

*This supersedes an earlier arrangement in which all five step-settings '165s formed one chain on the quadrature bus, read with a 3-byte pass for encoders and an occasional 5-byte pass for switches. That worked, but it clocked the switches at 10 kHz to no purpose and it put 40 bits on the fast path where 24 would do.*

---

## Teensy Pin Assignment

Verified against the PJRC pinout card (`card11a_rev4`) and, as of 2026-09-18, against the schematic netlist. Two facts from the card shape this: **every digital pin is interrupt-capable**, so a clock or reset input is unconstrained in where it lands; and the **microSD uses dedicated SDIO**, costing no edge pin.

**This table is the netlist, read back through the symbol's pin functions** (pad *n* on `teensy:Teensy4.1` is not pin *n* — pad 5 is pin 3, and so on):

| Pin | Pad | Net as drawn | Peripheral | Notes |
|-----|-----|--------------|------------|-------|
| 1 | 3 | `/165_ENC_QH` | SPI1 MISO1 | 3.3 V, direct — no shifter. Occupies Serial1, hence MIDI on Serial2 |
| 2 | 4 | `/165_ENC_SH{slash}LD` | — | |
| 3 | 5 | `/165_QH` | — | 3.3 V, direct. The **only** '165 return from the 22-chip chain |
| 4 | 6 | `/165_CLK` | — | All 22 chips: `J1`–`J10` and `J16` pin 8 |
| 5 | 7 | `/165_SH{slash}LD` | — | Same 11 slots, pin 13 |
| 6 | 8 | `/CLOCK_IN` | — | ⚠️ **To be freed.** Drives `U12` C+D → `D18` → `J18`, but `J21`'s `D20` lands on the same net. The clock becomes a hardware pass-through and this pin is released |
| 7 | 9 | `/MIDI_IN_POST_OPTO` | Serial2 RX2 | Post-opto, from `U11.6` + `R20` |
| 8 | 10 | `/MIDI_OUT_PRE_BUF` | Serial2 TX2 | → `U12` A+B → both sockets. ⚠️ both driver legs share `U12.4` |
| 9 | 11 | `U33` 3A → `/MAX_LOAD_STEP_SETTINGS` | — | ✅ shifted to 5 V, then `J16.17` |
| 10 | 12 | `U33` 1A → `/MAX_LOAD` | — | ✅ shifted, then `J1`–`J10` pin 17 |
| 11 | 13 | `U33` 2A → `/MAX_DIN` | SPI MOSI | ✅ shifted, then `J1.3` **and** `J16.3` |
| 13 | 35 | `U33` 4A → `/MAX_CLK` | SPI SCK | ✅ shifted, then all eleven slots. ⚠️ onboard LED sits on this pin |
| 14 | 36 | `/RESET` | — | `D19` + `R24` 10 kΩ to `/TEENSY_3V3`. ⚠️ **diode backwards — cannot pull low** |
| **15** | 37 | `/CLOCK_IN` | — | ✅ **The clock interrupt, and the firmware uses it as of 2026-12-13.** Divided down from `U12.8` by `R70` 2K2 / `R71` 3K3; trigger RISING, `pinMode` `INPUT` and never `INPUT_PULLUP` |
| **16** | 38 | `/I2C_CLK{slash}RX` | **Wire1 SCL1 *or* Serial4 RX4** | The external bus pair → `J30.3`. ✅ Dual-purpose by design: I2C or UART is a firmware choice |
| **17** | 39 | `/I2C_DATA{slash}TX` | **Wire1 SDA1 *or* Serial4 TX4** | → `J30.4`. **This is the inter-case serial link** *(decided 2026-10-03)*. Both ends are 3.3 V Teensys, so the missing level shifter is correct, not a defect |
| ~~18~~ | 40 | *(unconnected)* | Wire SDA | ⚠️ **Corrected 2026-10-03.** Earlier revisions of this table put I2C here; the board as fabbed leaves pads 40/41 unconnected (`unconnected-(U2-18_A4_SDA-Pad40)`) |
| ~~19~~ | 41 | *(unconnected)* | Wire SCL | As above (`unconnected-(U2-19_A5_SCL-Pad41)`) |
| 27 | 19 | `/165_ENC_CLK` | SPI1 SCK1 | |
| — | 46 | `/TEENSY_3V3` | 3V3 out | Feeds `R20` and `R24` only — **not** the `+3V3` rail |
| — | 48 | `+5V` | VIN | |
| — | 56, 57 | `J20` D−, D+ | USB host | Pad 55 (host 5 V) unconnected — ✅ still correct, nothing back-feeds the TPD3S014. ⚠️ **But the hub is BUS-POWERED: `J20.1` IS wired** from the module 4 A PSU through a 500 mA fuse *(as built, validated 2026-12-16)* |

**16 GPIO of 42 drawn, and the count stays there**: pin 15 takes the clock interrupt as pin 6 is released by the pass-through. Notably free after that: **6** (freed; the spare `U12` gate F could diode-OR a Teensy-generated clock onto `J18` if that is ever wanted), **12** (SPI MISO — still the right home for a `MAX_DOUT` return), **18/19** (released when the bus pair moved to 16/17), **26** (`MOSI1`, was `QUAD_SER_IN`), **28** (was `SW_DATA`; the switch chips cascade instead). Both CAN ports (22/23, 30/31), Wire2 (24/25) and every analog pin remain untouched.

⚠️ **Wire1 (16/17) is no longer free** — *corrected 2026-10-03.* That pair **is** the external bus, and it is what carries the inter-case serial link. The dual net naming (`I2C_CLK/RX`, `I2C_DATA/TX`) is deliberate: pins 16/17 are Wire1 **and** Serial4, so the same two conductors serve either protocol with no board change. That is what made the serial decision a firmware change rather than a re-spin.

**Both CAN ports being free still matters.** If the serial link proves noisy over the inter-case run, CAN is the fallback that both ends can reach without a new board — see [`inter-case-interconnect.md`](inter-case-interconnect.md#c--can-isolated).

*Earlier revisions of this doc counted 19 pins and gave a whole subsection to "Why `SW_DATA` is pin 28". Both are obsolete: cascading `U9`/`U10` into the fin chain removed that pin, and `BTN_SER_IN` on 15 and `QUAD_SER_IN` on 26 were both dropped — 15 is now the clock input instead.*

**The quadrature chain is on SPI1**, and the 3-byte read works receive-only — `U8.DS` is tied to GND, so there is nothing to inject. That forgoes the full-duplex integrity check (`MOSI1` feeding `SER_IN` while `MISO1` reads `Q_H`, making "is the chain intact?" one `SPI1.transfer()`), which needed a connector pin the step-settings slot did not have. Pin 26 stays free if that is ever revisited.

**The button chain is bit-banged**, at 200 Hz over 176 bits — not rate-critical, and bit-banging sidesteps the edge race below. With a single return pin, SPI would now be *possible* here (unlike the two-return arrangement this doc previously described), but there is no reason to: 176 bits at 200 Hz is ~350 µs of a 5 ms period. **SPI2 is not available** in any case: it does not appear on the front-side pinout card, living instead on the bottom-side pads that the Teensy footprint deletes.

⚠️ **Clock the '165 chains at 2–5 MHz, not faster.** At 3.3 V, 74HC propagation delay stretches to ~30–40 ns, putting the safe ceiling near 10–15 MHz with no reason to approach it. `digitalWriteFast` will toggle far quicker than the chips can follow, so the bit-bang loop needs a deliberate delay rather than a maximally tight one. Chain length costs nothing — all chips clock simultaneously, so the constraint is one chip's `Q_H`→`SER` propagation, not twenty in series.

⚠️ **Verify SPI mode 0 against a '165 on the bench before trusting it.** A '165 shifts on the rising CLK edge and mode 0 samples on that same edge, so it depends on the master sampling before the slave's propagation delay. It is the normal way to do this and it works, but it is an edge race rather than a guarantee — and the other Kosmo modules bit-bang instead (`UI.h:97-101` samples, then clocks low-high). If it misbehaves, bit-bang both chains and nothing else in this table changes.

MAX7219 tops out at 10 MHz, but see [MAX7219 level shifting](#-max7219-level-shifting) — 1–2 MHz is the sensible operating point.

---

## Power Budget

Per MAX7219, only one DIG line is active at a time, so chip current ≈ (SEG lines lit) × I_SEG, continuously.

### 5 V rail — design to 5 A, expect ~2 A

✅ **Settled on 2026-09-18.** Every RSET in the schematic (`R17` on the fin, `R18` and `R25`–`R29` on the step-settings board) is **33 kΩ**, giving ~22.5 mA per SEG line. An earlier revision of this doc found them all at 20 kΩ (~30 mA), which put the worst case at 4.5 A; the change brought it back to ~3.5 A. See [Brightness](#brightness-and-why-it-is-still-one-chip-per-board).

| Load | Worst case | Realistic |
|---|---|---|
| Row LEDs — 10 × MAX7219 (8 SEG × 22.5 mA, all 160 white) | **~1.8 A** | ~0.68 A |
| Displays — 6 × MAX7219 (8 SEG × 22.5 mA, every digit `8`) | **~1.1 A** | ~0.60 A |
| Teensy 4.1 @ 600 MHz | ~0.10 A | ~0.10 A |
| Internal USB hub | ✅ **0 A from the Kosmo rail** *(2026-10-11)* — own 5 V 4 A PSU | **0 A** (was ~0.15 A) |
| 3.3 V rail — '165s and pull resistors *(separate bus rail, not the 5 V total)* | ~0.05 A | ~0.04 A |
| `U33` 74AHCT125, `U12`, MIDI OUT drivers, misc | ~0.05 A | ~0.03 A |
| **Total** | **~3.0 A** | **~1.45 A** |

✅ **Totals reduced 2026-10-11** — the internal USB hub's ~0.5 A allowance / ~0.15 A typical came off the Kosmo rail when the hub moved to its own 5 V 4 A PSU. Previously **~3.5 A / ~1.6 A**.

Worst case assumes every LED white and every digit at `8`, which the UI will never do — but the rail should not care. **Feed on 16 AWG** (18 AWG is the bare minimum for 5 A) and size the copper and connector returns to match. The Kosmo bus has 40 A available, so this module is ~11 % of it; the constraint is local wiring and fusing, not the supply. Use multiple GND pins in each fin connector.

✅ **These figures already reflect 33 kΩ RSETs**, fitted 2026-09-18 — all seven (`R17`, `R18`, `R25`–`R29`) verified at 33 K in the netlist. That is ~22.5 mA/SEG, **73 %** of the MAX7219's Wide SO package rating rather than the 97 % that 20 kΩ gave, and it took the worst case from ~4.5 A to ~3.5 A. The remaining lever is the intensity register in firmware, which scales duty cycle rather than peak — it reduces average current but not the worst-case peak a trace has to carry, so it does not help the copper.

**The 3.3 V row is bus-supplied, not local.** Confirmed 2026-09-18: the Kosmo bus delivers 3.3 V on `J30`, and that rail powers every '165 and the button pull resistors — so the ~45 mA is a load on the bus's 3.3 V supply, not on the 5 V total above. It is counted here only so the figure is a complete picture of what the module consumes. The Teensy's own 3V3 pad feeds a separate net (`/TEENSY_3V3`, ~1 mA of pull-ups) and is not tied to it. See [the 3.3 V rail](#the-33-v-rail--bus-supplied).

**The internal synths contribute nothing.** Per the functional doc, the K-2 and PRO-800 are mains-powered and draw no operating current from the host port — VBUS only has to be *present* so they assert their D+ pull-up. The USB line above is the hub IC itself, not 500 mA per device; the 0.5 A worst case is really the sum of the per-port current limiters, which is what a fault would draw rather than what operation does.

⚠️ **This is the one load whose fault current is not bounded by the load itself.** Everything else on the rail is LEDs and logic; the hub terminates in four connectors a hand can reach with the case open. See [the rail hazard](#-a-40-a-rail-reaching-usb-connectors). On a fabbed board the per-port limiters are what makes this row safe; **on a bought module the 500 mA polyfuse in its 5 V feed is** — coarser, but it is the part that removes the 40 A behind a shorted cable, and it must not be skipped.

### 3.3 V rail — a few tens of mA

| Load | Worst case | Realistic |
|---|---|---|
| 25 × 74HC165, static + switching | ~0.02 A | ~0.01 A |
| 160 button pull-ups (3.3 V / 4.7 kΩ = 0.70 mA per **pressed** button) | 0.11 A (all 160 held) | ~0.007 A (10 held) |
| 36 encoder pull-ups (~half the contacts closed at rest) | 0.025 A | 0.013 A |
| **Total** | **~0.16 A** | **~0.03 A** |

A 500 mA LDO is ample. Dissipation is (5 − 3.3) × 0.16 = **0.27 W** worst case — fine in SOT-223, and the reason the pull-ups can be 4.7 kΩ rather than 10 kΩ without a thermal argument.

### ⚠️ Inrush picks the fuse, not the 4 A figure

Sixteen MAX7219s at 10 µF + 100 nF each is ~160 µF, plus the Teensy's `C33` = 100 µF on VHST, plus hub bulk — call it **400–500 µF**. Connecting that to a 40 A bus with no series impedance is a large, brief, essentially unlimited spike.

⚠️ **The fins are being fitted with 33 µF, not 10 µF** (2026-12-19, and the substitution is approved). Sixteen chips at 33 µF is **~530 µF**, so the total goes to roughly **800–900 µF**. The slow-blow recommendation below already covers this, but the figure above is now a floor, not the number. See [33 µF substitutes for the 10 µF](#-33-µf-substitutes-for-the-10-µf--approved-and-fitted-2026-12-19).

**Use a slow-blow (T) fuse, ~5 A** — a fast-blow part sized for the steady-state load will nuisance-trip at power-on. Consider soft-start or an inrush limiter if the module is hot-plugged onto a live bus rather than powered up with the rest of the system.

### ⚠️ Open item #7 moves this by a factor of three

The figures above assume MAX7219. Switching the row LEDs to WS2812 pixels makes the worst case **160 × ~60 mA ≈ 9.6 A** at full white — a 10–12 A feed, or a firmware global brightness cap with a documented ceiling. The four 5 V pins in the fin connector cover ~240 mA per contact at that load, so the *connector* is sized for either outcome; the **feed wire and fuse are not**, and cannot be decided until #7 is.

---

## Open Items

**Read item 0 first.** The boards are ordered, so several items below changed character: a schematic edit that was free in September is a wire mod in October.

⚡ **NEXT AT THE BENCH (2026-12-05 → tomorrow): row 4's `U4` loads but never shifts.** Two candidates
left, both opens local to that chip, both settled by a continuity check at the legs with the power off
— **`U4` chip pin 2 (`CP`, `/165_CLK`)** against `U3` pin 2, and **`U4` chip pin 15 (`~CE`)** against
`U4` pin 8. Full evidence, the two-run `t` probe that localised it, and the post-repair validation order:
[`row4` buttons](#-row4-buttons--u4-loads-but-never-shifts-localised-to-two-pins-2026-12-05).
⚠️ While this fault stands it **masks rows 5–10 and the tail**, so no other button result on the rig
means anything — fix it before trusting any button test.

0. ⚠️ **Bring-up checklist for the arrived boards** *(new 2026-10-03; first two rows closed 2026-10-14)*. One row board is now populated and its LED matrix is [validated](#-row-board-bring-up--validated-2026-10-14). The rest is unpowered. In this order:

   | Check | Why it is first |
   |---|---|
   | **Every socketed chip is in its socket** | 🔑 Do this before you meter any net. An empty socket and a mis-wired net give the same symptom. `U11`, the MIDI IN 6N138, was missing and cost a whole diagnosis session — see [MIDI IN receives](#-midi-in-receives--and-the-fault-was-a-missing-chip-2026-12-09). |
   | ~~**`Conn_02x10` numbering — CCW vs odd/even** (item 9)~~ | ✅ **Closed 2026-10-14 — CCW is correct.** Was the only remaining single mistake that could destroy 25 chips. |
   | **MAX7219 footprint vs the chips in hand** (item 14) | ⚠️ Still open, but the question has changed: `U1` is fitted and working on a fabbed board, so this is no longer "can the chips be mounted" but "is the method repeatable for the other 15, and robust enough to gig". Record the method before deciding. |
   | **Fit one LED at `D7`** | Confirms pair 3 (`SEG_D`) and so the whole pair→bit map beyond the three pairs the bring-up exercised. One part, and it closes the matrix. |
   | **LED reel polarity** (item 10) | Common anode vs cathode is visually identical; 160 wrong parts light nothing. One diode test per reel. |
   | **Which header carries the link** — `J30`'s pair or wire-modded `J33` | Decides the cable. See [the ground-only headers](#-the-serial-bus-and-can-bus-headers-are-ground-only). |
   | **Outstanding schematic fixes 6c, 6d, 6f** | Shared `U12.4` MIDI driver leg, the missing 100 nF on `/RESET`, the third 5 V bypass. All were open when the boards were ordered, so all are now rework rather than edits. 6a (`PWR_FLAG`) and 6b (`U33.13` GND symbol) are ERC hygiene and do not affect copper. |
   | **Teensy VUSB/VIN pads cut** | A knife job on the module, not the board. Without it a PC's USB 5 V meets a 40 A rail. |
   | **`F1` fitted and rated** (item 6e) | 500 mA PPTC. It is the whole of the 40 A-to-USB mitigation. |

   Then the two measurements that were always going to need hardware: **the '165 chain shifting at all**, and **whether `myusb.Task()` disturbs step timing** (item 11).

1. **Fin end restraint** — L-brackets at the fin ends or a front comb, decided with the case. Mid-span restraint is no longer open: the master+bus board provides it at x ≈ 200 mm.
2. **Lobe outline and the depth stack** — measure the EC11's body-plus-bushing height, which sets how far the step-settings board sits behind the panel (~12–13 mm expected). That figure decides two things at once: how badly the 15 display windows are recessed, and whether the gap left for the lobe is ~12–17 mm rather than the ~20 mm assumed. A socketed Teensy is ~10 mm of it. The step-settings board's *rear* face is only pin tails, since encoders and displays both face forward, so the constraint is the standoff, not clearance.
3. **Fin connector mating method** — the *part* is settled (2×10, right-angle female on the fin, straight male on the bus board, ordered), but whether all ten mate in one motion is not. 200 contacts is ~125–250 N; if that proves unmanageable, short ribbon jumpers per fin are the fallback. Direct mating is the reason to merge master and bus; jumpers would give some of the interface cost back. ⚠️ **This is coupled to the connector pinout:** the case for treating the grounds as spare capacity rests on the ~10 mm board-to-board path. Fall back to ribbon jumpers and the interleaved grounds regain their original purpose, so keep them interleaved as drawn rather than reallocating them.
4. **Bent-lead run length** — settle the exact fin offset above the LED centreline (4–6 mm) against a physical LED and a scrap of panel before committing the fin outline. One measurement, and it fixes the fin's Y position for all ten boards.
5. **Encoder step size and coarse/fine** — the part is settled (EC11, `COUNTS_PER_DETENT = 4`), pending the ten-click confirmation. What is still open is the UI: 20 counts/rev means 6.4 turns to sweep a 0–127 parameter, so either velocity scaling or push-and-turn coarse is needed. A functional-doc decision, not a schematic one.
6. **Schematic fixes before layout** *(rewritten 2026-09-18 against the netlist — everything the earlier version of this item asked for is now done)*. ✅ Closed: the one-net-per-hop chain links (verified — no pin on two nets anywhere), the `MAX_LOAD` / `MAX_LOAD_STEP_SETTINGS` split, the '165 return naming, the common-anode SEG/DIG swap, `PWR_FLAG`s, the stray `165_INH` label, the duplicate `J2`, the `4_digit` symbol's missing `en4`, and the sheet joining. **ERC is now 12 violations (6 errors, 6 warnings), all on the root sheet; both child sheets are clean.** What remains, in the order it should be fixed:

   | # | Fix | Why it is here |
   |---|---|---|
   ✅ **Closed 2026-09-18**, all verified against netlist exports rather than inspection:

   | Was | Now |
   |---|---|
   | `U33` unwired | Fully wired at 5 V, four channels, all `OE` tied low — cleared six ERC errors |
   | MIDI OUT had no current-limiting | 220 Ω (`R30`, `R67`) fitted in all four legs |
   | `U10.D4`–`D7` on `+3V3` | Tied to GND; no firmware read mask needed |
   | 3.3 V rail assumed a missing LDO | Confirmed an intentional bus supply, `/TEENSY_3V3` deliberately separate |
   | **Clock shared a net with a Teensy output** | **Pass-through built as specified** — `J21.2` → `D20` → `R68` 1K / `R69` 100K → `U12.5` (C) → `U12.6`→`U12.9` (D) → `U12.8` = `/CLOCK_IN_5V` → `D18` → `J18.2`, with `R70` 2K2 / `R71` 3K3 dividing to `/CLOCK_IN` → pad 37 = **pin 15**. Pin 6 released |
   | `U12` valued `74HC14` | `74HCT14` |
   | `D19` blocked the reset button | `D19` deleted; `/RESET` = `J19.2` + `R24` 10K to `/TEENSY_3V3` + pad 36 (pin 14), `J19.1` to GND |
   | No fuse anywhere | `F1` fitted between `/+5V` and `J20.1` |
   | `J14.9` / `J16.9` floating | Both on GND |
   | `J30.1` unconnected | On GND |
   | Seven RSETs at 20 kΩ (97 % of package rating) | All seven at **33 kΩ** — 73 % of rating, worst case 4.5 A → 3.5 A |
   | `MAX_DOUT` undecided | Declined; `J10.18` / `J16.18` left unconnected, consistent with using dividers rather than an LVC125 |

   What remains:

   | # | Fix | Why it is here |
   |---|---|---|
   | a | ⚠️ **Place four `PWR_FLAG` symbols** — on `GND`, `/+5V` (root sheet), and `+5V`, `+3V3` (either sub-sheet; both are global power nets shared by the two sub-boards). | **The one live ERC error.** No `PWR_FLAG` is placed anywhere — the hits in the `.kicad_sch` files are cached `lib_symbols` definitions, not instances — and no rail carries a power-output pin: `GND` has 19 power inputs and no driver, `+5V` and `+3V3` seven each, `/+5V` three. The board has no regulator; every rail arrives from the Kosmo bus through Passive connector pins, and `U2.48` (VIN) is itself a power *input*. There is nothing ERC can recognise as a source, which is exactly what `PWR_FLAG` exists to assert. |
   | b | ⚠️ **Put a `GND` symbol on the `U33.13` wire.** | 4`OE` sits on `Net-(U2-GND-Pad34)` with Teensy GND pad 34 — grounded through the Teensy, not on the board's `GND` net. See [MAX7219 level shifting](#-max7219-level-shifting). One symbol merges all three nodes. |
   | c | ⚠️ **Split the MIDI OUT driver legs across two gates** — keep `U12.4` (B) → `R30` → `J31`, and move `R67` → `J17` to gate E (`U12.2` → `U12.11`, out on `U12.10`). | Unchanged: `Net-(R30-Pad1)` still has both `R30.1` and `R67.1` on `U12.4`, ~15 mA out of one pin against a 4 mA V_OL test condition. A fault on one socket also pulls the other. Gates E and F are free, so it costs no parts. |
   | d | ⚠️ **Add the 100 nF from `/RESET` to GND.** | `R24` is fitted but the cap is not — `/RESET` has only `J19.2`, `R24.1` and pad 36 on it. A 10 K pull-up alone leaves a long, high-impedance panel trace on a reset input. |
   | e | **Give `F1` a rating.** The value field reads `Polyfuse`. | 500 mA PPTC (Littelfuse 1812L050, Bourns MF-MSMF050). A generic value buys nothing at the BOM stage, and this is the part that removes the 40 A rail from behind a shorted USB cable. |
   | f | **Add a third 100 nF to the root 5 V rail.** `C5` and `C26` are the only two, serving `U11`, `U12` and `U33`; `C3` 10 µF and `C24` 100 µF are bulk. | One bypass per chip, within a few mm of its V_CC pin. |
   | g | *Layout note:* **tie Teensy GND pads 52, 59 and 64 to the ground pour.** | Left unconnected. Not an ERC error and not wrong, but with 16 MAX7219s switching, spare ground pads are cheap return-path improvement. Pads 15 / 51 (3V3) and 55 (5V) are correctly unconnected — the bus supplies 3.3 V. |

   The remaining ERC **warnings** are `missing_unit` / `missing_input_pin` on unused gates: `U33` units B, C, D and `U12` units E, F. Item (c) places `U12` E. Place the rest with inputs tied to GND rather than leaving them unplaced — a real '125 or '14 in the socket has those inputs floating, which is a genuine if minor fault, and it clears the warnings at the same time.
7. **RGB drive method** — the matrix design above assumes MAX7219 (7 dithered colours per LED). Settle MAX7219 vs addressable WS2812 pixels *before* schematics; see the colour-mixing section under Row Boards. **The common-anode finding does not bear on this** — WS2812 pixels are driven data-serially and have no matrix polarity at all, so switching to them discards the whole 8 SEG × 6 DIG arrangement either way.
8. **RGB part V_f, against the DIG trace drop** — confirm blue/green forward voltage on the chosen LED before finalising RSET, and treat it together with the DIG run width from [DIG/SEG routing](#-digseg-routing-changes-with-the-current-direction). These are now one question, not two: reversing to common anode put up to **240 mA** (at the 20 kΩ RSET as drawn) on the full-length DIG runs, and that drop subtracts directly from the blue headroom. Both numbers are needed before either can be settled. ⚠️ Getting it wrong shows up as blue brightness that varies with how many LEDs are lit, which reads as a firmware fault. **Coupled to item 6j** — dropping to 33 kΩ gives back a third of the drop and most of the package margin at once.
9. ✅ **Connector numbering — CLOSED on the bench, 2026-10-14.** The designator half was already closed (`J1 ROW1` … `J10 ROW10`, `J16 STEP-SETTINGS`), and the integrity-return half is answered by what is drawn: **neither** is fitted (`U8.DS` → GND, `J16.18` unconnected).
   - ✅ **`Conn_02x10_Counter_Clockwise` is correct, confirmed against a populated board.** `J15` on the first row board matches the [CCW pinout as tabulated](#connector-pinout--fin-20-pin-210): `MAX_DIN`/`CLK`/`LOAD` were wired from those positions and the chip responded. The odd/even failure mode — **+3.3 V landing adjacent to +5 V**, which would have destroyed all 25 '165s and propagated out of the module through `J30.2` — **does not exist on these boards.** This was the last remaining way to destroy 25 chips with one assembly mistake. See [Row board bring-up](#-row-board-bring-up--validated-2026-10-14) and [Numbering](#-numbering--verify-before-layout).
   - ❓ **Still worth one measurement:** this was confirmed functionally, by wiring three signals and getting a working matrix, not by beeping out all twenty positions. If the ground pads ever need confirming, under CCW all six grounds sit in **one row**; under odd/even they alternate across both.
   - *The pin-18 trade is moot, but the display chain's return is still free to add if wanted — see item 6k.*
10. **LED reel polarity check** — common anode and common cathode are visually identical, so diode-test each reel on arrival (long leg to 3V3 through ~150 Ω) and record the part number on the build sheet. A common-cathode batch mixed into 160 positions lights nothing and is miserable to diagnose. See [Population](#population).
11. **USB host — buy a module and answer the two real questions** *(revised 2026-09-17; was "design the hub board")*. Order a bare 4-port USB 2.0 module **with an external 5 V input**, FE1.1s or GL850G, two of them from different listings, plus PJRC's Teensy 4.1 host cable. Then answer the only two things that actually gate this design, neither of which a custom PCB would have settled: **(a)** does hub + three synths enumerate reliably across ten power cycles with stable VID:PID binding, and **(b)** does `myusb.Task()` disturb step timing with all three streaming. ⚠️ **Meter the module's external 5 V pad against its upstream VBUS pin before wiring** — if they are bridged, VHST must stay unconnected or the Kosmo rail back-feeds the Teensy's power switch. Fit a **500 mA polyfuse** in the 5 V feed; it is the whole of the [40 A hazard](#-a-40-a-rail-reaching-usb-connectors) mitigation on a bought module. See [Stage 1](#stage-1--buy-a-hub-module).
12. **Whether the custom hub board is needed at all** — deferred until item 11 reports. Build it only for a demonstrated reason: unreliable enumeration, hum that needs a designed-in barrier rather than a dongle, or mechanical unacceptability of a zip-tied module and four loose cables. If it does get built, three things are still open: **(a)** hub IC — FE1.1s if hand-built, USB2514B if assembled, a build-method question rather than an electrical one; **(b)** the five [datasheet items](#-datasheet-items-to-settle-before-layout), none of which can be taken from this doc; **(c)** the header footprint order, which the PJRC cable makes moot until a board with its own header exists.
13. **Hum, if it survives the external Pi/UMC1820 path** — ⚠️ three mains-earthed synths tied to the Kosmo chassis through their USB grounds is exactly the loop that opto-isolated MIDI DIN exists to prevent, so USB host is a live suspect the moment it is fitted. **On a bought module the fix is an inline full-speed USB isolator dongle** upstream of the hub, ~£30–60, no board work. That retrofit path is why isolation no longer forces the custom board — see [the isolation barrier](#the-isolation-barrier--build-it-in-populate-it-later). Note the loop area here is small (one case) compared with the external audio path, so clear that first.

14. ⚠️ **MAX7219 footprint — the fabbed boards take a package nobody sells** *(found 2026-10-13)*. All seven MAX7219 footprint instances — `U1` on the fin, `U5` and `U28`–`U32` on step-settings, so **16 chips** once the fin is built ten times — carry `Package_DIP:SMDIP-24_W15.24mm`; the chips in hand are Wide SO and want **`Package_SO:SOP-24_7.5x15.4mm_P1.27mm`**, the footprint the NTS-1 module is built with. Neither the SO part nor the narrow-DIP alternative lands on those pads — full geometry in [Footprint](#-footprint--the-ordered-boards-do-not-match-the-chips-in-hand). ❓ **Two ways out, and it is a human decision, not a correction:** hand-wire 16 × 24 legs on the delivered boards, or fix the footprint and respin the row and step-settings boards — all ten fins share one row-board artwork, so that is two panels, not eleven. ⚠️ The schematic side is one property per symbol, but the PCB side is **not** free: the SO land pattern is half the length and half the pitch, so every SEG stub and DIG run escaping the chip has to be re-routed. Do the swap in KiCad (edit the symbol's `Footprint`, then *Update PCB from Schematic*), never by text-editing the board file.

   ⚠️ **But `U1` is now fitted on a fabbed row board and drives all 48 dies correctly** *(2026-10-14)* — see [Row board bring-up](#-row-board-bring-up--validated-2026-10-14). The geometry above says that should not be possible, so the geometry is not the whole story. ❓ **Record how it was mounted** — that is now the deciding input for this item, and it is the most valuable fact missing from this document. One working chip changes the question from "hand-wire or respin" to "is that method repeatable 15 more times, and are the joints robust enough for a gigging instrument". Note the fin carries one chip and the step-settings board six, so the *per-board* effort differs by 6×.

   ⚠️ **Three fins in, the robustness half of that question has an answer, and it is not encouraging** *(2026-10-21)*. Of the four faults found on this rig, **at least two are certainly hand-wired `U1` legs** — `row9` pin 19 `V+`, and `row8`’s `SEG_A`, which **broke off the chip entirely** and was repaired by soldering to the remaining stub. A third (`row9` pin 6) is a solder fault whose leg-vs-board side was never recorded, and the fourth was an LED pad bridge, not the chip. So the chip-leg rate is **2 to 3 faults across 3 hand-mounted chips**, one of them now a stub joint carrying less copper than a wetted leg. **That is a rate, not bad luck**, and it projects roughly one leg fault per remaining fin plus 6 chips’ worth on step-settings. ❓ **This is the input the item was waiting for; the decision is still the human’s** — it is now a straight trade between ~7 more hand-wiring sessions with a fault each and one two-panel respin to the correct `SOP-24_7.5x15.4mm_P1.27mm` land pattern. See [`row8` validated](#-row8-validated--three-fins-on-one-chain-2026-10-21).

   ✅ **Version control — `hardware/` IS tracked** *(corrected 2026-10-14; an earlier revision of this item said it was not)*. The module root `kosmo 16 channel sequencer/` is its own git repo — remote `tobydiamonds/kosmo-16-channel-midi-sequencer`, branch `master` — and it tracks `hardware/`, `tests/` and `firmware/`. Its own `.gitignore` excludes the regenerable bulk: `.history/`, `*-backups/`, `*.kicad_prl`, `fp-info-cache`, and fabrication output (`*.gbr`, `*.drl`, `*.zip`). **Commit before starting a respin rather than taking a manual copy.** ⚠️ The workspace `.gitignore` lists this path under "Sub-module git repos (managed independently)" — that is a nested-repo marker, not an exclusion; do not remove it to "start tracking" the folder.

*LED sourcing is resolved: standard radial RGB parts throughout, one part number, **common anode** (confirmed on the bench), leads bent by hand. No right-angle or otherwise specialised LEDs are required.*

---

## The green plane and the LOAD pin — the slot 3 step row *(2026-12-08)*

**Status: In progress.** The cause is a candidate list. Nobody has metered the pads.

### What the operator saw

The firmware played at 120 BPM. One channel was selected, with 16 steps in the loop. The
playhead was red. When the playhead reached step 3, every odd LED in the first step row
changed from white to red. The row returned to normal at step 4. The operator reported it on
alternate passes.

The first step row is `_ledFb[2]`, which is the fin in **slot 3**.

### ⚠️⚠️ The colour theory was WRONG — read this before you repeat it

The playhead colour sets which colour planes the firmware writes. White is red plus green
plus blue, so a playhead that keeps a plane on never writes that plane. Three builds ran:

| Playhead | Planes the firmware writes | First result | Final result |
|---|---|---|---|
| Red | green + blue | fault | fault |
| Blue | red + green | fault | fault |
| Green | red + blue | **looked clean** | ⚠️ **fault, after a longer watch** |

🔑🔑 **All three colours fail. The colour is not the trigger.** The green build looked clean
because the watch was too short.

⚠️ **This repeats a documented error of this rig twice over.** A first-seconds snapshot is
not a pass, and the old 60-second standard is too short. **Watch for 10 minutes or more
before you call any LED test a pass.** The green build produced a confident 🔑 finding that
was false, and it was almost committed to these docs.

### What the result does exclude

- ✅ **The LED current is not the trigger.** The fault was identical at every intensity
  value, from `0x01` upward.
- ✅ **A second lit step row stays clean.** That row carries the same all-white load, on the
  same shared `CLK` and `LOAD` bus. So neither the load nor the shared bus is the trigger.
- ✅ **The shift path on the slot 3 board is good.** Data for slots 4 to 10 travels *through*
  slot 3's shift register, and those rows are correct. Only slot 3's own latch takes a wrong
  value.
- 🔑 **This makes a starved `V+` less likely than usual on this rig.** A chip below its
  supply headroom corrupts what it shifts onward as well. This one does not. ⚠️ It is not
  excluded. Only a millivolt reading at the leg under load excludes pin 19.

### The pad positions, read from the PCB

Source: `hardware/kosmo-16-channel-sequencer-row-board/kosmo-16-channel-sequencer-row-board.kicad_pcb`,
footprint `U1`. ⚠️ Read pad to net from this file, never from a pin table.

| Chip pad | Net |
|---|---|
| 10 | `/DIG_5` |
| **11** | **`/DIG_1`** |
| **12** | **`/MAX_LOAD`** |
| **13** | **`/MAX_CLK`** |
| 14 | `/SEG_A` |

🔑🔑 **`/MAX_LOAD` on pad 12 sits between `/DIG_1` on pad 11 and `/MAX_CLK` on pad 13.**
`/MAX_LOAD` is the pulse that tells the chip when to copy its shift register into a display
register. A bridge or a leakage path from pad 12 to either neighbour disturbs that pulse. The
chip then copies a word that belongs to a fin further down the chain. Those fins were dark
and held `0x00`, which is the pattern the operator saw.

🔑 Leakage to pad 13 (`/MAX_CLK`) explains an intermittent fault with no colour preference,
because the clock pulses in every frame. ❓ This is an inference from the pad positions and
the symptom shape. **It is not measured.**

### Next steps, in order

1. ⚠️ **A slot swap is not possible. The fins are soldered to the front panel.** Metering is
   the only method left for this fault.
2. Switch the power off. Meter for continuity between `U1` pad 11 and `U1` pad 12 on the slot
   3 board.
3. Switch the power off. Meter for continuity between `U1` pad 12 and `U1` pad 13 on the same
   board.
4. Inspect pads 11, 12 and 13 under magnification for a solder bridge.
5. ⚠️ A repair at pin 12 is already on this rig's record. The 2026-11-10 work sent a repair to
   pin 12 when pin 19 was bad. A leftover bridge from that work is a candidate.
6. ⚠️ `BOARD_NAME` labels positions, not boards. Confirm which physical board sits in slot 3,
   and write it down.
7. ❓ Also unverified on this fin: the 10 microfarad and 100 nanofarad decoupling at pin 19.
8. ✅ Validate any work on this board with `e` and then `a` on that fin, for 10 minutes or
   more. `e` clears all eight `SEG` lines and all six `DIG` lines. "It lights" under `o` hides
   a fault.

### A second, separate fault on slot 1

⚠️ The channel select row shows **green** where the firmware asks for **yellow**. Yellow is
red plus green, so the **red plane does not light** on that row. The select row is
`_ledFb[0]`, which is the fin in **slot 1**. `SendToMaxChainPerChip()` sends index 9 first
and index 0 last, so index 0 lands in the first slot.

Red works on the step row, so red is not broken everywhere.

**The test, not yet run:** press each of the 16 select buttons one at a time. Write down
which light yellow and which light green.

| Select button | LED | Red comes from |
|---|---|---|
| 1st, 3rd, 5th and so on | D16, D14, D12 and so on | `DIG_5` |
| 2nd, 4th, 6th and so on | D15, D13, D11 and so on | `DIG_2` |

- Every other one is green — one dead `DIG` line on that fin.
- All 16 are green — both red lines are out on that fin.
- Only one is green — one LED's red die, or one joint.
