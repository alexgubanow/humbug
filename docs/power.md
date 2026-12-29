# Power section

Schematic: `hardware/power.kicad_sch`, 2026-12-28. Marks as in `docs/design.md`.

## Rails

| Rail | From | Made by | Feeds |
|---|---|---|---|
| VBUS | USB-C | | U17 clamp, input filter |
| +5V | VBUS through FB1 | | both LDOs, boost, headphone amp |
| +3V3 | +5V | U7 TPS7A2033 | CH32V307, codec IOVDD, clocks, LED |
| +3.3VA | +5V | U6 TPS7A2033 | codec AVDD, Nutube filaments and grid bias, the switch on the headphone sheet |
| VBOOST, 30.4 V | +5V | U3 TPS61170, 1.2 MHz | Q1 only |
| +30VA, about 29 V [E] | VBOOST | Q1 with R7 and C14 as a filter | Nutube anodes and the op-amps on the Nutube sheet, 15 mA budget [E] |

## Why

- **30 V for the Nutube** [D]: Korg's own graph shows several times less distortion than at 12 V [P9]

| Input level | THD+N at 5 V | at 12 V | at 30 V |
|---|---|---|---|
| -20 dBu | 0.9% | 0.17% | 0.05% |
| -10 dBu | 4% | 1.4% | 0.35% |
| 0 dBu | 28% | 12% | 2.4% |

Values are read from the graph. The lowest point at 30 V is about 0.04% near -24 dBu.

- **One 5 V rail** [D]: the codec runs from 3.3 V, so no clean 5 V supply is needed. The CS4272 needed one, but it is obsolete
- **Why not 48 V** [D]: the Korg graph stops at 30 V. The worst-case anode power with 330k would be 1.75 mW, over the 1.7 mW limit [P9]. The grid needs a positive bias only below about 40 V [P9]. The TPS61170 would need two more diodes and two more capacitors [P1], and the transistor and capacitors a higher rating
- **Boost:** TPS61170 [D], fixed-frequency PWM at 1.2 MHz (1.0 to 1.5 MHz), up to 38 V out, 0.96 A minimum switch limit, 40 ns minimum on-time [P1]. The load is about 10.5 mA [E] and gives pulses of about 0.44 us with 10 uH [E], so it should skip pulses only below about 0.1 mA [E]. The XL6107 needs three parts fewer but reaches only 32 V, and its datasheet gives no minimum on-time or minimum switch limit

## Values

- VBOOST = 1.229 x (1 + 237k / 10k) = 30.4 V, worst case about 31.6 V with FB and 1% resistor tolerance. Limits: 38 V output, 40 V on SW [P1]
- Duty cycle is about 84% from 5 V in continuous mode [E]. The limit is 90% minimum [P1]
- The datasheet promises 150 mA at 24 V from 5 V [P1]. The budget here is 15 mA
- R4 and C8 are the 10k and 680 pF recommended for many applications [P1]. Check the step response on the prototype
- D1 is the diode recommended in the datasheet [P1]. It has a 40 V rating
- L1 is 10 uH, the recommended range is 10 to 22 uH [P1]. C9 and C10 are 2.2 uF, 50 V each, because ceramic capacitors lose much of their value at 30 V [E]. The datasheet wants 1 to 10 uF at the output [P1]
- Q1 is a BC847C, 45 V [P6]. R7 with C14 filters below about 1.5 Hz, higher once C14 loses value at 30 V [E]
- Anode load must stay at about 150k or more at 30 V. The worst-case anode power is V^2 / 4R, which is 0.7 mW with 330k, and the limit is 1.7 mW [P9]

## Current estimate [E]

