# Parts for the fit study

Status, 2026-12-28. Board parts below are **candidates that prove the space**, not decisions. The result is in `docs/feasibility.md`. Since then the codec changed to the TAC5212 (4 x 4 mm, `docs/design.md`), only the 24.576 MHz oscillator is left (`docs/codec.md`), and the power section now has one boost, one inductor and no 5 V LDO (`docs/power.md`). The six op-amps became one OPA1677 and one OPA1679, one of the two analog switches is left (`docs/headphones.md`) and the headphone amp is the MAX97220A, also 3 x 3 mm (`docs/nutube.md`).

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
| 6.35 mm jack, stereo, 2x, **stand-in** | HOOYA PJ-603, LCSC C309272 | 14 x 12.7 body, 25 deep behind the wall, axis 6.5 from the pin side and 6.2 from the other | M12, 14 hex nut, 2.5 thick | [S1] |
| USB-C | GCT USB4105-GF-A | 8.94 x 3.31 | none | [S8], [S9] |

- The PJ-603 is stereo and has one switch contact, which the headphone jack needs for plug detection
- Its 16.8 washer does not fit under the lid. Leave it out
- The 6.35 mm jack that was tested in the tin has no recorded part number [O]
- LCSC and TME numbers are not collected yet for the other parts

## Board parts, candidates

| Item | MPN | Body or package, mm | Height | KiCad footprint | Source |
|---|---|---|---|---|---|
| USB bridge | CH32V307RCT6, LCSC C2988083 | 10 x 10, LQFP-64M | 1.6 [E] | LQFP-64_10x10mm_P0.5mm | [S10] |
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
- TME numbers, and LCSC numbers other than the CH32V307, are not collected yet

## Holes in the tin

Measured from the middle of the short wall and from the outside bottom.

| Wall | Part | Position | Height | Hole | Nut top to lid edge |
|---|---|---|---|---|---|
| Right | Guitar jack | 9.75 towards the back | 7.5 | 12 | -1.24, grind the lid |
| Right | Headphone jack | 9.75 towards the front | 7.5 | 12 | -1.24, grind the lid |
| Left | USB-C | 0 | about 5.8 | not set | no nut |

Back and front are the top and bottom edges of the board in KiCad. Do not drill for the jacks until the part is chosen.

## Sources

- S1: HOOYA PJ-603 datasheet, PDF page 4, https://www.lcsc.com/datasheet/C309272.pdf
- S8: GCT USB4105 drawing, width, search extract only, https://www.farnell.com/cad/3307614.pdf
- S9: Mouser USB4105 page, 3.31 profile, https://www.mouser.co.il/new/gct/gct-usb4105-usb2-connector
- S10: https://www.lcsc.com/product-detail/C2988083.html
- S11: https://ele.kyocera.com/en/product/crystal-device/clock_oscillatorsspxo/kc2520z/kc2520zc1kx00/
- S12: https://www.ti.com/lit/gpn/TPS61040
- S13: https://www.farnell.com/datasheets/1880803.pdf
- S14: https://www.ti.com/lit/gpn/TPS7A20
- S15: https://www.ti.com/lit/gpn/TPA6132A2
- S16: height from https://www.arrow.com/en/products/tpa6132a2rtet/texas-instruments.html
- S17: package https://www.ti.com/product/OPA1678, height https://www.radiolocman.com/datasheet/data.html?di=305487
- S18: https://edgeworker.ti.com/lit/gpn/tmux1136

S10 to S18 were read as web pages or search extracts, not as full datasheets. Check the package drawings before the real layout.
