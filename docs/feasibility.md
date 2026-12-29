# Feasibility: does Humbug fit in the tin?

First study 2026-12-28, updated 2026-12-29 to the placed board. Marks as in `design.md`. Tin sizes and jacks are in `docs/parts-fit.md`.

## Verdict: fits, without cutting the lid, using the Neutrik NRJ6HM-1

Layout: `hardware/humbug.kicad_pcb`. USB-C on the left wall, two 6.35 mm jacks on the right wall, the Nutube across the middle, no knobs.

- Both jacks bolt to the tin and connect with short wires. The board is U-shaped around them and ends 0.5 mm behind the jack bodies
- The HOOYA PJ-603 from the first study is out: it needs two notches in the lid, and the lid stays uncut. See `design.md`, section 3

## Area

Board: 80.25 x 54.6 mm with the arms beside the jacks, straight USB-C edge, corner radius 11.45, cutout behind the jacks = about **3,670 mm2 per side**.

All parts are on the top side. Their courtyards add up to about 1,075 mm2 without the tube, or 29 % [E, bounding boxes]. The back is free.

## Height stack

From the outside bottom of the tin, mm [E, calculated].

| Level | Height |
|---|---|
| Floor + insulation | 0 to 0.55 |
| Free space under the board | 0.55 to 3.4 |
| Board | 3.4 to 5.0 |
| Jack body, pins up | 0.43 to 13.13 |
| Jack nut, outside the wall, flat side up | 0.28 to 12.98, 0.28 below the lid edge |
| Nutube, floating | 10.0 to 15.6 |
| Inside of the closed lid | 20.75 |

Below the tube there is 5 mm. Above it, about 5.1 mm is free to the lid.

## Right wall

| Item | Value |
|---|---|
| Jack centres | 8.75 either side of the middle, 6.63 high |
| Wall holes | 10 mm for the 3/8" thread |
| Bodies | 15.75 wide, 1.75 apart |

## Biggest risks

1. **The jack.** The nut holds only on the end of the thread and must sit with a flat side up. Test it on a real jack [O]
2. **Getting the board in.** With the jacks fitted, the USB-C end goes under the rim first, then the jack end comes down. The whole USB-C edge goes 0.8 mm under the rim [E, calculated]. Not tested. Also check that a USB-C plug latches fully
3. **Noise.** A boost converter and the USB chip share a small box with a high-impedance tube stage and a guitar input

A 15 mm plug body reaches 0.9 below the tin, so the tin needs feet.

The tin is not modelled in the KiCad project, only drawn as an outline.
