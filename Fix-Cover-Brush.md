# Fix Cover Brush

`//fbrush fixcover <radius> [-r] [-n -s -e -w -u -d]` (alias `//fbr`, both also work with one slash: `/fbrush`, `/fbr`) binds to the item in hand a FAWE brush doing [[Fix Cover]] where you aim (permission `facets.fixcover`).

**Right click** fixes the covers of the sphere of the brush radius around the point clicked: the lichen, vines, moss carpets, ladders, banners, trapdoors, coral fans, buttons, stairs... fit the blocks next to them, like `//fixcover`.

| Argument | What it does |
|---|---|
| `radius` | The radius of the sphere, changed later with `/size` |
| `-r`, `-random` | The blocks that could hold on several faces turn to one of them at random, instead of being removed |
| `-n -s -e -w -u -d`, `-north`... | Forbid the blocks facing north, south, east, west, up or down, see [[Fix Cover#directions]] |

## FAWE brush settings

It is a FAWE brush, so FAWE's brush commands work on it:

| Command | What it does |
|---|---|
| `/size` | The radius of the sphere |
| `/range` | How far the click reaches |
| `/tracemask` | Where the click stops |
| `/mask` | Which blocks are fixed, with the global mask (`//gmask`): `/mask glow_lichen` fixes only the glow lichen |
| `//none` | Unbinds the brush |

Undone with `//undo`, one click at a time.

FAWE's persistent brushes do not restore it after a restart: run `//fbrush` again.
