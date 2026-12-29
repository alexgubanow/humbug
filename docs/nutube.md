# Guitar input and Nutube section

Schematic: `hardware/nutube.kicad_sch`, 2026-12-28. Marks as in `docs/design.md`.

## Signal path

```
J2 guitar -> C38, clamp D3, mute Q2 -> U10 buffer -> 22k -+-> U13 grid driver -> V1 triode -> U13 anode buffer -> TUBE_L, TUBE_R
DAC_TUBE_L, DAC_TUBE_R ------------------------- 150k ----+        one of each per channel
```

## Choices

- **No analog switch.** The guitar and the DAC are mixed by resistors in front of each triode. An empty guitar jack shorts its own tip to ground, so the guitar path is silent. In guitar mode the firmware mutes DAC_TUBE and plays through DAC_CLEAN. The guitar works without any firmware
- **The guitar feeds both triodes** with the same signal, as proposed in `docs/design.md`
- **JP1 forces Hi-Fi with the guitar plugged in.** It turns on Q2, which shorts the guitar signal, and tells the firmware through HIFI. No jumper means automatic
- **Op-amps run from +30VA.** 3.3 V parts would clip a loud guitar or a pedal, and the anode buffer must follow the anode anywhere between 0 and 29 V
- **OPA1677 and OPA1679** [D], instead of the JFET followers in Korg's circuit. Bias current is 10 pA typical, noise 4.5 nV/rtHz and THD+N 0.0001% [N2]. A follower has a few hundred ohm of output resistance [E], which would leak the left channel into the right one through the shared guitar node
- TL071H and TL074H fit the same pins and draw half the current, but have 37 nV/rtHz of noise. The tube is the main noise source either way, see below

## Levels

| Item | Value |
|---|---|
| DAC to grid | -21.8 dB. Full scale, 1 Vrms, becomes -19.6 dBu at the grid [E, calculated] |
| THD+N there | about 0.05% [N1, graph at 30 V] |
| Guitar to grid | -5.2 dB |
| Guitar at the grid, 200 mVrms | about -17 dBu |
| Loudest pedal, 9 Vpp | 2.5 V peak on top of the 2 V bias, 4.5 V. The grid limit is 5.0 V [N1] |
| Tube gain | 17 dB at 30 V [N1], so about 0.57 Vrms at TUBE_L and TUBE_R for DAC full scale |
| Added op-amp and resistor noise | 0.1 dB over the noise of the tube [E, from the -40 dBu point of the THD+N graph] |
| Left to right leak, DAC path | -59 dB at 1 kHz, -39 dB at 100 Hz, -25 dB at 20 Hz [E, calculated] |

## Values

- **Input impedance:** R14 and R15, 2.2M each, are in parallel for the signal: 1.1M. C38 with them gives about 0.1 dB of loss at 82 Hz, the low E string. It is C0G because other ceramics add distortion and microphonics
- R16 with C39 stops radio signals above about 160 kHz and limits the current into U10
- D3 clamps the input to ground and +30VA, after C38. Leakage is 30 nA at most at 25 V [N4]
- **Middle voltage:** R17, R18 and C41 make half of +30VA, about 14.5 V
- **Bias:** RV1 and RV2 set each grid. Turning clockwise raises the bias. From the Ea-Ia graph, 330k from 29 V and about 2.0 V on the grid give 42 uA and 15 V on the anode [N1]. R25 and R26 are 33k as in Korg's circuit [N1]
- **Anode power:** 0.64 mW at most with 330k at 29 V. The limit is 1.7 mW [N1]
- **Filaments:** F2 is ground. R31 and R32 give (3.3 - 0.7) / 150 = 17.3 mA. The rating is 16 to 20 mA at 0.7 V [N1]. C51 and C52 lower the noise by 9 dB [N1]
- **Current from +30VA:** 5 amplifiers at 2 mA typical, 2.5 mA at most [N2], plus 0.1 mA for the tube: 10.1 mA typical, 12.6 mA at most
- The op-amp inputs work from 0.5 V to 2 V below the supply [N2], about 27 V. The anode sits at 15 V
- Q2 needs up to 2.5 V on its gate to start conducting [N3] and gets 3.3 V. It only has to sink a few uA of bias current plus the signal through C38

