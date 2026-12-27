# ampermint

Nutube 6P1 headphone amp, guitar practice amp and USB audio interface in an Altoids tin. Read `docs/design.md` before any design work. It is the source of truth.

## Rules

- Check every pin, supply and footprint against the datasheet. Never rely on memory. Note the source
- One problem at a time. If an approach is not working, say so early instead of trying workaround after workaround
- Do not simplify real geometry. If a dimension is unknown, mark it as an assumption
- Post short status updates during long work
- Commit or push only when asked. Before saying something is pushed, confirm the files are on the remote

## Saving tokens

- Never load a whole datasheet or a reference manual. Find the page, extract the table, save it in `docs/`
- Never print whole KiCad files. Use `grep`, `kicad-cli` or Konnect's `query_graph`
- One block per session. End by updating `docs/design.md`

## KiCad

- Version 11.0.0, project in `hardware/`
- Ask for the KiCad editor windows to be closed before editing files directly
- Every part gets `MPN`, `LCSC` and `TME` fields. Project library stays in `hardware/`

## Sourcing

Prefer EU shops. Keep any single order from outside the EU under EUR 150.
