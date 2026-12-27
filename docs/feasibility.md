# Feasibility: does ampermint fit in the tin?

2026-12-27. Placement study only: no schematic, no routing. Marks as in `design.md`. Parts and sources are in `docs/parts-fit.md`.

## Verdict: fits with changes

Current layout: **knobs inside** (`hardware/ampermint-knobs.kicad_pcb`). The Nutube sits in the middle, across the tin. The encoder and the pot stand on either side of it, 34 mm apart and on one line, with real knobs under the closed lid. The tube floats 5 mm above the board on soft end supports and connects by thin wires. Its own buffers and small parts sit below it. Only USB-C and the two jacks go through the tin.

Everything fits. The one tight spot is still the 6.35 mm jack: its nut clears the closed lid by 0.26 mm.

The changes compared with a plain rectangular board:

1. The two jacks bolt to the tin and connect with short wires. The board has a cut-out for each
2. The 6.35 mm jack uses an 11 mm hex nut with a flat side up and no washer outside
3. The 3.5 mm jack is mounted upside down, pins up, at the same hole height as the 6.35 mm jack
4. Both knobs are printed: 14 mm across, 8 mm high, with an open top so the shaft ends flush or just below

## Area per side

Board: 89.3 x 54.6 mm, corner radius 10.15, minus the cut-outs = **4,373 mm2 per side**.

| Block | Top, mm2 | Bottom, mm2 |
|---|---|---|
| Digital, with USB-C and codec | 501 | 210 |
| Power | 355 | 0 |
| Analog | 642 | 115 |
| Encoder and pot | 529 | pins only |
| Nutube supports and wire pads | 251 | 0 |
| **Total** | **2,279 (52 %)** | **325 (7 %)** |

These are courtyard areas. The space for small passives is an estimate [E], because there is no schematic yet. The bottom is nearly empty, so an error there is easy to absorb.

## Height stack

From the outside bottom of the tin, mm. The board height is a proposal.

| Level | Height |
|---|---|
| Floor + insulation [E] | 0 to 0.55 |
| Space for bottom parts | 0.55 to 2.55 |
| Board | 2.55 to 4.15 |
| Nutube, floating | 9.15 to 14.75 |
| 6.35 mm jack, top | 14.75 |
| 3.5 mm jack pins, top, untrimmed | 18.20 |
| Pot shaft, top | 19.15 |
| Encoder shaft and both knobs, top | **20.15** |
| Inside of the closed lid | 20.75 |

- **0.6 mm free above the knobs.** If the lid flexes that far, it can press the encoder button. Cut the encoder shaft and knob shorter if this happens
- Below the tube there is 5 mm. The parts there are up to 1.2 mm high, so 3.8 mm is left for movement. Above it, 6 mm is free to the lid
- The pot pins reach about 2.2 mm below the board and only 2.0 mm is free. Trim them after soldering

## Clearance at each wall

| Wall | Width | Tightest height |
|---|---|---|
| Right: 6.35 mm jack, 3.5 mm jack | evenly spaced: 19.5 mm edge to hole, hole to hole and hole to edge. Bodies stay on the flat part within 0.13 mm | **0.26 mm**, jack nut to lid |
| Left: USB-C | centred, 9 mm of 34 flat | no nut |

Finger room at the knobs: about 22 mm to each end wall. The tube is 2 mm to the side of each knob, but the knob tops are 5.4 mm higher, so fingers pass above it.

USB-C, both knobs and the middle of the tube are all on the tin's long centre line.

## DRC

KiCad 11.0.0, `hardware/fit/knobs-drc.json`: **no courtyard overlaps**.

The other 88 messages do not affect the fit: 64 are clearance, hole or mask errors between pads inside a single footprint, and 24 are silkscreen warnings.

## Three biggest risks

1. **The 6.35 mm jack under the lid.** 0.26 mm is less than normal tolerances. A 12 mm nut hits the lid, and the bend between wall and floor could lift the jack. The jack tested in the tin may be a different one [O]
2. **Getting the board in.** The USB-C tab makes the board 90.6 mm long, and the opening is 90.3 mm. It has to go in at an angle, and this was not simulated. The USB-C face also sits about 0.8 mm behind the outside of the tin, so check that a plug latches fully
3. **Noise.** Two boost converters and the USB chip share a small box with a high-impedance tube stage and a guitar input. With the lid open the tin shields less, so hum may differ between setting the level and closing the lid. The USB chip is 3 mm from the tube's side, and the codec is on the bottom under one end of it, behind the ground plane

A 15 mm plug body in the 6.35 mm jack also just touches the table, because the hole is 7.5 mm up. Add rubber feet.

## What to change

1. Before anything else, drill a scrap tin and close the lid over the real jack with its nut
2. If the nut touches: file its top flat or use a round nut
3. Mock up the tube support: soft enough to block knocks, stiff enough that the tube cannot swing 2 mm sideways into a knob. Turning a knob may still be heard through the tube
4. Add rubber feet of 1 to 2 mm

## Files

- `hardware/ampermint-knobs.kicad_pcb`: current layout, 4 layers, KiCad 10 format
- `hardware/fit/knobs-*` and `knobs.step`: its renders, DRC report and STEP
- `hardware/ampermint.kicad_pcb` and `hardware/fit/ampermint-*`: the earlier layout with both controls through the walls, kept for comparison
- `hardware/ampermint.pretty`, `hardware/3dshapes`: library footprints plus simple envelopes named `Fit_*`

The encoder, the pot and the tube are envelopes without real pads. Which long side the tube's wires leave from is assumed, not checked. The oscillators and the headphone amp have no 3D model in KiCad, so they are missing from the STEP file. The tin itself is not modelled.
