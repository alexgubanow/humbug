# ampermint design

Source of truth for the project. Every fact is marked:

- **[D]** decided
- **[S]** checked in a source, see the list at the end
- **[E]** estimate or assumption, confirm before relying on it
- **[O]** open question

Update this file whenever a decision changes.

## 1. Purpose [D]

A closed Altoids tin that works as a headphone amp, a guitar practice amp and a USB audio interface, with a Korg Nutube 6P1 in the signal path. Two units will be built from one board design.

- Plug in a guitar, headphones and USB-C, and play
- USB-C carries power and audio in both directions
- Must work as a plain amp from a charger, with no USB host
- Hosts: Windows, macOS, Linux, Android and USB-C iPhones, no custom driver
- Audio target: 24-bit / 192 kHz, stereo out and stereo in

## 2. Modes [D]

| | Hi-Fi | Guitar clean | Guitar drive |
|---|---|---|---|
| Source | USB playback, stereo | Guitar, mono | Guitar, mono |
| Nutube | One triode per channel | Both triodes in series | Both in series, more gain |
| USB playback | Through the tube | Mixed in clean after the tube | Mixed in clean after the tube |
| USB recording | None | Guitar after the tube | Guitar after the tube |
| Encoder light | White / cyan | Green | Amber |

- Drive amount is an internal trimmer, set once
- Analog switches need pull resistors so the box starts in a working mode before firmware runs

## 3. Enclosure

- Base, outside, measured: 93.5 x 58.5 x 20.6 mm [D]
- Height with the lid closed 21 mm; lid edge to bottom 13.26 mm, measured [D]
- Flat width, measured: short walls 34 mm, long walls 69 mm. Both give a 12.25 mm outside corner radius [D]
- Opening through the rim 90.30 x 55.60 mm; depth from the floor to the underside of the rim 19 mm; rim 1.7 mm, measured [D]
- Lid: plain, no window, bonded to ground with a spring contact or conductive tape [D]
- **Left short wall:** USB-C only, centred [D]
- **Right short wall:** 6.35 mm guitar jack and 3.5 mm headphone jack, centred and evenly spaced: holes 9.75 mm either side of the middle, both 7.5 mm above the bottom [D]
- **Inside, on the board:** encoder with RGB light and level pot, both vertical, with real knobs. Open the lid to adjust; they are rarely changed [D]
- A 6.35 mm jack was tested in the tin and fits. Its part number is not recorded [O]

A placement study found that everything **fits with changes**: see `docs/feasibility.md`, with parts in `docs/parts-fit.md`. Width and depth are fine. The tight spot is height: nuts must stay below the lid edge at 13.26 mm, and the 6.35 mm jack nut clears it by only 0.26 mm. **This is the main mechanical risk.**

Mechanical rules:

- Bolt the 6.35 mm jack to the tin wall with its own nut. Do not let solder joints take cable force
- The Nutube lies across the middle of the tin and floats above the board on soft end supports, because it picks up vibration. It connects by thin flexible wires, never directly to the board [D]
- Use the space below the tube for its own buffers and small parts [D]
- The two knobs stand on either side of the tube, on one line [D]
- Insulate the board from the tin floor

## 4. Signal flow [D]

```
guitar -> JFET buffer (1 Mohm) -+
                                +-> mode switch -> Nutube -> tone / mix -> level pot -> headphone amp -> phones
USB <-> CH32V305 <-> CS4272 DAC +                    |            ^
                         |                           |            |
                         +--- backing track, clean --|------------+
                         ADC <--- guitar after tube -+
```

## 5. Controls [D]

- **Encoder:** USB playback level, synced with the host volume. Push for mode. RGB shows mode and state
- **Pot:** level of the analog path, works without a USB host. Needs two gangs for stereo
- Both knobs are inside the tin. The light is only visible with the lid open. No flat thumbwheels
- No display, no battery, no aux input, no line out
- LED states: slow breathing = no host, slow blink = muted, red flash = clipping
- Drive the LEDs with DC or PWM well above 20 kHz

## 6. USB bridge: CH32V305RBT6 [D]

