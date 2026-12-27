# ampermint

A pocket Nutube 6P1 headphone amp, guitar practice amp and USB audio interface in an Altoids tin.

**Status: design stage.** There is no schematic yet and nothing has been built. Everything below is a plan and may change.

## What it does

Plug in a guitar, headphones and USB-C. One cable carries power and audio in both directions.

| | Hi-Fi | Guitar clean | Guitar drive |
|---|---|---|---|
| Source | USB, stereo | Guitar | Guitar |
| Nutube | One triode per channel | Both triodes in series | Both in series, pushed |
| USB playback | Through the tube | Backing track, clean | Backing track, clean |
| USB recording | - | Guitar after the tube | Guitar after the tube |
| Encoder colour | White / cyan | Green | Amber |

## Planned design

- **USB audio:** CH32V305RBT6 with its built-in high-speed PHY, USB Audio Class 2.0, asynchronous
- **Codec:** CS4272, target 24-bit / 192 kHz in both directions
- **Clocks:** two audio oscillators (24.576 and 22.5792 MHz), codec as clock master
- **Tube stage:** Korg Nutube 6P1, soft-mounted on foam with flexible wires
- **Guitar input:** 6.35 mm jack, 1 MΩ, JFET buffer
- **Power:** USB-C 5 V only, no battery
- **PCB:** one 4-layer board with parts on both sides
- **Hosts:** Windows, macOS, Linux, Android and USB-C iPhones, no custom driver

## Enclosure

Standard Altoids tin. The base measures 93.5 x 58.5 x 20.6 mm outside. The lid stays plain.

- **Left short wall:** USB-C, encoder with RGB light (USB volume and mode)
- **Right short wall:** 6.35 mm guitar jack, 3.5 mm headphone jack, analog level pot

## To prove before the PCB

- High-speed isochronous USB with feedback, both directions at 192 kHz, on the CH32V305
- I2S on the CH32V305: 24-bit slave mode at 192 kHz, and whether duplex needs two I2S ports
- LQFP-64 pinout: USB high-speed and the I2S pins without conflicts
- An RGB encoder that fits the wall height
- Tin corner radius and rim clearance

## Layout

- `hardware/` - KiCad 11 project and part library
- `firmware/` - CH32V305 firmware
- `mechanical/` - tin model and drilling templates
- `docs/` - design notes

## License

None chosen yet.
