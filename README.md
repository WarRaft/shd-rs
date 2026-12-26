# shd-rs

Reader and writer for `war3map.shd`, the static shadows World Editor bakes
on the ground: the terrain's (cliffs with it) and those of doodads with
`shadow` in their table, not of trees, buildings or units. The
[wc3-rs](../wc3-rs) editor makes it (its README, "The shadow map") and
shows it as a picture in its texture viewer.

## At a glance

- **Code:** `src/lib.rs` (`size_for_terrain`, `parse`, `to_rgba`, write),
  `src/main.rs` (CLI: `shd-rs war3map.shd 97 97` checks it against a
  terrain of 97 by 97 points).
- **Build / test:** `cargo test`; `SHD_CORPUS=<folder of map folders>
  cargo test --release corpus -- --ignored` (reads each map's
  `war3map.w3e` for the size). All 208 corpus files have exactly their
  terrain's size and read and write back.

## Rules

- **The size comes from the terrain** (no header):
  `size_for_terrain(width, height)` gives the grid for that many points;
  `parse(bytes, width, height)` checks the file has it.
- Values other than 0 and 255 are kept as they are.

## Reference: format

`16 × cells` bytes, no header: the terrain's cells (`war3map.w3e`'s points
less one, across and up) four by four, row by row from the bottom left —
four shadow cells to a terrain cell (32 world units), like the pathing
map. 0 is no shadow; World Editor stores 255 for a shadow.

One description has the shadows drawn per terrain cell at
`indexX * 512 / 15`, smaller at the edges: that's how the game draws them,
not what the file stores.