| Item | Value |
|---|---|
| Package | LQFP-64M, 10 x 10 mm body, 0.5 mm pitch [S1] |
| LCSC | C5187529 |
| Memory | 128 KB flash, 32 KB SRAM [S1] |
| Supply | 2.4 to 3.6 V [S1] |
| USB | High-speed 480 Mbps with built-in PHY [S1] |
| I2S | Two ports, shared with SPI2 and SPI3 [S1] |

| Signal | Pin | Number [S1] |
|---|---|---|
| USB HS D- | PB6 | 58 |
| USB HS D+ | PB7 | 59 |
| I2S2 WS / CK / SD / MCK | PB12 / PB13 / PB15 / PC6 | 33 / 34 / 36 / 37 |
| I2S3 WS / CK / SD / MCK | PA15 / PB3 / PB5 / PC7 | 50 / 55 / 57 / 38 |

- The I2S mode register offers slave transmit, slave receive, master transmit or master receive, one role per port [S2]. **Plan on two ports:** I2S2 for one direction and I2S3 for the other, both slaves on the same LRCK and SCLK
- None of the pins above clash with each other
- 16, 24 and 32-bit data lengths are supported [S2]
- Crystal frequency needed for the USB HS PHY: read the clock chapter of the reference manual [O]

RAM budget at 192 kHz, stereo, 4-byte slots: 1,536 bytes per ms each way. Two 4 ms rings take about 12 KB, plus under 1 KB for packets.

### Evidence that this works

- `ch32-hal` (Rust) pull request 229 adds isochronous endpoints on the high-speed port. It reports UAC2 tested at 44.1 to 192 kHz in both directions on a CH32V307 [S3]
- `ImLaPiGe/CH32V307-USBHS-Audio` (C) does asynchronous playback to an I2S DAC plus an I2S ADC, at 48 / 96 / 192 / 384 kHz [S4]

Both use the CH32V307, which has more RAM. Neither has been run on the 32 KB CH32V305RBT6 by us, and iPhone support is untested [O].

Firmware language is not decided. Rust with `ch32-hal` is the proposal; C is the fallback.

### USB audio rules

- USB Audio Class 2.0, asynchronous, high speed
- Explicit or implicit feedback: choose during the prototype [O]
- Volume and mute control exposed, unique serial number per unit

## 7. Codec: CS4272 [D]

28-pin TSSOP, 9.7 x 4.4 mm body, 0.65 mm pitch [S5]

| Supply | Range | Typical current [S5] |
|---|---|---|
| VA | 4.75 to 5.25 V | 45 mA |
| VD | 3.1 to 5.25 V | about 24 mA at 3.3 V |
| VL | 2.37 to 5.25 V | |

Pins, software mode [S5]: 1 XTI, 2 XTO, 3 MCLK, 4 LRCK, 5 SCLK, 6 SDOUT, 7 SDIN, 8 DGND, 9 VD, 10 VL, 11 SCL, 12 SDA, 13 AD0, 14 RST, 15 VCOM, 16 AINA-, 17 AINA+, 18 AINB+, 19 AINB-, 20 VA, 21 AGND, 22 FILT+, 23 AMUTEC, 24 AOUTA-, 25 AOUTA+, 26 AOUTB+, 27 AOUTB-, 28 BMUTEC

- Analog inputs and outputs are differential: about 5.6 Vpp in and 4.8 Vpp out at full scale with VA = 5 V [S5]
- LRCK and SCLK are shared by the ADC and DAC, so both run at one rate

### Clocking

- CS4272 is clock master [D]
- Two oscillators, 24.576 MHz (48k family) and 22.5792 MHz (44.1k family), selected by firmware [D]
- **Control-port (I2C) mode is mandatory.** At 192 kHz with a 24.576 MHz input clock the ratio is 128. In control-port mode this gives SCLK = 64 x Fs, enough for 24-bit. Stand-alone master mode with an external clock gives only 32 x Fs, which is 16 bits per channel [S5]
- After reset, write 03h to register 07h within 10 ms, load the registers, then clear PDN [S5]

## 8. Nutube 6P1 [D]

| Item | Value |
|---|---|
| Size | 45 x 16 x 5.6 mm without pins [S6] |
| Filament | 0.7 V, 17 mA per triode. **Do not exceed, it burns out** [S7] |
| Anode supply | 5 to 80 V, 12 V typical [S7] |
| Anode load | 100k to 330k [S7] |
| Grid bias | 2 to 3 V at 12 V, through 10k to 33k, trimmer per triode [S7] |
| Gain | 14 dB per triode at 12 V, 17 dB at 30 V [S7] |

