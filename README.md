# ampermint

A pocket Nutube 6P1 headphone amp, guitar practice amp and USB audio interface in an Altoids tin.

**Status: design stage.** There is no schematic yet and nothing has been built. Everything below is a plan and may change.

## What it does

Plug in a guitar, headphones and USB-C. One cable carries power and audio in both directions.

| | Hi-Fi | Guitar |
|---|---|---|
| Selected by | Guitar jack empty | Guitar plugged in |
| Source | USB, stereo | Guitar |
| USB playback | Through the tube | Backing track, clean |
| USB recording | - | Guitar after the tube |

There are no knobs. The computer sets the USB volume and the guitar sets its own. Drive comes from a separate 9 V box or any pedal in front.

## Planned design

- **USB audio:** CH32V305RBT6 with its built-in high-speed PHY, USB Audio Class 2.0, asynchronous
- **Codec:** CS4272, target 24-bit / 192 kHz in both directions
- **Clocks:** two audio oscillators (24.576 and 22.5792 MHz), codec as clock master
- **Tube stage:** Korg Nutube 6P1, floating on soft supports with flexible wires
- **Guitar input:** 6.35 mm jack, 1 MΩ, JFET buffer
- **Power:** USB-C 5 V only, no battery
- **PCB:** one 4-layer board with parts on both sides
- **Hosts:** Windows, macOS, Linux, Android and USB-C iPhones, no custom driver

## Enclosure

Standard Altoids tin. The base measures 93.5 x 58.5 x 20.6 mm outside. The lid stays plain.

- **Left short wall:** USB-C
- **Right short wall:** two 6.35 mm jacks, guitar and headphones

## Open questions

The full design, sources and open questions are in [docs/design.md](docs/design.md). The main ones:

- Which 6.35 mm jack to use
- USB Audio Class 2.0 in both directions at 192 kHz on the 32 KB CH32V305RBT6
- A clean 5 V supply for the codec from USB power

## Layout

- `hardware/` - KiCad 11 project and part library
- `firmware/` - CH32V305 firmware
- `mechanical/` - tin model and drilling templates
- `docs/` - design notes

## License

None chosen yet.
