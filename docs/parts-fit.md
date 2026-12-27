# Parts for the fit study

Status, 2026-12-27: both short walls pass on paper. Board parts below are **candidates that prove the space**, not decisions. The result is in `docs/feasibility.md`.

Marks: **[M]** measured by Alex, **[S]** read from a datasheet, **[E]** estimate or assumption, **[O]** open. All sizes in mm.

## Tin

| Item | Value | Mark |
|---|---|---|
| Base outside | 93.5 x 58.5 x 20.6 | [M] |
| Height with the lid closed | 21 | [M] |
| Lid edge to bottom, outside | 13.26 | [M] |
| Flat width, short wall / long wall | 34 / 69 | [M] |
| Corner radius, outside | 12.25, the same from both walls | from [M] |
| Opening through the rim | 90.30 x 55.60 | [M] |
| Depth, floor to underside of the rim | 19 | [M] |
| Rim | 1.7 | [M] |
| Sheet thickness / insulation under metal bodies | 0.25 / 0.30 | [E] |

19 + 1.7 = 20.7, which matches the 20.6 base height within 0.1. An earlier reading of 12 for the depth was wrong.

## Wall parts

| Part | MPN | Width x height x depth | Thread, nut | Source |
|---|---|---|---|---|
| 6.35 mm jack, mono | Lumberg KLBM 3 | 14.75 x 14.5 body, 30.5 long overall; side lugs stick out further and must be bent back | M9 x 0.75; nut size not on the drawing | [S1] |
| 3.5 mm jack, stereo | Same Sky SJ1-3533 | 8.0 x 12.5 x 14.0, axis 7.0 above the pin side, 3.2 / 4.8 from the sides | M6 x 0.5 | [S2] |
| 3.5 mm jack, low version | Same Sky SJ1-3513 | 11.5 x 6.0 x 13.9 | M6 x 0.5, 8.0 dia nut | [S3] |
| Dual pot, 10k 15A | Alps RK09712200MC | 9.5 x 11.35 x 9.55, axis 6.5 above the pin side, 15 shaft | M7 x 0.75, 11 hex, 12 washer | [S4], [S5] |
| RGB encoder with push | Bourns PEL12T, bushing version (G or T) | 12.4 body, 14.0 over the side lugs, x 13.2 high | M9 x 0.75 [S7]; nut size not found | [S6] |
| USB-C | GCT USB4105-GF-A | 8.94 x 3.31 | none | [S8], [S9] |

- The KLBM 3 is **not** the jack that was tested in the tin. That part number is still unknown [O]
- The Alps M9 nut is 11 hex, 2 thick, with a 14 washer [S5]
- The PEL12T has rear-exit pins, so it needs wires or a small upright board
- LCSC and TME numbers are not collected yet

## Controls inside the tin, current choice

Heights are above the board. 16.6 is available up to the lid.

| Part | MPN | Body | Total height | Source |
|---|---|---|---|---|
| RGB encoder with push | Bourns PEL12T-4216F-S1024, no bushing | 12.4 x 13.2, 14.0 over the lugs | 16.0, body 7.0 | [S6] |
| Dual pot, 10k audio | Bourns PTV112-4415A-A103, no bushing | 13.0 x 15.5, pins 11.0 from the shaft | 15.0, body about 7.1 | [S19] |

- The part numbers follow the makers' ordering codes. Stock is not confirmed [O]
- Fallback for the pot: PTV112-4420A-A103, 20 high, with 5 cut off its plastic shaft
- Rejected: Bourns PEC11R, 15 mm shaft but 21.5 high in total; Alps RK09L, 25 high; Alps RK09K12C, being discontinued according to RS

The RK09712200MC pot, the panel-mounted PEL12T and their rows in the wall check below belong to the earlier layout.

## Board parts, candidates

| Item | MPN | Body or package, mm | Height | KiCad footprint | Source |
|---|---|---|---|---|---|
| USB bridge | CH32V305RBT6, LCSC C5187529 | 10 x 10, LQFP-64M | 1.6 [E] | LQFP-64_10x10mm_P0.5mm | [S10] |
| Codec | CS4272-CZZ | 9.7 x 4.4, TSSOP-28 | 1.2 [E] | TSSOP-28_4.4x9.7mm | design.md S5 |
| Oscillators, 24.576 and 22.5792 MHz | Kyocera KC2520Z series | 2.5 x 2.0 | 0.8 max | Kyocera_KC2520Z-4Pin | [S11] |
| Boost, codec supply and anode, 2x | TPS61040DBVR | 2.9 x 2.8 with pins, SOT-23-5 | 1.45 [E] | SOT-23-5 | [S12] |
| Inductor, 2x | Bourns SRN4018-100M | 4.0 x 4.0 | 1.8 | L_Bourns-SRN4018 | [S13] |
| LDO, 5.0 V / 3.3 V analog / 3.3 V digital | TPS7A2050PDBVR, 2x TPS7A2033PDBVR | 2.9 x 2.8 with pins, SOT-23-5 | 1.45 [E] | SOT-23-5 | [S14] |
| Headphone amp | TPA6132A2RTER | 3 x 3, WQFN-16 | 0.75 max | Texas_RTE_WQFN-16 | [S15], [S16] |
| Dual op-amps, 6x | OPA1678IDGKR | 3 x 4.9 with pins, VSSOP-8 | 1.07 max | VSSOP-8_3x3mm | [S17] |
| Analog switches, 2x | TMUX1136DGSR | 3 x 4.9 with pins, VSSOP-10 | 1.1 [E] | MSOP-10_3x3mm | [S18] |
| Nutube | Korg 6P1 | 45 x 16 | 5.6 | own envelope, floating, 5 above the board | design.md S6 |