Pins [S7]: 1-2 F1, 4 G1, 7 A1, 8 GND, 9 F2, 10 A2, 14 G2, 16-17 F3. The others have no pin.

- The low grid resistance loads the source, so each grid needs a buffer in front
- The anode is high impedance, so each anode needs a high-impedance buffer after it
- Series resistor from 3.3 V: (3.3 - 0.7) / 0.017 = about 150 ohm per filament. Verify by measurement

## 9. Power

- USB-C 5 V only, 5.1k on each CC pin, ESD protection [D]
- Ferrite and LC input filter, separate LDOs for digital and analog [D]
- **5 V for the codec:** VA needs at least 4.75 V and USB voltage can be lower at the device. Use a small boost to about 5.5 to 6 V and a low-noise 5.0 V LDO, or show that a simpler supply is safe [O]
- Nutube anode: 12 V or more, boosted and well filtered. It could share a converter with the codec supply [O]
- Total current: about 200 to 250 mA [E]
- iPhone accessory power limit and USB power limits before enumeration: recheck against Apple and USB documents [O]

## 10. Analog blocks, not designed yet [O]

- Guitar input: 1 Mohm, JFET buffer, input protection
- Nutube stage based on the Korg application notes and the Korg HA-S reference design published on RS DesignSpark
- Mode switching with low-distortion analog switches
- Simple tone control for guitar modes
- Differential to single-ended conversion after the DAC, and the reverse before the ADC
- Headphone amp for loads from about 32 ohm. Reference headphones: Audio-Technica ATH-M50xBT, 38 ohm, 99 dB/mW, wired

## 11. PCB [D]

- One 4-layer board, parts on both sides, 0402 passives
- Digital at the left end near USB-C, analog along the rest, headphone return kept away from the guitar input and the Nutube
- One solid ground plane with careful placement is the starting point. Do not split it without a reason
- The Nutube floats 5 mm above the board, with only analog parts on the top side below it. Its top is 10.6 mm above the board, which leaves 6 mm to the lid [E]

Rough area needed: digital 600 to 800, analog 500 to 700, power 150 to 250 mm2, out of about 4,300 mm2 per side before corners and wall parts [E].

## 12. Open questions, most important first

1. Does the lid close over the real 6.35 mm jack and its nut? Only 0.26 mm on paper
2. Can the board be tilted in past the rim, and does a USB-C plug latch fully?
3. Which 6.35 mm jack was tested?
4. Tube support: which material and shape? Confirm stock of the Bourns PEL12T-4216F-S1024 and PTV112-4415A-A103
5. Clean 5 V supply for the codec
6. USB high-speed crystal frequency
7. UAC2 in both directions on the 32 KB CH32V305RBT6, then on an iPhone

If it does not fit, try in this order: a smaller jack or pot, the headphone jack on the left wall, the pot as a side-adjust or thumbwheel type, a second small board for the wall parts, then a bigger tin.

## 13. Dropped ideas

Battery (AAA or LiPo), aux jack, line out, OLED, lid window, VFD power light, XMOS, FPGA, STM32F723 (out of stock), CH32V307 (out of stock), one-chip USB codecs (full speed only)

## 14. Sources

- S1: CH32V303/305/307/317 datasheet V3.9, https://ch32-riscv-ug.github.io/CH32V307/datasheet_en/CH32V20x_30xDS0.PDF
- S2: CH32FV2x_V3x reference manual, SPI/I2S registers (chapter 20), https://ch32-riscv-ug.github.io/CH32V307/datasheet_en/CH32FV2x_V3xRM.PDF
- S3: https://github.com/ch32-rs/ch32-hal/pull/229
- S4: https://github.com/ImLaPiGe/CH32V307-USBHS-Audio
- S5: CS4272 datasheet DS593F2, https://statics.cirrus.com/pubs/proDatasheet/CS4272_F2.pdf
- S6: RS product page for the Nutube 6P1
- S7: Korg Nutube guide, https://www.korgnutube.com/en/guide

Nutube source: retroamplis.com (Spain), EUR 59.90 including VAT when checked in December 2026. Buy one spare.
