## Context

See `proposal.md` — Why. The constraints that actually shape this design:

- **Memory is the binding hardware constraint.** The largest studied pack reserves 29.1 MiB of bulk storage. Only a Daisy-Seed-class board with 64 MB SDRAM clears it with margin; a Teensy 4.1 tops out at 16 MB of PSRAM and cannot run the equivalent of XT-88.
- **No CV, but MIDI and 5 V gates are available.** The rack has a 5-channel drum sequencer emitting 5 V gates and a 16-channel MIDI sequencer emitting note on/off. MIDI is a richer modulation path than the 12 CV inputs it replaces, since it also carries velocity, pitch, tempo and program selection.
- **Panel area is roughly 2.4× Bohm's.** 400 × 200 mm against Bohm's 91 × 129 mm. The interaction design can therefore be flat where Bohm's was necessarily nested.
- **The teardown supplies hard numbers**, not guesses: node grammar, three-arena model, 16-sample blocks, 1024-sample wavetable frames, 3-float control records, and the math of seven scalar kernels plus the state-variable filter. Those are inputs to this design, documented in `docs/teardown/`.

## Goals / Non-Goals

**Goals:**

- Engines are data. Adding a sound means adding a file, never reflashing.
- No menu diving for any parameter that exists on every engine.
- A pack is independently verifiable by host tooling, without the firmware.
- A patch can be auditioned on a PC before any hardware exists.
- Build and debug in stages — the panel should not be a single all-or-nothing bring-up.

**Non-Goals:**

- Bit-exact or perceptual parity with Bohm. We are not cloning its sounds; see `proposal.md` — Impact.
- Running Ohmforce's `.oiff` packs. The container is deliberately incompatible.
- Polyphony. One voice plus the Groove layer, as Bohm does.
- Battery-backed real-time clock, USB, or networking.

## Decisions

### Daisy Seed rather than a custom STM32H7 board

The teardown shows Bohm uses a bare-metal H7 with external SDRAM, QSPI flash, SDMMC and a stereo codec. Daisy Seed is that same arrangement as a module, with 64 MB SDRAM already routed — the one part of the board that is genuinely hard to lay out and the one we cannot do without.

*Alternatives:* a custom H7 board gives control of the codec (Bohm's manual claims Burr-Brown converters, and Daisy Seed's is an AK4556) and of the ADC front end. Rejected for v1 as a large hardware risk for a quality difference that is inaudible against the rest of the signal chain. If the converters later prove limiting, an external codec on an unused SAI is an incremental change, not a redesign.

*Consequence:* we inherit Daisy Seed's pin count, which is the tightest budget in this design (see Risks).
#### ⚠️ Note (2026-11-07): a Pi + Nano may be a feasible alternative — not costed, not decided

**Daisy Seed has been out of stock for some time.** The nearest in-stock substitute is a bare
STM32H743 board (WeAct and similar), but none of them carry SDRAM — and SDRAM is the one part
this design says we cannot do without, needing a length-matched 4-layer layout. So "wait for
stock" and "substitute a cheaper H7" are both weaker than they look.

**A Raspberry Pi plus an Arduino Nano looks viable, reusing hardware already in Case 1.** The
sampler Pi's UMC1820 has 8 analog outs and the sampler uses 5, so the spare pairs would cover
both `TAPS OUT` as real audio and the Performer's stereo input at no hardware cost — the one
thing this design could not otherwise place. The Nano's A0–A7 (eight analog pins, where an Uno
has six) drives six `CD54HC4051` muxes for 48 channels with pins to spare, and gate inputs
timestamped on the Nano let the Pi schedule hits at a sample offset inside its audio block,
which converts Linux timing jitter into constant latency.

Three obstacles are already documented in this repo and would have to be cleared first:

1. **The hum.** `CLAUDE.md` logs an unresolved Case 1 hum, and `docs/inter-case-interconnect.md`
   names the Pi and UMC1820 USB earths as the prime suspect. This would put mains hum under the
   module's **main** output rather than a sampler channel. Promotes the deferred USB-isolator
   retrofit (~£30–60, already costed in `docs/16-channel-sequencer.md`) to a prerequisite.
