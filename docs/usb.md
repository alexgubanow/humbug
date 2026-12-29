# USB section

Schematic: `hardware/usb.kicad_sch`, 2026-12-28. Marks as in `docs/design.md`.

## I2S clock: 96 kHz is within the rating, 192 kHz is not

The target is 24-bit / 96 kHz, 6.144 MHz. The rest of this section explains why 192 kHz was dropped as a target.

The datasheet limits the I2S clock to **8 MHz**, as master and as slave [U1, table 4-29].

| Rate, stereo | Slot | BCLK | Within 8 MHz |
|---|---|---|---|
| 48 kHz | 32 bit | 3.072 MHz | yes |
| 96 kHz | 32 bit | 6.144 MHz | yes |
| 192 kHz | 16 bit | 6.144 MHz | yes |
| 192 kHz | 32 bit, for 24-bit or 32-bit audio | 12.288 MHz | **no, 54% over** |

- The chip has only 16-bit and 32-bit slots. 24-bit audio always goes out in 32-bit slots [U2, section 20, I2S], so it needs the same 12.288 MHz
- **WCH contradicts itself** [U2]: section 20.1.2 gives 8 to 562.2 kHz as the I2S sampling range, and even with 16-bit slots 562.2 kHz needs 18 MHz. The clock section, 20.3.3, lists only 8 to 96 kHz, which fits the 8 MHz in the datasheet
- The clock formulas in that section are for master mode. The chip is a slave here, so it uses no divider and takes BCLK and FSYNC from the codec [U2, section 20.3.5]
- S4 states 32-bit stereo up to 384 kHz. With 32-bit slots that is 24.576 MHz, three times the rating
- Projects S3 and S4 in `docs/design.md` report 192 kHz and more on this chip, so it probably works, but WCH does not promise it
- **Fallback in the wiring, no extra parts:** the same block in SPI mode is rated for 72 MHz as slave [U1, table 4-28]. PB14 (SPI2_MISO) is therefore also connected to I2S_DIN. SPI2 alone can then receive on PB15 and send on PB14. Firmware must align the words to FSYNC itself, because SPI has no word clock [E]
- Only one of PB5 and PB14 may drive I2S_DIN. The other stays an input

## Pins

| Signal | Pin | Number | Function [U1, table 3-1] |
|---|---|---|---|
| USB_DM / USB_DP | PB6 / PB7 | 58 / 59 | USBHS |
| I2S_FSYNC | PB12, PA15 | 33, 50 | I2S2_WS, I2S3_WS |
| I2S_BCLK | PB13, PB3 | 34, 55 | I2S2_CK, I2S3_CK |
| I2S_DOUT, from the codec | PB15 | 36 | I2S2_SD, slave receive |
| I2S_DIN, to the codec | PB5 | 57 | I2S3_SD, slave transmit |
| I2S_DIN, fallback | PB14 | 35 | SPI2_MISO |
| I2C_SCL / I2C_SDA | PB10 / PB11 | 29 / 30 | I2C2. I2C1 would need a remap, its default pins are the USB pins |
| CLK_EN | PC6 | 37 | GPIO, held low by R10 on the codec sheet until the firmware drives it |
| GUITAR_DET, input | PC4 | 24 | GPIO, low with a guitar plug, see `docs/nutube.md` |
| HIFI, input | PC5 | 25 | GPIO, high with the Hi-Fi jumper. Never drive it low |
| HP_EN, output | PC1 | 9 | GPIO, high turns the headphone amp on, see `docs/headphones.md` |
| HP_DET, input | PC3 | 11 | GPIO, high with a headphone plug |
| Status LED | PC9 | 40 | TIM8_CH4, so PWM is possible |
| SWDIO / SWCLK | PA13 / PA14 | 46 / 49 | Debug |

Free: PA0 to PA12, PB0, PB1, PB4, PB8, PB9, PC0, PC2, PC7, PC8, PC10 to PC12, PC13 to PC15, PD2.

## Crystal