## Mode signals

| Signal | MCU pin | Meaning |
|---|---|---|
| GUITAR_DET | PC4, 24 | Low with a mono plug in the jack, because its sleeve grounds the ring contact |
| HIFI | PC5, 25 | High with JP1 fitted. Input only, never drive it low |

A stereo plug in the guitar jack is not detected.

## Setting the bias

Turn RV1 and RV2 fully counterclockwise before the first power-up. Raise each until U13 pin 8 (left) or pin 14 (right) reads 15 V. Then fine-tune for the lowest distortion.

## Outputs

- TUBE_L and TUBE_R jump by up to about 15 V at power-up while C49 and C50 charge, and a hard-driven tube can swing more than 10 Vpp. The mute, the level trimmers and the divider for the ADC are in `docs/headphones.md`
- C49 and C50 are 2.2 uF. The headphone sheet loads them with 7.9k at least, a corner of about 9 Hz, higher when they lose value at 15 V

## Why the MAX97220A

**MAX97220A** [D], LCSC C2682711 for the MAX97220AETE+T. It is in production [N8].

| | MAX97220A [N9] | OPA1622 [N10] | TPA6132A2 [N11] | Codec alone [N12] |
|---|---|---|---|---|
| THD+N with headphones | 0.0035%, 20 mW, 32 ohm | -116 dB, 10 mW | 0.01 to 0.02% | -94 dB |
| Power into 32 ohm | 125 mW at 5 V | about 150 mW at +-5 V | 22 mW | 62.5 mW into 16 ohm |
| Supply | 2.5 to 5.5 V | needs a new +-5 V | 2.3 to 5.5 V | 3.3 V |

- Its gain is set by input and feedback resistors, 4.7k to 100k, so it can add the tube and the clean signal [N9]
- Its output is centred on ground, so it needs no large output capacitors. Noise is 7 uV, A-weighted [N9]
- 1 Vrms gives the 38 ohm ATH-M50xBT about 26 mW, about 113 dB [E]
- The shutdown pin keeps the headphones quiet at power-up
- **The codec could drive headphones without an amp**, but each channel would need 220 to 470 uF in series, the guitar would be silent until the firmware sets the codec up, and mixing guitar and USB without feeding the mix back to the tube is not confirmed

## Pins checked

| Part | Pins | Source |
|---|---|---|
| Nutube 6P1 | 1-2 F1, 4 G1, 7 A1, 8 GND, 9 F2, 10 A2, 14 G2, 16-17 F3 | N1, page 2 |
| OPA1677DBVR | 1 OUT, 2 V-, 3 IN+, 4 IN-, 5 V+ | N2 |
| OPA1679IPWR | 1, 7, 8, 14 OUT, 2, 6, 9, 13 IN-, 3, 5, 10, 12 IN+, 4 V+, 11 V- | N2 |
| 2N7002 | 1 G, 2 S, 3 D | N3 |
| BAV99 | 1 anode, 2 cathode, 3 both. KiCad's pin names are misleading, its drawing is right | N4 |
| TC33X-2-103E | 2 wiper, 3 clockwise end | N5 |
| NRJ6HM-1 | S sleeve, R ring, T tip, TN switch, closed to the tip without a plug. The jack also has RN and SN, not used and not in the symbol | N6 |

- V1 has a new footprint, `Nutube_6P1_floating`: 10 wire holes at 2 mm pitch beside the floating tube, 1.0 mm drill [N7]. Pin 1 is at the bottom in KiCad's top view. This matches the datasheet drawing, seen from the glass side with the leads towards the viewer [N1, page 2]
- The leads end 2.0 mm from the glass edge and are 6.0 +/- 1.0 mm long below the glass [N1, page 2]. The tube floats 5 mm above the board, so they have to be trimmed. The 3D model shows them trimmed to 2 mm [E]
- J2 and J3 hang on the tin wall. Their footprint `Jack_6.35mm_Neutrik_NRJ6HM-1_WirePads` has four wire holes at 2.54 mm pitch, 1.0 mm drill, in the order S, R, T, TN. Pitch and drill are our choice, not from the drawing [E]