2. **Device ownership.** `docs/sampler.md` has `main.py` opening `hw:3,0` directly at blocksize
   256. Two processes cannot both hold a USB audio device, so sharing needs PipeWire or JACK in
   front of it — a change to a built, playing module.
3. **The engine must be compiled.** The graph measured 17–49× realtime in JavaScript; CPython is
   far slower again and would not reach realtime. So it cannot live inside the sampler's Python
   process, which is what forces (2).

Latency at the sampler's current 256-frame USB setting is roughly 12–16 ms out — rhythmic
placement stays accurate because the Nano timestamps the gate, but the kick would sit behind anything
patched straight into the rack. Whether the UMC1820 holds 128 or 64 frames is untested.

⚠️ **Unverified:** the Pi was unreachable on 2026-11-07 (its documented address did not respond),
so its model, OS, kernel and whether PipeWire is already present are all unknown. A Pi 3 versus a
Pi 4 changes the CPU headroom answer materially.

**Not pursued further pending the pot count** — see Open Questions.


### Control surface: analog multiplexers plus shift registers

42 potentiometers, 3 rotary switches, 32 digital inputs and 24 indicators far exceed Daisy Seed's direct pins.

- **Analog:** 3 × 16-channel multiplexer → 48 channels on 3 ADC pins plus 4 shared address lines. 45 are used, 3 spare.
- **Digital in:** 4 × parallel-in shift register → 32 inputs on the SPI bus plus one latch.
- **Indicators:** 4 × serial-out shift register → 32 outputs on the same bus plus one latch.

*Alternatives:* I2C port expanders would use fewer pins but add latency and a second bus to arbitrate, and the firmware references no I2C at all in Bohm — the display is SPI there too. A dedicated scanning microcontroller per section (as a later expander might need) is more parts for no benefit on a single panel.

*Note:* Ohmforce reached the same conclusion. The Groove expander carries two 16-pin SOICs consistent with analog multiplexers while the smaller Performer has none — they multiplex locally and send a few analog lines down the ribbon.

### Rotary switches read as resistor dividers

The three FX-type selectors are enumerated with 4–7 values. Wiring each position to a digital input would cost 16 inputs. Instead each switch forms a resistor divider into one multiplexer channel, and firmware maps voltage bands to positions.

*Trade-off:* needs calibrated bands and tolerant resistors; a misread shows as the wrong FX type rather than anything dangerous. Worth it for 13 reclaimed inputs.

### Panel layout

400 × 200 mm, 16 Kosmo units. Zones, not a grid, so each section reads as a unit:

```
┌─ 0 ─────────────────── 180 ──────── 265 ──────────────────── 400 ─┐
│ VOICE                          │ MODEL        │ GROOVE            │
│ PITCH CURVE ATTACK SUSTAIN LEN │ ┌──────────┐ │ TAP2 TAP3 TAP4    │
│ COLOR TRSDEC TRSTONE FX VELO   │ │ 128x64   │ │ LEN  PITCH COLOR  │
│ [FX TYPE rotary]               │ └──────────┘ │ FX  STEREO  VOL   │
│                                │ A1 A2 A3 A4  │ [FX TYPE rotary]  │
├────────────────────────────────┴──────────────┴───────────────────┤
│ PERFORMER                      │ MASTER                           │
│ DUCK  FX  DJRESO  INVOL        │ LS:FREQ GAIN  PK:FREQ GAIN Q     │
│ PERFMAX STEREO VOL  [ON/OFF]   │ HS:FREQ GAIN  DUCK:TIME SMTH BS  │
│ [FX TYPE rotary] [CHN toggle]  │ PAN B   MASTER VOL               │
├───────────────────────────────────────────────────────────────────┤
│ [MODE] [PLAY] ①②③④⑤⑥⑦⑧⑨⑩⑪⑫⑬⑭⑮⑯  [PROG-][PROG+] [SHIFT]        │
│ [HIT]  [SNAP] [SAVE] [LOAD] [RAND] [MODEL-] [MODEL+]              │
├───────────────────────────────────────────────────────────────────┤
│ TRIG  CLOCK   IN L  IN R   CLK OUT  TAPS OUT      OUT L   OUT R   │
└───────────────────────────────────────────────────────────────────┘
```

