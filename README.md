# Humbug

A pocket Nutube 6P1 headphone amp, guitar practice amp and USB audio interface in an Altoids tin.

**Status: design stage.** All schematic sheets are drawn and all parts are placed on the board. Nothing is routed or built yet. Everything below is a plan and may change.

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

- **USB audio:** CH32V307RCT6 with its built-in high-speed PHY, USB Audio Class 2.0, asynchronous
- **Codec:** TAC5212, target 24-bit / 96 kHz in both directions
- **Clocks:** one 24.576 MHz audio oscillator, codec as clock master
- **Tube stage:** Korg Nutube 6P1, floating on soft supports with flexible wires
- **Guitar input:** 6.35 mm jack, 1 MΩ, OPA1677 buffer
- **Headphone amp:** MAX97220A, 6.35 mm jack, mixes the tube and the clean signal
- **Power:** USB-C 5 V only, no battery
- **PCB:** one 4-layer board, all parts on the top side
- **Hosts:** Windows, macOS, Linux, Android and USB-C iPhones, no custom driver

## Enclosure

Standard Altoids tin. The base measures 93.5 x 58.5 x 20.6 mm outside. The lid stays plain.

- **Left short wall:** USB-C
- **Right short wall:** two 6.35 mm jacks (Neutrik NRJ6HM-1), guitar and headphones

## Open questions

The full design, sources and open questions are in [docs/design.md](docs/design.md). The main ones:

- Fit of the two jacks and the board in a real tin
- USB Audio Class 2.0 in both directions at 96 kHz on the CH32V307RCT6
- Noise of the 30 V Nutube supply

## Layout

- `hardware/` - KiCad 11 project and part library
- `firmware/` - CH32V307 firmware, empty for now
- `mechanical/` - tin model and drilling templates, empty for now
- `docs/` - design notes

## License

None chosen yet.