- The KC2520Z series covers 0.5 to 170 MHz. Stock for the two audio frequencies is not confirmed [O]
- The TMUX1136 runs from 5.5 V at most, so the signals it switches must stay inside that range [O]
- TME numbers, and LCSC numbers other than the CH32V305, are not collected yet

## Holes in the tin, current layout

Measured from the middle of the short wall and from the outside bottom.

| Wall | Part | Position | Height | Thread | Nut top to lid edge |
|---|---|---|---|---|---|
| Right | 6.35 mm jack | 9.75 towards the back | 7.5 | M9 | 0.26 |
| Right | 3.5 mm jack | 9.75 towards the front | 7.5 | M6 | 1.76 |
| Left | USB-C | 0 | about 5.8 | none | no nut |

Back and front are the top and bottom edges of the board in KiCad.

## Wall check, earlier layout with the controls in the walls

Hole positions are measured from the middle of the short wall, along the wall. Heights are from the outside bottom of the tin. The mechanical envelopes were placed in `hardware/ampermint.kicad_pcb`.

| Wall | Part | Hole centre | Axis height | Top of nut | Clearance to the lid edge, 13.26 |
|---|---|---|---|---|---|
| Right | KLBM 3, 11 hex nut, flat side up, no outside washer | -10.63 | 7.50 | 13.00 | **0.26** |
| Right | SJ1-3533, pins up, 8 dia nut | 1.88 | 5.75 | 9.75 | 3.51 |
| Right | RK097, pins up, 11 hex nut, corner up | 13.25 | 6.00 | 12.35 | 0.91 |
| Left | PEL12T, 11 hex nut [E], flat side up | 7.50 | 7.15 | 12.65 | 0.61 |
| Left | USB4105 | -9.00 | about 5.8 | no nut | no conflict |

- Right wall: the bodies span 36, so each outer body runs 1 into the corner curve, where the wall is 0.04 back. Gaps between bodies are 1.93 and 1.83
- Right wall hole spacing: 12.5 (jack to jack) and 11.38 (3.5 mm jack to pot). This just clears plug bodies of 15 and 10 and a knob of up to 12 [E]
- Left wall: 5.0 between the USB-C shell and the encoder lugs
- With a 12 hex nut [E], the KLBM 3 nut would hit the lid by 0.24
- A 14 washer outside the wall does not fit under the lid
- The jack and encoder axes are taken as centred in the body [E]. The bend between wall and floor is ignored [O]
- Tallest body: KLBM 3, top at 14.75. The rim starts at 19.25

## Sources

- S1: Lumberg KLBM 3, 05/2023, page 2, https://assets.rs-online.com/v1688726170/Datasheets/11b54dbd36f46ece912d207cb9233a9a.pdf
- S2: Same Sky SJ1-353X, page 2, https://www.sameskydevices.com/product/resource/sj1-353x.pdf
- S3: Same Sky SJ1-351X, page 2, https://www.sameskydevices.com/product/resource/sj1-351x.pdf
- S4: Alps RK097, catalogue pages 350 and 353, https://static.chipdip.ru/lib/177/DOC028177489.pdf
- S5: Alps nuts and washers, catalogue page 54, https://wmsc.lcsc.com/wmsc/upload/file/pdf/v2/lcsc/2105241736_ALPSALPINE-RK09L1120036_C2830189.pdf
- S6: Bourns PEL12T, page 2, https://bourns.com/docs/product-datasheets/pel12t.pdf
- S7: Bourns PEL12T, older issue, search extract only, https://www.farnell.com/datasheets/2053586.pdf
- S8: GCT USB4105 drawing, width, search extract only, https://www.farnell.com/cad/3307614.pdf
- S9: Mouser USB4105 page, 3.31 profile, https://www.mouser.co.il/new/gct/gct-usb4105-usb2-connector
- S10: https://www.lcsc.com/product-detail/C5187529.html
- S11: https://ele.kyocera.com/en/product/crystal-device/clock_oscillatorsspxo/kc2520z/kc2520zc1kx00/
- S12: https://www.ti.com/lit/gpn/TPS61040
- S13: https://www.farnell.com/datasheets/1880803.pdf
- S14: https://www.ti.com/lit/gpn/TPS7A20
- S15: https://www.ti.com/lit/gpn/TPA6132A2
- S16: height from https://www.arrow.com/en/products/tpa6132a2rtet/texas-instruments.html
- S17: package https://www.ti.com/product/OPA1678, height https://www.radiolocman.com/datasheet/data.html?di=305487
- S18: https://edgeworker.ti.com/lit/gpn/tmux1136
- S19: Bourns PTV/PTT series, page 3, https://www.bourns.com/pdfs/PTVPTT.pdf

S10 to S18 were read as web pages or search extracts, not as full datasheets. Check the package drawings before the real layout.