Vertical budget is the tight axis: four control bands at ~34 mm, a button band at ~26 mm, a jack strip at ~24 mm, plus margins. Pot pitch is ~30 mm horizontally, which is comfortable for Kosmo-sized knobs.

### What "unfolding the screen" actually means

Bohm's FUNCTION menu holds *model variations* grouped into Bohm / Groove / Performer sub-menus — 18–29 stepped parameters per engine. The mapping here:

| Bohm interaction | This design |
|---|---|
| FUNCTION menu → Bohm variations | Voice FX-type rotary; the rest are already dedicated pots |
| FUNCTION menu → Groove variations | Groove section's own pots and FX-type rotary |
| FUNCTION menu → Performer variations | Performer section's own pots, FX-type rotary, CHN toggle |
| Per-model variations (RATIO, ALGO, WT, LAYER…) | 4 assignable pots, named on the display |
| `STEP%02d` step editing via encoder | 16 dedicated step buttons with LEDs |
| Program number via menu | PROG −/+ buttons |
| Hold HIT + click FUNCTION for snapshot | Dedicated SNAP button |
| Mode selection via 2-second hold | 3-position MODE switch |

The encoder disappears entirely. The display keeps only what cannot be silk-screened: the engine name and icon, the four assignable names, and transient value feedback.

### Pack container

Magic `KPK1`, then a tree of chunks, each `u32 size` (including its own 8-byte header) followed by a 4-character tag. Readers skip unknown tags by length. Chunk set:

| tag | contents |
|---|---|
| `VERS` | format version; firmware refuses what it does not implement |
| `MEMC` | byte size required in scratch, state and bulk arenas |
| `ICON` | 1024-byte 128×64 monochrome icon |
| `DESC` | **operand descriptor table** — for each primitive used, the ordered operand kinds and widths |
| `DATA` | arena, destination offset, length, payload |
| `ZERO` | arena, destination offset, length — no payload |
| `MACR` | macro slot bindings: slot index, target buffer, default |
| `PARM` | stepped parameter descriptors: id, step count, default, target buffer, label offsets |
| `STRS` | label string blob referenced by `PARM` |
| `GRPH` | node count, then nodes |

A node is `u32 size`, a descriptor index, then operands. **The descriptor index is the one real departure from Bohm**, whose operand layouts live only in its firmware — which is exactly why the teardown needed the binary to read the packs at all. Ours makes a pack self-describing, so the compiler, a validator and a future version of the firmware can all parse a pack whose primitives they do not implement.

*Alternative considered:* per-node inline operand typing. Rejected as redundant — a handful of descriptors cover thousands of nodes, and the studied packs show operand shapes are rigidly consistent per primitive.

### Two signal widths, copied directly

Audio buffers are 16 floats; control signals are 3 floats carrying value plus per-sample slope. This is Bohm's arrangement and it is the right one: it keeps parameter smoothing out of the audio-rate graph while avoiding zipper noise at block boundaries. Confirmed in Bohm's machine code, which has a fast path testing a control's first two slots against `0.0` and `1.0` to skip interpolation entirely when a control is static. We do the same.

### Master chain in firmware, engine in the pack

Bohm compiles its ducker, 3-band EQ, panner and performance section into every pack — its `vari` parameter lists repeat the identical master block across all nine. The cost is that improving the EQ means re-releasing the whole library.

We split: the pack owns the voice, firmware owns everything after it. This also shrinks packs and means the Performer and Groove sections behave identically across engines, which is what a user expects from a mixer section.

*Trade-off:* an engine can no longer restructure its own output chain. No studied pack does anything that would need it.

### Sample rate 48 000 Hz

Bohm's filter coefficient constant is exactly `π/48014`, so its design rate is 48 014 Hz — almost certainly its real SAI clock rather than a round number. Since parity is not a goal we use exactly 48 000 Hz, which keeps MIDI clock arithmetic and sample playback rates clean. The 0.03 % difference is inaudible.

### Program storage in QSPI flash, not on the card

Programs and settings persist to the Daisy Seed's onboard 8 MB QSPI flash, with the card used only for packs, wavetables, samples and explicit backups.

