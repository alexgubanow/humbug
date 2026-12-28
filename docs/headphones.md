# Headphone amp, mix and recording feed

Schematic: `hardware/headphones.kicad_sch`, 2026-12-28. Marks as in `docs/design.md`.

## Signal path, one channel

```
TUBE -+- R40 10k - RV3 100k - U11 switch -+
      |                                   +-> U15 MAX97220A (R44 20k feedback) -> J3
      |  DAC_CLEAN - C56 - R42 20k -------+
      +- R36 47k / R37 10k -> ADC
```

## Choices

- **U15 mixes and drives the headphones.** It is a normal inverting amp, gain = -feedback / input resistor [H1], so each source needs only its own resistor
- **The tube path has a switch, U11.** The tube is the noisiest part of the device. Without the switch its noise would stay in the headphones even when the music goes around it, about 0.2 mV against 0.013 mV for the amp [E]. A clean Hi-Fi mode needs the switch
- **The switch sits where the signal is about 0 V.** TUBE can swing more than 10 Vpp, but both positions of U11 are at ground level: the amp input or ground. So a 3.3 V switch is enough, it adds almost no distortion, and C49 and C50 stay settled, so switching should not click [E]
- **One trimmer per channel** sets the level of the tube for guitar and Hi-Fi. USB loudness is the codec volume. Two single trimmers also correct the difference between the two triodes
- **Muted without firmware.** R49 and R50 hold the amp off and the tube path at ground. The firmware switches both on. After a reset or a power loss the sound is off again
- **The recording feed is taken before the trimmer**, so the headphone level does not change the recording

## Levels

| Item | Value |
|---|---|
| Clean path, DAC full scale 1 Vrms | 1 Vrms at the headphones, about 26 mW and 113 dB in the ATH-M50xBT [E] |
| Tube path gain | 0.18 to 2.0, that is -15 to +6 dB [E, calculated] |
| Hi-Fi through the tube, DAC full scale | 0.57 Vrms at TUBE, 0.10 to 1.1 Vrms at the headphones [E] |
| Guitar, 200 mVrms | about 0.77 Vrms at TUBE, 0.14 to 1.5 Vrms at the headphones [E] |
| Recording feed | -20 dB with the codec input set to 10k. Guitar at 200 mVrms gives about -22 dBFS [E] |
| Hardest possible tube swing, about 14.5 V peak | 1.45 V peak at the ADC input. Full scale is 1.41 V peak [E] |

**Loudness: start with RV3 and RV4 fully counterclockwise.** With a strong pedal and the trimmers fully up, the amp can deliver over 100 mW, about 120 dB.

## Values

- Feedback resistors may be 4.7k to 100k [H1]. 20k keeps the load on C49 at 10k or more from this path, and matches the datasheet test circuit [H1]
- C58 and C59, 47 pF, roll off above about 170 kHz, 0.06 dB at 20 kHz [E]. They are there because the switch adds about 20 pF at the amp input [H2]
- C56 and C57, 10 uF: corner about 0.8 Hz, so little of the signal is across the capacitor
- All loads together on C49 and C50 are 7.9k with the trimmer fully up: corner about 9 Hz, higher when the capacitor loses value at 15 V
- R36 to R39: -20 dB also protects the ADC, so it needs no clamp diodes. The codec pin allows -0.3 to 5.656 V [H3]. The feed is quiet, but the tube noise is still well above the noise of the ADC [E]
- C61, C62, C63: 1 uF on each supply pin. C65 flying, C64 on PVSS, 1 uF. C66 on BIAS, 0.1 uF [H1]
- IN+ of both channels goes to ground. The datasheet figure uses a resistor there [H1]
- U15 runs from +5V [D]. It takes 5.5 mA idle [H1], and about 50 mA more at 1 Vrms in both 38 ohm channels [E]

## Plug detection

The switch contact of J3 touches the tip while no plug is in. R46 keeps the tip near ground when the amp is off, because its outputs are then high impedance [H1].

| Plug | HP_DET |
|---|---|
| out | about 0.55 V, low |
| in | 3.3 V, high |

