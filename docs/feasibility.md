# Feasibility: does Humbug fit in the tin?

2026-12-28. Placement study only: no schematic, no routing. Marks as in `design.md`. Parts and sources are in `docs/parts-fit.md`.

## Verdict: fits, without cutting the lid, using the Neutrik NRJ6HM-1

Layout: `hardware/humbug.kicad_pcb`. USB-C on the left wall, two 6.35 mm jacks on the right wall, the Nutube across the middle, no knobs. Both jacks are the Neutrik NRJ6HM-1.

- Both jacks bolt to the tin and connect with short wires. The board is U-shaped around them and ends 0.5 mm behind the jack bodies
- With the PJ-603, the lid needs two notches of about 9.5 x 1.3 mm, one per nut, plus some clearance. Not accepted, the lid stays uncut, so the PJ-603 is out. See `design.md`, section 3

## Area per side

Board: 80.25 x 54.6 mm with the arms beside the jacks. Straight USB-C edge without a tab, corner radius 11.45, cutout behind the jacks = about **3,670 mm2 per side**.

| | Top, mm2 | Bottom, mm2 |
|---|---|---|
| Parts and estimated passives | 1,453 | 546 |
| Nutube supports and wire pads | 251 | 0 |
| **Total** | **1,704 (48 %)** | **546 (15 %)** |

These are courtyard areas. The space for small passives, trimmers, the LED and the jumper is an estimate [E], because there is no schematic yet.

## Height stack

From the outside bottom of the tin, mm. The board height is a proposal.

| Level | Height |
|---|---|
| Floor + insulation [E] | 0 to 0.55 |
| Space for bottom parts | 0.55 to 2.55 |
| Board | 2.55 to 4.15 |
| Jack body, pins up | 1.3 to 14.0 |
| Jack nut, outside the wall | 0.5 to 14.5, **1.24 above the lid edge** |
| Nutube, floating | 9.15 to 14.75 |
| Jack pins, untrimmed | 18.5 |
| Inside of the closed lid | 20.75 |

Below the tube there is 5 mm. The parts there are up to 1.2 mm high, so 3.8 mm is left for movement. Above it, 6 mm is free to the lid.

## Right wall

| Item | Value |
|---|---|
| Jack centres | 9.75 either side of the middle, 7.5 high |
| Wall holes | 12 mm for the M12 thread |
| Bodies | 14 wide, 5.5 apart, outer edges 0.25 inside the flat part |
| Nuts | 3.3 apart |
| Plug bodies of 15 | 4.5 apart [E] |

## DRC

KiCad 11.0.0: **no courtyard overlaps**. The other 88 messages do not affect the fit: 64 are clearance, hole or mask errors inside single footprints, and 24 are silkscreen and text warnings.

## Biggest risks

1. **The jack.** Another jack changes the board length, the wall holes and the lid cuts. The nut also ends 0.5 mm above the table, close to the bend between wall and floor [O]
2. **Getting the board in.** With the jacks fitted, the USB-C end goes under the rim first, then the jack end comes down, with 0.3 mm to the jack bodies. The whole USB-C edge now goes 0.9 mm under the rim, not only the part at the socket [E, calculated]. Not tested. The USB-C face also sits about 0.8 mm behind the outside of the tin, so check that a plug latches fully
3. **Noise.** Two boost converters and the USB chip share a small box with a high-impedance tube stage and a guitar input

A 15 mm plug body just touches the table, because the holes are 7.5 mm up. Add rubber feet of 1 to 2 mm.

The tube is an envelope without real pads, and the side its wires leave from is assumed. The tin is not modelled.
