# Deform Magnet

`//fdeform magnet [force] [-m <mask>] [-t]` pulls the blocks of your selection toward you, like a magnet (permission `facets.fdeform`).

Stand where you want the terrain to go, then run the command: the closest blocks are pulled the most, the farthest ones of the selection not at all. To pull the terrain toward a point anywhere you aim at, use the [[Magnet Brush]].

| Argument | Default | What it does |
|---|---|---|
| `force` | `50` | From `1` to `100`. The first solid block (the closest to you) goes `force × 0.9` % of the way to you: 90% at `100`, 45% at `50` |
| `-m <mask>` | every block | Only the blocks matching the mask are pulled, like the source mask of `//move -m` |
| `-t`, `-trim` | trimmed | Lets the blocks go out of the selection |

- **No holes, no folds**: each block of the selection takes the block found further away from you on the same line, so every block gets one, and the blocks stay in the same order along each line, at any force.
- **The force is the same whatever the size**: it is measured on the first solid block, not on the air around you, so a small selection or a far away terrain is pulled as much as a large one.
- **The edges move too**: the pull does not fade near the edges of the selection, and the blocks just past them are pulled in. Select a little more than the part to deform to keep the edges smooth.

## Trim

By default, the deformation stays in the selection: select the terrain **and** the space between it and you, or the terrain is cut at the edge of the selection.

With `-t`, the blocks of the selection pulled out of it land outside too. Only the blocks of the selection move: the air of the selection does not replace what is around, and the blocks around it are never deformed.

## Mask

With `-m`, only the blocks matching the mask move, like `//move -m`:
- they replace what is where they land;
- where they leave and no other block of the mask comes, air is set;
- the other blocks stay in place.

For example `//fdeform magnet 80 -m !#logs` deforms the ground without the tree trunks. Air is a block like the others: with `-m stone`, the stone cannot move into the air; use `-m stone,air`.

Follows the global mask (`//gmask`): only the blocks it lets through are changed. Undone with `//undo`.