## 3D models

Drawn by us in `hardware/3dshapes`. No manufacturer files, because the repository is public.

| Model | From the datasheet | Assumed [E] |
|---|---|---|
| `Nutube_6P1_floating` | glass 45 x 16 x 5.6, leads, window, 8 mm exhaust cap 0.7 thick, anodes [N1, page 2] | parts inside the glass, scaled from the drawing and Korg's photos |
| `Potentiometer_Bourns_TC33X-2_Vertical` | 3.0 x 3.8 x 1.2, terminals, cross slot [N5] | heights inside the part, scaled from the drawing |
| `Oscillator_SMD_Kyocera_KC2520Z-4Pin_2.5x2.0mm` | 2.5 x 2.0, pads, 0.8 maximum height [N13] | cap size, scaled from the drawing |

U15 uses KiCad's TQFN-16 model with a 1.6 mm pad. Only the pad on the underside differs from our footprint.

## Placement

In `hardware/humbug.kicad_pcb`, optimized on 2026-12-28, all on the top side, not routed.

- U13 is under the tube, next to the wire holes of the anodes. R27 and R28 are between them
- The guitar input runs in one line from J2 to U10: R14, C38, Q2, D3, R16
- RV1, RV2 and JP1 stand beside the tube or in the upper arm, so they can be reached with the tube fitted
- No parts are under the two tube supports

## Open

- Check with the real tube that the leads of pins 1 and 2 clear the jumper caps of JP2. JP2 now stands at x 161.75, which leaves about 0.5 mm on paper [E, calculated]. It cannot go more than about 0.1 mm further right, because its pads need 0.5 mm to the board edge behind the jacks
- Measure on the prototype: noise, bias spread, the mute through Q2. With JP1 fitted, the input of U10 sits near 0 V, below its 0.5 V minimum [N2]
- X5R capacitors in the signal path can add distortion at low frequencies and pick up vibration
- C38, CL10C103JA8NNNC: no stock at LCSC on 29 December 2026. A replacement must be C0G
- TME fields are empty for parts where no number was found or checked

## Sources

- N1: Korg Nutube 6P1 datasheet MBBZ-009-S05B, supplied by Alex, PDF pages 1, 2, 3, 6 and 7
- N2: OPA167x datasheet, https://www.ti.com/lit/ds/symlink/opa1678.pdf. Both parts are marked active in November 2026. The TL07xH figures are from https://www.ti.com/lit/ds/symlink/tl074h.pdf
- N3: Nexperia 2N7002, https://www.lcsc.com/datasheet/C65189.pdf
- N4: Nexperia BAV99, https://www.lcsc.com/datasheet/C2500.pdf
- N5: Bourns TC33, https://www.lcsc.com/datasheet/C719176.pdf
- N6: Neutrik drawing ST-NRJ6HM-1, https://www.neutrik.com/media/12016/download/st-nrj6hm-1.PDF
- N7: Korg Nutube guide, https://www.korgnutube.com/en/guide
- N8: https://www.analog.com/en/products/max97220a.html
- N9: MAX97220A to MAX97220E datasheet, https://www-cce.cldnet.analog.com/media/en/technical-documentation/data-sheets/MAX97220A-MAX97220E.pdf
- N10: https://www.ti.com/lit/ds/symlink/opa1622.pdf
- N11: https://www.ti.com/lit/ds/symlink/tpa6132a2.pdf
- N12: TAC5212 datasheet, `docs/codec.md` C1, section 6.5
- N13: Kyocera Clock Z-Series, PDF page 1, https://ele.kyocera.com/assets/products/crystal-device/clock_z_e.pdf

All were read as extracts, not whole datasheets.
