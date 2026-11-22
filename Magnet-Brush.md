# Magnet Brush

`//fbrush magnet [radius] [force] [-m <mask>] [-t]` (alias `//fbr`, both also work with one slash: `/fbrush`, `/fbr`) binds to the item in hand a FAWE brush doing [[Deform Magnet]] where you aim (permission `facets.fdeform`).

It works in two clicks:
1. **Left click** chooses the zone: the sphere of the brush radius around the point clicked.
2. **Right click** pulls that zone toward the point clicked.

The zone stays chosen: right click again to pull the same zone toward other points, left click to choose another one.

| Argument | Default | What it does |
|---|---|---|
| `radius` | `5` | The radius of the zone, changed later with `/size` |
| `force` | `50` | From `1` to `100`, like [[Deform Magnet]]: the first solid block goes 90% of the way at `100` |
| `-m <mask>` | every block | Only the blocks matching the mask are pulled, like `//move -m` |
| `-t`, `-trim` | trimmed | Lets the blocks go out of the zone |

## FAWE brush settings

It is a FAWE brush, so FAWE's brush commands work on it:

| Command | What it does |
|---|---|
| `/size` | The radius of the zone. It is read on the **left click** only: after a `/size`, left click again to use it |
| `/range` | How far the clicks reach |
| `/tracemask` | Where the clicks stop. By default on the first solid block: the right click then pulls the zone toward the surface. With a trace mask stopping in the air, or a short `/range`, the terrain is pulled toward a point in the air |
| `/mask`, `/smask` | Which blocks can be changed |
| `//none` | Unbinds the brush |

Undone with `//undo`, one right click at a time.

FAWE's persistent brushes do not restore it after a restart: run `//fbrush` again.
