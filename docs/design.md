# Humbug design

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
- Audio target: 24-bit at 44.1, 48 and 96 kHz, stereo out and stereo in. 192 kHz is not a target: it would exceed the I2S rating of the USB chip, and the tube and the headphones cannot show a difference

## 2. Modes [D]

| | Hi-Fi | Guitar |
|---|---|---|
| Selected by | Guitar jack empty | Guitar cable plugged in |
| Source | USB playback, stereo | Guitar, mono |
| Nutube | One triode per channel | One triode per channel, guitar feeds both |
| USB playback | Through the tube. The firmware can also offer a clean mode around it, with the tube switched off | Mixed in clean after the tube |
| USB recording | None | Guitar after the tube |

- A jumper forces Hi-Fi with the guitar still plugged in. No jumper means automatic [D]
- Drive is not in this box. It moves to a separate drive box, see section 5a [D]
- Mode selection must work before firmware runs: use the jack contact, the jumper and pull resistors

## 3. Enclosure

- Base, outside, measured: 93.5 x 58.5 x 20.6 mm [D]
- Height with the lid closed 21 mm; lid edge to bottom 13.26 mm, measured [D]
- Flat width, measured: short walls 34 mm, long walls 69 mm. Both give a 12.25 mm outside corner radius [D]
- Opening through the rim 90.30 x 55.60 mm; depth from the floor to the underside of the rim 19 mm; rim 1.7 mm, measured [D]
- Lid: plain, no window, bonded to ground with a spring contact or conductive tape [D]
- **Left short wall:** USB-C only, centred [D]
- **Right short wall:** two 6.35 mm jacks, guitar and headphones, both with plug detection [D]. Holes 8.75 mm either side of the middle and 6.63 mm above the bottom [E], for the NRJ6HM-1
- **Inside, on the board:** no knobs. The Hi-Fi jumper JP1, two set-once jumpers on JP2, set-once trimmers and a small status LED [D]
- A 6.35 mm jack was tested in the tin and fits. Its part number is not recorded [O]

Everything **fits**, with the Neutrik NRJ6HM-1 for both jacks: see `docs/feasibility.md`, with parts in `docs/parts-fit.md`.

**The lid is not cut or ground [D].** Jacks, nuts and the USB plug body have to stay below the lid edge, 13.26 above the bottom.

Mechanical rules:

- The board sits on 3D printed rails, not on the bottom of the tin [D]. The rails also have to stop it from sliding when the USB plug goes in
- The board is U-shaped. It ends at the back of the jacks and has an arm on each side of them. The jacks hang on the wall and connect with short wires, so cable force does not reach the board [D]
- USB-C and the jacks are each centred on their own wall [D]. That is the middle of the wall below the lid edge, 6.63 above the bottom [E]. Checked in a 3D model with the NRJ6HM-1, without collisions:
  - Board from 3.4 to 5.0 above the bottom, tube top at 15.6 [E, calculated]
  - Jack holes 8.75 either side of the middle, pins up, nuts with a flat side up. The nuts end 0.28 below the lid edge. With a corner up they would overlap it by 0.7, so set the angle with a thin washer [E, calculated]
  - A plug body 15 thick reaches 0.9 below the tin, so the tin needs feet [E, calculated]
  - Each jack ends flush with the outside of its nut, 2.5 outside the tin [D]. A printed spacer 5.45 thick sits between the jack bodies and the wall [E, calculated]. The nut then holds only on the end of the thread, test it on a real jack [O]
  - The USB-C shell is flush with the outside of the tin [D], in a hole just larger than the shell. The board edge stays 0.8 behind it
  - Jacks and spacer go in first, then the board, tilted. Checked as a side cut only [E]
- Bolt both 6.35 mm jacks to the tin wall with their own nuts. Do not let solder joints take cable force
- The Nutube lies across the middle of the tin and floats above the board on soft end supports, because it picks up vibration. It connects by thin flexible wires, never directly to the board [D]
- Use the space below the tube for its own buffers and small parts [D]
- Insulate the board from the tin floor

## 4. Signal flow [D]

```
guitar -> FET buffer (1 Mohm) --+
 (or drive box)                 +-> resistor mix -> Nutube -> level trim / mix -> headphone amp -> phones
USB <-> CH32V307 <-> TAC5212 DAC+                    |            ^
                         |                           |            |
                         +--- backing track, clean --|------------+
                         ADC <--- guitar after tube -+
```

## 5. Controls [D]