| Load | At the rail | At USB |
|---|---|---|
| +3V3: MCU 22.4 mA typ [P7], clocks, USB PHY unknown | 65 mA | 65 mA |
| +3.3VA: codec 28.5 mA with ADC, DAC and PLL on [P8], filaments 34 mA | 63 mA | 63 mA |
| +5V: headphone amp, both channels at 1 Vrms into 38 ohm, see `docs/headphones.md` | 55 mA | 55 mA |
| +30VA, full budget | 15 mA | 120 mA |
| **Total** | | **about 305 mA** |

## Pins checked

| Part | Pins | Source |
|---|---|---|
| TPS61170DRV | 1 FB, 2 COMP, 3 GND, 4 SW, 5 CTRL, 6 VIN, pad GND | P1 |
| TPS7A2033PDBVR | 1 IN, 2 GND, 3 EN, 4 NC, 5 OUT | P3 |
| USBLC6-2SC6 | 1 and 6 I/O1, 2 GND, 3 and 4 I/O2, 5 VBUS | P4 |
| BC847C | 1 B, 2 E, 3 C | P6 |
| USB4105 | A1 A12 B1 B12 GND, A4 A9 B4 B9 VBUS, A5 CC1, B5 CC2, A6 B6 D+, A7 B7 D- | P5 |

## Placement

In `hardware/humbug.kicad_pcb`, optimized on 2026-12-28, all on the top side, not routed.

- The boost sits at the bottom left, away from the Nutube. The loop U3, D1, C9 is about 6 mm between pads, because it switches fast [P1, section 11]. L1 is next to D1
- U7 sits next to the CH32V307, U6 next to the codec and Y1
- FB1, R3 and C2 are next to J1
- U3 uses a footprint drawn from the land pattern and stencil in the datasheet [P1, PDF pages 35 and 36]. The KiCad one has shorter pads
- Footprints checked against drawings: J1 [P5], L1 against the SRN4018 sheet, https://www.farnell.com/datasheets/4825185.pdf, assuming the SRN4018TA has the same pads [E], D1 against the onsemi values
- Not checked against package drawings yet: Q1, U17

## Open

- No TME number found or checked for the TPS61170DRVR, MBR0540T1G, SRN4018TA-100M, 237k, 10k, 680 pF, 1 ohm and 2.2 uF 50 V parts. Their TME field is empty
- LCSC stock when checked: the USB4105 page said out of stock. The TPS61170DRVR had 31130
- Measure +30VA noise in the audio band on the prototype
- USB allows 10 uF at plug-in. The input has 9.9 uF nominal, plus 3 uF at the headphone amp behind FB1, plus the boost output that charges through L1 and D1. Confirm with the iPhone
- No fuse on VBUS, and +30VA is not short-circuit proof. With the boost off, +5V still reaches +30VA through L1 and D1
- The guitar and Nutube op-amps take 10.1 mA typical, 12.6 mA at most, of the 15 mA +30VA budget, see `docs/nutube.md`. The base current of Q1 through R7 then costs up to about 1.4 V, so +30VA is 28 to 29 V [E].

## Sources

- P1: TPS61170 datasheet SLVS789D, https://www.ti.com/lit/ds/symlink/tps61170.pdf
- P2: https://www.ti.com/lit/gpn/TPS61040
- P3: https://www.ti.com/lit/gpn/TPS7A20
- P4: https://www.st.com/resource/en/datasheet/usblc6-2.pdf
- P5: https://www.farnell.com/cad/3307614.pdf
- P6: BC847 series, Nexperia, https://sy-dep-epc-lpc.web.cern.ch/components/datasheets/epc-lpc%20(converters)/BC847_NPN%20BJT_Nexperia.pdf
- P7: CH32V30x datasheet V3.9, table 4-6, 144 MHz, peripherals on, `docs/design.md` S1
- P8: TAC5212 datasheet, section 6.5, `docs/design.md` S5
- P9: Korg Nutube 6P1 datasheet MBBZ-009-S05B, PDF pages 1, 6 and 7, supplied by Alex

All were read as extracts, not whole datasheets. Check package drawings before the layout.
