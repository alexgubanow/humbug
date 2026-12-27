# Prompt: PCB feasibility draft

```
Read CLAUDE.md and docs/design.md first.

Goal: find out whether ampermint fits in the tin. This is a placement study, not a finished PCB. No full schematic and no routing.

Before starting, ask me in one message for anything you need, at least: corner radius, rim clearance, and which 6.35 mm jack I tested. If I don't know, use the assumptions in design.md and mark them.

Steps:
1. Choose a real, purchasable part with a footprint and height for each space-critical item: CH32V305RBT6, CS4272, USB-C receptacle, 6.35 mm jack, 3.5 mm jack, dual-gang pot, RGB encoder, two oscillators, boost converter with inductor, LDOs, headphone amp, op-amps, analog switches. Take dimensions from datasheets. Save them as a table in docs/parts-fit.md with sources.
2. Check both short walls on paper first: flat width, hole spacing, nut sizes, body height. If a wall fails, stop, tell me, and suggest the smallest change. Do not go on to the board.
3. In hardware/ampermint.kicad_pcb, draw the outline from the tin's inside shape and place those footprints on a 4-layer board. Add keep-out blocks for the small passives of each analog block, for the Nutube on foam, and for the jack and pot bodies.
4. Run kicad-cli DRC for courtyard overlaps. Missing nets and unrouted items don't matter. Export a top and a bottom render and a STEP file.
5. Write docs/feasibility.md: fits, fits with changes, or doesn't fit. Include area used per side, height stack, clearance at each wall, the three biggest risks, and what to change.

Limits: use Konnect's part tools if they are available, otherwise edit the files and use kicad-cli. No Python. Don't commit. Stop after step 5.
```