- **No encoder and no level pot**
- **USB level:** host volume, applied in the TAC5212 (27 to -100 dB in 0.5 dB steps, over I2C) [S11]. Do not use the range above 0 dB, except for the tube return in `docs/codec.md`
- **Guitar level:** the guitar's own volume, or the drive box level. An internal set-once trimmer per channel, after the tube and before the USB mix, matches it to the headphones. See `docs/headphones.md`
- **Hi-Fi level:** the same trimmers, plus the codec volume
- **To test first:** sending the tube signal back through the codec, so that one volume control acts after the tube. See `docs/codec.md` [E]
- The TAC5212 volume defaults to 0 dB [S11]. **Firmware must start muted, then come up at a low level**
- **Plug detection:** a mono plug shorts ring to sleeve in a stereo jack, which is enough for the guitar. Headphone plugs are stereo, so that jack needs a real switch contact
- **Status LED:** no host, muted, clipping. Drive it with DC or PWM well above 20 kHz
- No display, no battery, no aux input, no line out

## 5a. Drive box, separate project [D]

- Guitar -> drive box -> Humbug. Any good classic circuit, not based on the Nutube. A normal pedal works in its place
- It has its own drive and level controls, so full drive works at low volume
- Own 9 V supply: battery or a standard 9 V pedal supply. No USB-C and no power from Humbug
- Stereo input jack, so the battery is connected only while the guitar is plugged in

## 6. USB bridge: CH32V307RCT6 [D]

Chosen over the CH32V305RBT6 for its RAM. The CH32V305RBT6 (LCSC C5187529, 128 KB flash, 32 KB SRAM) is the backup: same package, same 64 pins [S1, section 3.1].

| Item | Value |
|---|---|
| Package | LQFP-64M, 10 x 10 mm body, 0.5 mm pitch [S1] |
| LCSC | C2988083 |
| Memory | 256 KB flash, 64 KB SRAM by default, can be set to 192 KB flash, 128 KB SRAM [S1] |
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
- **The I2S clock is rated for 8 MHz at most, and 192 kHz with 32-bit slots needs 12.288 MHz** [S1, table 4-29]. The 96 kHz target needs 6.144 MHz, which is within the rating. The sheet is still wired so that SPI2, rated for 72 MHz, can take over, see `docs/usb.md`
- Drawn in `hardware/usb.kicad_sch`. Pins, values, reasons and open points are in `docs/usb.md`
- 16, 24 and 32-bit data lengths are supported [S2]
- Crystal: 8 MHz [D]. The USB PHY accepts 3, 4, 5 or 8 MHz [S2, RCC_CFGR2]

RAM budget at 96 kHz, stereo, 4-byte slots: 768 bytes per ms each way. Two 4 ms rings take about 6 KB, plus under 1 KB for packets.

### Evidence that this works

- `ch32-hal` (Rust) pull request 229 adds isochronous endpoints on the high-speed port. It reports UAC2 tested at 44.1 to 192 kHz in both directions on a CH32V307 [S3]
- `ImLaPiGe/CH32V307-USBHS-Audio` (C) does asynchronous playback to an I2S DAC plus an I2S ADC, at 48 / 96 / 192 / 384 kHz [S4]

Both use the CH32V307. We have not run either yet, and iPhone support is untested [O].

Firmware language is not decided. Rust with `ch32-hal` is the proposal; C is the fallback.

### USB audio rules

- USB Audio Class 2.0, asynchronous, high speed
- Explicit or implicit feedback: choose during the prototype [O]
- Volume and mute control exposed, unique serial number per unit

## 7. Codec: TAC5212 [D]

Texas Instruments TAC5212IRGER, 24-pin VQFN, 4 x 4 mm, with a thermal pad that is its ground [S5]. It replaced the CS4272, which is obsolete. Stock is thin and the lead time is 26 weeks, so buy early: on 28 December 2026 LCSC C44853694 had none in its own stock, but listed 13,544 sourced from Texas Instruments, 14 to 17 business days, USD 9.06 for one.

| Supply | Range | Typical current [S5] |
|---|---|---|
| AVDD | 3.0 to 3.6 V (1.8 V mode also possible) | 28.5 mA with ADC, DAC, MICBIAS and PLL on |
| IOVDD | 3.0 to 3.6 V (1.8 and 1.2 V modes also possible) | 0.3 mA |

