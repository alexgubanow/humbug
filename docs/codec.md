# Codec section

Schematic: `hardware/codec.kicad_sch`, 2026-12-28. Marks as in `docs/design.md`.

## Choices

- **One 24.576 MHz oscillator.** As clock master the TAC5212 makes both the 48 kHz and the 44.1 kHz families from it through its PLL [C1, C2]. Its register accepts only 12, 12.288, 13, 16, 19.2, 19.68, 24 or 24.576 MHz in this mode [C1], so 22.5792 MHz is not even on the list
- **Single-ended inputs and outputs.** Differential is better on paper, but every channel would need an op-amp to convert it, and the tube limits the result anyway: about 0.04% THD+N at best, which is -68 dB, see `docs/power.md`

| TAC5212 at 3.3 V [C1] | Differential | Single-ended |
|---|---|---|
| ADC dynamic range, AC-coupled | 119 dB | 110 dB |
| ADC THD+N, AC-coupled, -1 dBFS | -98 dB | -96 dB |
| DAC dynamic range | 120 dB | 111 dB |
| DAC THD+N | -104 dB | -94 dB, headphone load |
| Full scale | 2 Vrms | 1 Vrms |

- **Separate outputs for the tube and the clean path.** Each output pin can be an independent single-ended output with its own volume [C1]. OUT1P and OUT2P feed the tube, OUT1M and OUT2M carry the clean backing track. This saves the analog switch, see `docs/nutube.md`
- **Clock off until the firmware asks for it.** The digital inputs must not toggle while the supplies come up [C1]. R10 holds the oscillator in standby, and CLK_EN starts it

## Why the TAC5212

Compared again on 2026-12-28, for the 24-bit / 96 kHz target. Dynamic range is for differential signals.

| Codec | ADC / DAC dynamic range | Fit |
|---|---|---|
| CS4282P [C5] | 123 / 129 dB | Best on paper. Needs op-amps at the DAC outputs [C6], and has one stereo output instead of our two |
| **TAC5212** [C1] | 119 / 120 dB | Four single-ended outputs, no op-amps |
| AK4558 [C7] | 108 / 108 dB | One stereo output |

The better DAC would not be heard: the clean path is limited to about 98 dB by the headphone amp stage at 1 Vrms, and the tube path to about 73 dB [E].

## Tube return through the codec

**Plan: test this first on the prototype** [E]. It needs no change to the schematic.

```
Hi-Fi:   USB -> OUT1P, OUT2P -> tube -> ADC -> loopback mixer -> OUT1M, OUT2M -> U15 -> phones
Guitar:  guitar -> tube -> ADC -> loopback mixer -> OUT1M, OUT2M -> U15 -> phones
                                       USB mixed in --^
```

- **Why:** the volume then acts after the tube, so tube noise drops together with the music. On the direct path it stays constant, 20 to 41 dB SPL in the ATH-M50xBT depending on the trimmers [E, calculated]
- The loopback mixer can send either ADC channel to any of the four outputs, and mixes it with the USB signal [C1, C8]
- Both jumpers of JP2 are in the off position, so the direct path is off. That path stays as the fallback
- **Delay:** 0.14 ms with the low-latency filters and 0.35 ms with the linear phase filters at 96 kHz, from their group delays [C1]. Other delays inside the codec are not included
- **Level:** Hi-Fi at DAC full scale returns at about -25 dBFS, because of the -20 dB feed. The loopback is taken before the ADC volume control [C8], so the gain has to come from the volume of OUT1M and OUT2M. About +15 dB gives 103 dB SPL at full scale [E]. The USB signal in the guitar mode has to be lowered in the mixer by the same amount
- **Tone control:** only the ADC biquad filters are in this path, the DAC ones sit before the loopback mixer [C8]. They would also change the recording

| Setting | Register [C1, C8] |
|---|---|
| Mixers on: DAC ASI, side chain, loopback | page 1, 0x2C = 0xD0 |
| OUT1P and OUT1M independent, also OUT2P and OUT2M | page 0, OUT1x_CFG = 1, OUT2x_CFG = 1 |
| Tube left to OUT1M | page 17, 0x58 = 0x40, 0x59 = 0x00 |
| Tube right to OUT2M | page 17, 0x64 = 0x40, 0x65 = 0x00 |
| Hi-Fi, USB left to OUT1P, right to OUT2P | page 17, 0x0A and 0x16 = 0x40 |
| Guitar, USB left to OUT1M, right to OUT2M | page 17, 0x08 and 0x14, lowered as above |

In this output mode LDAC is OUT1P, RDAC is OUT1M, LDAC2 is OUT2P and RDAC2 is OUT2M [C8]. Set every unused mixer coefficient to 0, because some are on after reset.

**Main risk:** the datasheet supports all of this up to 48 kHz. Above that it limits the number of channels, filters and mixers used at once [C1]. The report with the exact limits could not be downloaded. If two inputs, four outputs and the loopback do not work together at 96 kHz, this mode runs at 48 kHz.

## 192 kHz

Not a target since 2026-12-28, see `docs/design.md`. Kept for reference.

Stereo in plus stereo out at 192 kHz works in TI's own measurements [C4, table 2-2]: two channels, ADC and DAC both on, PLL on, 32-bit words, BCLK at 64 x FSYNC. Single-ended line out with linear phase filters gave 110.6 dB DAC dynamic range and 25.1 mA from 3.3 V.