*Rationale:* the module must be fully usable with no card inserted, and a card pulled mid-performance must not lose the user's programs. Bohm stores its settings in the H7's backup domain for the same reason.

### Primitive library seeded from the teardown, extended by need

The implemented set starts with the seven decompiled kernels, the clamped table lookup, the block mixer and the TPT state-variable filter — about 52 % of call sites in the studied packs. We then add primitives as our own patches require them, rather than reimplementing all ~60 of Bohm's up front. Each gets a host-side reference implementation *and* a firmware implementation, verified against each other.

### Host toolchain in Node

The compiler and the reference primitive implementations are JavaScript. The teardown already produced working Node parsers for the container, node grammar, parameter descriptors and wavetable format; those invert directly into an emitter. No build step, and it runs on the machine the hardware is being developed on.

*Alternative:* C++ sharing source with the firmware would guarantee the reference and the firmware agree. Deferred — the risk is real but a cross-check harness comparing the two implementations' output on the same patch addresses it without coupling the toolchain to an embedded build.

### Gate conditioning

5 V gates enter through a divider with a clamp, then a Schmitt-trigger buffer at 3.3 V — hysteresis in hardware so a slow edge cannot produce a double trigger. Outputs drive 5 V through a buffer from the 3.3 V domain. Op-amp stages for audio and the gate buffers run from the ±12 V bus; a buck converter supplies 5 V to the Daisy Seed.

## Risks / Trade-offs

- **Daisy Seed pin budget is the tightest constraint** (~26 of ~31 usable pins, before accounting for SD pin overlap) → Validate the full pin map on paper before any PCB work. Fallbacks, in order: share the OLED on the existing SPI bus with its own chip select; move the mux address lines onto a shift register; drop to 2 ADC pins by adding a fourth multiplexer layer.
- **Analog multiplexing at high resolution picks up digital noise**, and long panel wiring makes it worse → Keep mux and ADC runs short, star-ground the analog section, settle-delay after each address change, and oversample per channel. Accept 12 usable bits rather than claiming 16; the spec requires 12.
- **~300-node graphs at 48 kHz on one M7 core may not fit the block budget** → The runtime reports overruns rather than corrupting audio. Measure early with a deliberately heavy patch; the kernel wrapper is the hot path and is where optimisation effort belongs.
- **30 MB of SDRAM tables at audio rate stresses memory bandwidth**, and SDRAM on the H7 is far slower than internal SRAM → Keep per-sample state in the state arena (internal), bulk tables in SDRAM, and prefer sequential reads. This is why the three-arena split is preserved rather than collapsed.
- **42 pots is a lot of panel cost and assembly time** → Build in stages: bring up voice section first, then master, then Groove, then Performer. The firmware treats absent sections as unassigned macro slots, which the pack format already supports.
- **No reference audio to validate against.** We are not cloning sounds, so there is no ground truth and no test that says "this is right" → Validate what *is* objectively checkable: pack round-trips through compiler and loader, host reference and firmware primitives agreeing numerically, filter responses measured against their design frequencies.
- **Panel density may prove cramped in use** even at 2.4× Bohm's area → Mock the panel at 1:1 on paper or card and sit at it with real knobs before committing to PCB.
- **A single 400 mm panel is awkward to build and debug** compared with separate boards → Mitigated by splitting the electronics into a compute board and a panel board joined by ribbon, so the compute board can be bench-tested before the panel exists.

## Open Questions

- Which SAI and pin group the onboard codec leaves free, should an external converter be fitted later. Does not affect v1.
- Whether the taps envelope output should be 0–5 V or 0–10 V; depends on what the rest of the rack expects and can be set by one resistor.
- Exact knob and jack part numbers, which follow from panel mock-up ergonomics rather than from anything in this design.
- **Is the 42-pot control surface actually wanted?** *(raised 2026-11-07)* The count came from
  giving every Bohm screen parameter its own knob. The human is not convinced all of them are
  needed. This is upstream of several settled decisions — the mux/shift-register topology, the
  pin budget, the panel layout, and the control-board sizing in the Pi alternative above — so it
  should be answered before any of those are built. A smaller set may also free panel width.