Pins [S5]: 1 DREG, 2 BCLK, 3 FSYNC, 4 DOUT, 5 DIN, 6 IOVDD, 7 SCL, 8 SDA, 9 GPIO1, 10 GPIO2, 11 GPO1, 12 GPI1, 13 ADDR, 14 MICBIAS, 15 IN1P, 16 IN1M, 17 IN2P, 18 IN2M, 19 OUT1M, 20 OUT1P, 21 OUT2P, 22 OUT2M, 23 AVDD, 24 VREF, pad VSS

- Dynamic range 119 dB ADC and 120 dB DAC, both differential [S9]
- Full scale: 2 Vrms differential or 1 Vrms single-ended, for inputs and outputs [S9]
- Drawn in `hardware/codec.kicad_sch`. Values, reasons, pin checks and open points are in `docs/codec.md`
- Inputs and outputs are single-ended, so the codec needs no op-amps to convert signals
- 10 uF + 0.1 uF each on AVDD, IOVDD and DREG, 1 uF on VREF [S5]
- The package has four extra ground pads in the corners, A1 to A4 (RGE0024R) [S5]

### Clocking

- The codec is clock master [D]. The master clock goes into a GPIO or GPI1 pin, 36.864 MHz at most [S5]
- One 24.576 MHz oscillator into GPI1. The PLL makes both the 48 kHz and 44.1 kHz families from it [S5, S10]
- The oscillator stays off until the firmware enables it with CLK_EN
- Control over I2C, address 0x50 [S5]

## 8. Nutube 6P1 [D]

| Item | Value |
|---|---|
| Size | 45 x 16 x 5.6 mm without pins [S6] |
| Filament | 0.7 V, 17 mA per triode. **Do not exceed, it burns out** [S7] |
| Anode supply | 5 to 80 V [S12]. We use 30 V, for lower distortion [D] |
| Anode power | 1.7 mW at most [S12] |
| Anode load | 100k to 330k [S7]. At 30 V use 330k, and never less than 150k |
| Grid bias | 1.5 to 3.5 V at 12 V [S12], through 10k to 33k, trimmer per triode [S7]. About 2.0 V at 29 V with 330k, from the graph [S12] |
| Gain | 14 dB per triode at 12 V, 17 dB at 30 V [S7] |

Pins [S7]: 1-2 F1, 4 G1, 7 A1, 8 GND, 9 F2, 10 A2, 14 G2, 16-17 F3. The others have no pin.

- Drive the grid at about -25 to -15 dBu. THD+N is lowest there at 30 V, see the table in `docs/power.md`, so the DAC level must be reduced in front of the tube
- 10 uF across each filament lowers the noise by 9 dB [S12]
- The low grid resistance loads the source, so each grid needs a buffer in front
- The anode is high impedance, so each anode needs a high-impedance buffer after it
- Series resistor from 3.3 V: (3.3 - 0.7) / 0.017 = about 150 ohm per filament. Verify by measurement

## 9. Power

- USB-C 5 V only, 5.1k on each CC pin, ESD protection [D]
- Ferrite and LC input filter, separate LDOs for digital and analog [D]
- Drawn in `hardware/power.kicad_sch`. Values, reasons, pin checks and sources are in `docs/power.md`
- One 5 V rail straight from USB. It feeds the two 3.3 V LDOs and the boost [D]
- Nutube anode: 30 V from a 1.2 MHz fixed-frequency boost (TPS61170), filtered by a transistor stage to about 29 V, 15 mA budget [D]
- Total current: about 305 mA [E]
- iPhone accessory power limit and USB power limits before enumeration: recheck against Apple and USB documents [O]

## 10. Analog blocks

Guitar input and Nutube stage [D], drawn in `hardware/nutube.kicad_sch`. Values, reasons, pin checks and open points are in `docs/nutube.md`:

- Guitar input: 1.1 Mohm, OPA1677 op-amp, protection, headroom for a 9 Vpp pedal
- Nutube stage after the Korg basic circuit, with an OPA1679 on +30VA instead of single JFETs
- No analog switch. Resistors mix guitar and DAC in front of the tube, the empty jack mutes the guitar, and the firmware chooses the DAC outputs

Headphone amp, mix and recording feed, drawn in `hardware/headphones.kicad_sch`. Values, reasons, pin checks and open points are in `docs/headphones.md`:

- MAX97220A on +5V [D]. It drives the headphones for the tube and the clean path and mixes them with resistors, so no mixer chip is needed
- Two jumpers on JP2, one per channel, connect the direct tube path to the headphone amp or ground it [D]. They are set once
- One level trimmer per channel for the tube, and a -20 dB feed to the ADC
- Muted until the firmware turns it on
- Reference headphones: Audio-Technica ATH-M50xBT, 38 ohm, 99 dB/mW, wired