- The biquad filters were off in that test, so the firmware must turn them off: ADC_DSP_BQ_CFG = 0 and DAC_DSP_BQ_CFG = 0 [C1]. The design does not need them
- BCLK is 12.288 MHz

## Values

| Pin | Capacitors | Source |
|---|---|---|
| AVDD | 10 uF + 0.1 uF | C1, figure 9-1 |
| IOVDD | 10 uF + 0.1 uF | C1, figure 9-1 |
| DREG | 10 uF + 0.1 uF | C1, figure 9-1 |
| VREF | 1 uF, which is also the minimum | C1, figure 9-1 and section 7.3.5 |
| MICBIAS | none, not used and off by default | C1, section 7.3.6 |

- C23 to C26 are 2.2 uF. With the 5.5k input impedance the corner is 13 Hz, with 11k it is 6.6 Hz. The recording feed in `docs/headphones.md` expects 11k, the 10k setting. INxM must reach ground through its own capacitor when AC-coupled [C1]. Above 1 uF the quick-charge time (INCAP_QCHG) must be raised [C1]
- R8 and R9 are 5.1k, the value already used on the power sheet. At 400 kHz the bus may have about 69 pF. The 1k in TI's figure would draw 3.3 mA, over the 3 mA the pin is rated for in fast mode [C1]
- C27 is 0.1 uF. Kyocera asks for a 0.01 uF high-frequency capacitor next to the oscillator [C3]
- R10 is 5.1k. Kyocera does not give the strength of the pull-up inside the oscillator, so measure that pin 1 stays below 1 V [E]
- Oscillator edges are 2.5 ns at most at 3.3 V [C3]. The codec needs less than 5 ns [C1]
- ADDR to ground gives I2C address 0x50, 7-bit [C1]
- DAC full scale is 1 Vrms or +2.2 dBu, and `hardware/nutube.kicad_sch` takes off 21.8 dB in front of the tube

## Firmware

- Order: supplies up, wait 2 ms, CLK_EN high, wait 5 ms for the oscillator [C3], then configure over I2C
- Clock input on GPI1: GPI1_CFG = 1, CCLK_SEL = 3, CCLK_FREQ_SEL = 7, CLK_SRC_SEL = 4, PASI_CNT_CFG = 1, FS_MODE = 0 for 48 kHz and 1 for 44.1 kHz [C1, C2]
- The codec allows a BCLK of up to 24.576 MHz as master [C1]
- DAC volume is 0 dB after reset, 0 is mute, 1 is -100 dB, 201 is 0 dB [C1]

## Pins and footprint checked

- All 24 pins, the four corner pads and the thermal pad against C1, table 5-1
- **The package is RGE0024R, which has four extra ground pads in the corners, A1 to A4.** KiCad has only the versions without them, so the footprint in `hardware/humbug.pretty` is drawn from C1, PDF pages 243 to 245
- KC2520Z: 1 standby, 2 GND, 3 output, 4 VCC [C3]

## Sourcing

- Oscillator KC2520Z24.5760C1KX00: Farnell UK stock 629, order code 4293681. No LCSC or TME number found, so both fields are empty
- TAC5212IRGER: no TME number found
- Capacitors and resistors: LCSC and TME numbers are filled in

## Open

- Confirm 96 kHz in both directions on the prototype with the codec as clock master
- Tube return through the codec at 96 kHz: channel limits, noise, delay and tone control filters, see above
- Jitter and noise at 44.1 kHz from the 24.576 MHz clock: measure on the prototype
- The 10 uF capacitors behind the two LDOs add to the plug-in charge, see the USB point in `docs/power.md`

## Placement

In `hardware/humbug.kicad_pcb`, optimized on 2026-12-28, all on the top side, not routed.

- U2 sits between the CH32V307 and the Nutube, so no digital part is under the tube
- The digital pins face left and up, the analog pins right and down
- The capacitors of AVDD, DREG, IOVDD and VREF are the closest parts, as the datasheet asks [C1, section 9.4.1]
- Y1 is above U2. U6 is above Y1

## Sources

- C1: TAC5212 datasheet SLASF23A, https://www.ti.com/lit/ds/symlink/tac5212.pdf
- C2: TI application note SLAAEG6A, sections 3.3 and 3.4, https://www.ti.com/lit/an/slaaeg6a/slaaeg6a.pdf
- C3: Kyocera KC2520Z C1KX00 specification, 25 MHz version, https://ele.kyocera.com/assets/products/crystal-device/specification/KC2520Z25.0000C1KX00_e.pdf
- C4: TI application note SBAA611, https://www.ti.com/lit/pdf/SBAA611
- C5: https://cirrus.com/products/cs4282p
- C6: CS4282P evaluation board guide, https://statics.cirrus.com/pubs/manual/CDB-DC4282P-CODEC_User_Guide.pdf
- C7: https://azcus.digikey.com/en/products/detail/asahi-kasei-microdevices-akm/AK4558EN/5322945
- C8: TI application note SLAAER9, digital channel mixers, https://www.ti.com/lit/pdf/slaaer9

All were read as extracts, not whole datasheets.