The low limit of the MCU pin is about 1.0 V at 3.3 V supply, from the formula given for NRST [H4]. Playing without a plug makes HP_DET move with the bass, so the firmware should mute first and then filter the signal.

## Signals to the MCU

| Signal | MCU pin | Meaning |
|---|---|---|
| HP_EN | PC1, 9 | High turns the headphone amp on |
| TUBE_EN | PC2, 10 | High connects the tube to the amp |
| HP_DET, input | PC3, 11 | High with a headphone plug in |

## Firmware

- Start-up: codec running and muted, wait until the supplies and coupling capacitors settle, then HP_EN high, wait 7 ms, turn-on takes 6.3 ms at most [H1], then unmute. Start with 3 s [E]: VMID on the Nutube sheet alone has a time constant of about 2.4 s. Measure the shortest silent delay
- TUBE_EN high in guitar mode and in Hi-Fi through the tube, low in clean Hi-Fi. It also stays low when the tube returns through the codec, see `docs/codec.md`
- Set HP_EN low before the codec outputs are switched on or off
- Set the codec input impedance to 10k (ADC_CHx_IMP = 01). The default is 5k [H3] and costs about 3 dB more
- The recording can be raised digitally in the codec or on the host

## Pins checked

| Part | Pins | Source |
|---|---|---|
| MAX97220A | 1 PVDD, 2 C1P, 3 PGND, 4 C1N, 5 PVSS, 6 SGND, 7 INR+, 8 INR-, 9 SVDD2, 10 OUTR, 11 BIAS, 12 OUTL, 13 SVDD, 14 INL-, 15 INL+, 16 SHDN, pad to PGND | H1, English and Japanese versions agree |
| TMUX1136DGS | 1 SEL1, 2 S1A, 3 GND, 4 S2A, 5 SEL2, 6 D2, 7 S2B, 8 VDD, 9 S1B, 10 D1. SEL high connects A | H2 |
| PJ-603 | as in `docs/nutube.md` | |
| TC33X-2-104E | same series as RV1, 3 is the clockwise end. Clockwise is louder | `docs/nutube.md` N5 |

- Footprint of U15: KiCad's TQFN-16 with a 1.23 mm pad, drawn for Maxim package T1633-5. The amp has T1633-4 [H1]. The pad of T1633-5 and T1633-4C is 0.95 to 1.25 mm, the plain T1633-4 row was not readable [H5]. **Check it before the layout**

## Sourcing

| Part | LCSC | Stock when checked |
|---|---|---|
| MAX97220AETE+T | C2682711 | 153 on 22 December 2026. Buy early |
| TMUX1136DGSR | C2673301 | not shown. TI lists the chip as active [H6] |
| TC33X-2-104E | C719186 | 6640 on 14 November 2026 |

TME numbers are empty where none was found or checked.

## Open

- Measure on the prototype: noise in all modes, pops at power-up, power-off and mode change, stability with a long headphone cable. The amp allows 470 pF of load [H1]
- J3 has no footprint yet, because the jack is not chosen. The choice must have a switch contact
- C61 to C63 add 3 uF behind the input filter, see the plug-in point in `docs/power.md`
- No extra ESD parts on the headphone jack. The ESD rating of the amp outputs was not found
- Tone control for guitar is not in the schematic. It could be done in firmware or left to the pedal

## Sources

- H1: MAX97220A to MAX97220E datasheet, https://www-cce.cldnet.analog.com/media/en/technical-documentation/data-sheets/MAX97220A-MAX97220E.pdf and https://www.analog.com/media/jp/technical-documentation/data-sheets/MAX97220A-MAX97220D_jp.pdf
- H2: TMUX1136 datasheet SCDS402B, https://edgeworker.ti.com/lit/gpn/tmux1136
- H3: TAC5212 datasheet, `docs/codec.md` C1, section 6.1 and table 7-12
- H4: CH32V30x datasheet, `docs/design.md` S1
- H5: Package drawing 21-0136, https://www-cce.cldnet.analog.com/media/en/package-pcb-resources/package/pkg_pdf/tqfn/21-0136.pdf
- H6: https://www.ti.com/product/tmux1136

H1, H2 and H5 were read as extracts, not as whole datasheets.