Not designed yet [O]:

- Simple tone control for guitar mode. The codec filters may do it, see `docs/codec.md`

## 11. PCB [D]

- One 4-layer board, 0402 passives. All parts are on the top side for now, the back is free
- All schematic parts and nets are in the board since 2026-12-28. All sections are placed, all on the top side, see the Placement part of each block's document. Nothing is routed. Next: routing
- Placement rules, from the datasheets of the TPS61170, TAC5212, MAX97220A, TPS7A20 and OPA1679: boost loop and supply capacitors first, then crystal and USB, then the high-impedance audio nodes, then the rest. Digital parts stay left of the tube. Connectors, tube and screw holes were not moved
- Result of the optimization [E, straight lines between pads]: signal connections 1130 to 840 mm, crossings 143 to 37, average distance of a supply capacitor to its pin 2.2 to 1.7 mm
- 80.25 x 54.6 mm with the two arms beside the jacks, 61.7 mm to the cut behind the jacks. The USB-C edge is straight, without a tab [D]. Its corners have a radius of 11.45
- Digital at the left end near USB-C, analog along the rest, headphone return kept away from the guitar input and the Nutube
- One solid ground plane with careful placement is the starting point. Do not split it without a reason
- The Nutube floats 5 mm above the board, with only analog parts on the top side below it. Its top is 10.6 mm above the board, which leaves 6 mm to the lid [E]. Its leads clear the jumper caps of JP2 by about 0.5 mm, see `docs/nutube.md` [E]

Rough area needed: digital 600 to 800, analog 500 to 700, power 150 to 250 mm2, out of about 3,670 mm2 per side [E].

## 12. Open questions, most important first

1. Test the wall fit with a real NRJ6HM-1 and a printed dummy board: nut angle, lid, and wires between the pins and the wire holes. Each jack also needs one NRJ-NUT-MN nut, which is not in the schematic
2. Does the board go in with the jacks fitted (USB-C end first), and does a USB-C plug latch fully?
3. Tube support: which material and shape?
4. Measure the 30 V boost noise on the prototype, see `docs/power.md`
5. UAC2 in both directions at 96 kHz on the CH32V307RCT6, then on an iPhone
6. Tube return through the codec at 96 kHz, see `docs/codec.md`. If it works, the header JP2 and the trimmers RV3 and RV4 can go in the next version

If it does not fit, try in this order: a smaller jack, a second small board for the wall parts, then a bigger tin.

## 13. Dropped ideas

Encoder, level pot, built-in drive mode, 3.5 mm headphone jack, battery (AAA or LiPo), aux jack, line out, OLED, lid window, VFD power light, XMOS, FPGA, STM32F723 (out of stock), one-chip USB codecs (full speed only), second USB-C port to power the drive box (classic circuits run on 9 V)

## 14. Sources

- S1: CH32V303/305/307/317 datasheet V3.9, https://ch32-riscv-ug.github.io/CH32V307/datasheet_en/CH32V20x_30xDS0.PDF
- S2: CH32FV2x_V3x reference manual, SPI/I2S registers (chapter 20), https://ch32-riscv-ug.github.io/CH32V307/datasheet_en/CH32FV2x_V3xRM.PDF
- S3: https://github.com/ch32-rs/ch32-hal/pull/229
- S4: https://github.com/ImLaPiGe/CH32V307-USBHS-Audio
- S5: TAC5212 datasheet, https://www.ti.com/lit/ds/symlink/tac5212.pdf
- S6: RS product page for the Nutube 6P1
- S7: Korg Nutube guide, https://www.korgnutube.com/en/guide
- S8: HOOYA PJ-603 datasheet, PDF page 4, drawing, https://www.lcsc.com/datasheet/C309272.pdf
- S9: https://www.ti.com/product/TAC5212
- S10: TI application note SLAAEG6A, https://www.ti.com/lit/an/slaaeg6a/slaaeg6a.pdf
- S11: TAD5212 datasheet, the DAC-only version of the same family, https://www.ti.com/lit/ds/symlink/tad5212.pdf. Confirm in the TAC5212 register map
- S12: Korg Nutube 6P1 datasheet MBBZ-009-S05B

Nutube source: retroamplis.com (Spain), EUR 59.90 including VAT when checked in December 2026. Buy one spare.