- **8 MHz, Y2** [D]. The USB PHY needs a reference of 3, 4, 5 or 8 MHz [U2, register RCC_CFGR2], and for high speed it can use only the crystal, not the internal oscillator [U2, page 33 of the PDF]. 8 x 18 = 144 MHz for the core
- Why 8 MHz: it is what the datasheet circuit shows [U1, figure 4-5], so the built-in USB bootloader has the best chance of working with it. 16 MHz was considered. It is smaller but not proven for that
- Why the 5 x 3.2 mm size: it has 80 ohm at most at 8 MHz [U3], which is the limit WCH asks for [U1, table 4-12]. The 3.2 x 2.5 mm crystal of the same maker has 180 ohm
- C36 and C37 are 33 pF: 2 x (20 pF - 3 pF stray [E]) = 34 pF

## Values

- 0.1 uF on each of the six supply pins: VBAT, VDD 19 and 48, VIO 32 and 64, VDDA [U1, figure 4-1-1]. C28 is 10 uF for the group [E]
- VBAT and VDDA are on +3V3. VDDA must equal VIO [U1, table 4-2], and the ADC is not used
- VDD must be 3.0 to 3.6 V when USB is used [U1, table 4-2]
- C35, 0.1 uF on reset. The pull-up is inside the chip [U1, figure 4-7]
- R11 pulls BOOT0 low: start from flash. R13 pulls BOOT1 (PB2) low, so that BOOT0 high starts the built-in bootloader [U2, table 1-1]. Both are 10k
- D2 with R12, 1k: about 1.2 mA [E]

## Placement

In `hardware/humbug.kicad_pcb`, optimized on 2026-12-28, all on the top side, not routed.

- U1 is right behind U17, so the USB pair is about 5 mm from U17 to U1. D- is above D+ on both, so this part needs no crossing
- The I2S2 and I2C pins face the codec. I2S3 (pins 50, 55 and 57) is on the USB side and has to go around
- The 0.1 uF capacitors sit within 2.1 mm of their supply pins: C29 VBAT, C34 pin 64, C33 pin 48, C32 pin 32, C30 pin 19, C31 VDDA. C28 is next to pin 19
- Y2 is below U1 with C36 and C37 between them. OSC_IN and OSC_OUT do not cross
- J4 stays near the top edge, pin 1 at the top

## J4, programming

1.27 mm header, or bare holes: 1 BOOT0, 2 +3V3, 3 SWDIO, 4 SWCLK, 5 GND, 6 NRST. Pins 1 and 2 bridged at power-up start the bootloader. Pins 5 and 6 bridged reset the chip. It has no MPN because it is not in the parts list.

## Firmware

- Keep the I2S pins pulled down until the codec drives them
- I2S2 and I2S3 both run as slaves
- Codec start-up order is in `docs/codec.md`

## Checked

- All 64 pins of the KiCad symbol against U1, section 3.1, CH32V307RCT6. The CH32V305RBT6 has the same pins
- LQFP64M is 10 x 10 mm, 12 x 12 mm with pins, 0.5 mm pitch [U1, section 5.4]. This matches the footprint
- Crystal: two pads, no polarity, 5 x 3.2 mm [U3]

## Open

- 96 kHz in both directions: test on the prototype
- First flash over USB: the built-in bootloader works over PB6 and PB7, the pins on our USB-C socket, with BOOT0 high and BOOT1 low [U4]. WCH does not say which crystal it expects, so test it. The SWD pins work either way
- Later updates: a small bootloader of our own in flash, entered by a USB command. Not chosen or written yet
- No TME number found for the CH32V307RCT6, the crystal and the LED
- C28 adds 10 uF behind the LDO, see the plug-in point in `docs/power.md`

## Sources

- U1: CH32V303/305/307/317 datasheet V3.9, `docs/design.md` S1
- U2: CH32FV2x_V3x reference manual V2.5, `docs/design.md` S2
- U3: YXC YSX530GA crystal series datasheet, https://lcsc.com/datasheet/lcsc_datasheet_2403291504_YXC-Crystal-Oscillators-X50328MSB2GI_C115962.pdf
- U4: WCH CH32V30x evaluation board reference, https://riscv.pk/wp-content/uploads/2024/10/CH32V30x-Evaluation-Board-Reference-EN.pdf

All were read as extracts, not whole datasheets.
