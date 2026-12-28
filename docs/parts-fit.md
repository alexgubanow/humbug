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

### Jack candidates, 2026-12-28

TME comes first where it has a fitting part [D].

| | PJ-603, stand-in | HOOYA PJ-611E | HOOYA PJ-609BA, linked by Alex | **Neutrik NRJ6HM-1, chosen** | Neutrik NRJ6HF | Neutrik NMJ6HFD2 | Neutrik NMJ6HCD2, linked by Alex |
|---|---|---|---|---|---|---|---|
| Body width x height | 14 x 12.7 | 15.8 x 12.6 | 20 x 15.5 | 15.75 x 12.7 | 15.75 x 12.7 | 18.2 x 15.84 | 18.2 x 15.67 |
| Depth behind the wall | 25 | 24.4 | about 28 [E] | 24.8 | 24.3 | 24 | 23.53, plus 1.2 per washer |
| Axis from the pin side / from the other side | 6.5 / 6.2 | 6.5 / 6.1 | 8 / 7.5 | 6.5 / 6.2 | 6.5 / 6.2 | 8.29 / 7.55 | 8.14 / 7.53 |
| Thread | M12 | 3/8" outside | 3/8" inside, a hollow screw goes in from outside | 3/8"-32 outside | not checked | not checked | inside, a hollow screw goes in from outside |
| Nut or screw head | 14 hex, 2.5 thick | 11 hex, 2.5 thick, included | 11 hex, 1.8 thick, included | NRJ-NUT-MN, 12.7 hex, 2.5 thick | NRJ-NUT-B, 15 hex with a 17.45 flange | 15 hex | 11 hex on a round flange of about 15.8 [E], included |
| Switch contacts | tip | tip, ring, sleeve | tip, ring, sleeve | tip, ring, sleeve | tip, ring, sleeve | tip, ring, sleeve | tip, ring, sleeve |
| Shop, stock | LCSC C309272, 3,415 | LCSC C309282, 1,609 | LCSC C309277, 2,144 | TME, 438, nut 8,142 | TME, 2,245 | TME, 2,899 | TME, 2,608 |
| Source | [S1] | [S24] | [S25] | [S19], [S20], [S23] | [S21], [S23] | [S22], [S23] | [S26], [S23] |

- **NRJ6HM-1:** chosen on 2026-12-28, the best fit among the TME parts. Its shape is nearly the same as the PJ-611E, so either can go on the board
- **PJ-611E:** the fallback from LCSC, with a smaller nut. At a 6.8 axis the nut stays 0.1 below the lid edge even with a corner up, so the lid needs no grinding [E, calculated]. Its 13 washer would touch the lid edge, leave it out
- **NMJ6HCD2:** the 3 long nose must be filled up with washers behind the 0.25 wall, so the jack ends about 26.5 behind it and the board gets about 1.5 shorter. Two bodies are 36.4 wide, which the corners allow at that distance. The body needs an axis of at least 7.8, and then the flange ends 2.4 above the lid edge, so the lid needs two notches of about 11.5 x 2.5 [E, calculated]
- **PJ-609BA:** the same washer problem, about 28 behind the wall. Two bodies are 40 wide, which the corners allow at that distance [E, calculated]
- **NMJ6HFD2:** same body width as the NMJ6HCD2, with a wider nut
- **NRJ6HF:** the flange of its nut would reach 1.2 below the tin. The slim NRJ-NUT-MK, 14.55 round, is out of stock at TME and sold from 100 pieces
- **PJ-611E and NRJ6HM-1:** the axis is about 6.45 from one side of the body and 9.3 from the other. With both jacks pins up the holes are 17.5 apart, 8.75 either side of the middle. The bodies are then 1.75 apart, and one reaches 1.07 into the rounded corner, which leaves it about 0.05 off the wall [E, calculated]
- **NRJ6HM-1 nut and the lid:** 0.59 overlap at a 7.5 axis with a flat side up, against 1.24 for the PJ-603. At a 6.8 axis it clears the lid by 0.1 with a flat side up and overlaps by 0.9 with a corner up. The body is then 0.6 above the outside bottom [E, calculated]
- **The metal nose is joined to the sleeve** in the NRJ6HM-1 [S19] and probably in the PJ-611E [E], so both jacks ground the tin. Part of the headphone return can flow through the tin and the guitar sleeve wire. Measure this on the prototype [O]

Nine more TME parts from Alex, 2026-12-28:

| Part | Contacts | Plating | TME stock | Result |
|---|---|---|---|---|
| Cliff CL13345 | stereo, 3 switches | gold | 237 | Best of the nine, see below [S27] |
| Cliff CL1323A | stereo, 3 switches | gold | 143 | Same S4 series with solder tags. Size not checked separately |
| Cliff CL1322U | stereo, 3 switches | not stated | 468 | Same S4 series with solder tags. Size not checked separately |
| Neutrik NMJ6HC-S | stereo, switches not stated | silver | 103 | Same width and nose as the NMJ6HCD2, 6.95 long tags [S28] |
| Amphenol ACJS-IH | stereo, 2 switches | tin | 2,713 | Size not found |
| Amphenol ACJM-IH, Neutrik NMJ4HC-S, Cliff CL1308G, Cliff CL1282A | mono | mixed | 28 to 345 | Not usable for the headphones |

- **CL13345:** body 20.1 x 15.2, axis 7.9 from the pin side, nut 11.3 hex. Its nose is 4.6 long and the wall is 0.25, so the jack ends about 29.5 behind the wall and the board gets about 4.5 shorter [S27] [E, calculated]
- **Gold for the chosen jack:** the NRJ6HM-1-AU has the same drawing [S19], so it fits without a change. TME lists it at $2.66 with no stock. Buerklin lists it at 200 pieces, to businesses only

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
| Right | Guitar jack, NRJ6HM-1 | 8.75 towards the back | 6.63 | 10 | 0.28, nut with a flat side up |
| Right | Headphone jack, NRJ6HM-1 | 8.75 towards the front | 6.63 | 10 | 0.28, nut with a flat side up |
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

- S19: Neutrik drawing ST-NRJ6HM-1, https://www.neutrik.com/media/12016/download/st-nrj6hm-1.PDF
- S20: Neutrik drawing ST-NRJ-NUT-MN, https://www.neutrik.com/media/8609/download/nrj-nut-mn-1.pdf
- S21: Neutrik drawings ST-NRJ6HF, https://www.neutrik.com/media/8566/download/st-nrj6hf.PDF, and of the nuts, https://www.neutrik.com/product/nrj-nut-b and https://www.neutrik.com/product/nrj-nut-mk
- S22: Neutrik drawing ST-NMJ6HFD2, https://www.neutrik.com/media/8586/download/st-nmj6hfd2.PDF
- S23: TME, stored page copies read on 2026-12-28, https://www.tme.eu/en/katalog/jack-connectors_100374/p,neutrik_154/
- S24: HOOYA PJ-611E drawing, https://www.lcsc.com/datasheet/C309282.pdf
- S25: HOOYA PJ-609BA datasheet, PDF page 4, https://www.lcsc.com/datasheet/C309277.pdf
- S26: Neutrik drawing ST-NMJ6HCD2, https://www.neutrik.com/media/8582/download/st-nmj6hcd2.PDF
- S27: Cliff drawing CL1334, which covers the CL13345, https://www.farnell.com/cad/4823455.pdf
- S28: Neutrik drawing ST-NMJ6HC-S, https://www.neutrik.com/media/8581/download/st-nmj6hc-s.PDF

S10 to S18 were read as web pages or search extracts, not as full datasheets. Check the package drawings before the real layout.
