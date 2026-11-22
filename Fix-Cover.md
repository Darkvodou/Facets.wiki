# Fix Cover

`//fixcover [radius] [-r] [-n -s -e -w -u -d]` makes the blocks that hold on their neighbors fit the blocks next to them (permission `facets.fixcover`).

Without a radius, it works on your selection; with one, on the sphere around you (up to `fixcover.max-radius`, see [[Configuration]]).

![Pale moss carpets set around a sphere, before and after //fixcover: they end up covering it](images/fixcover-before-after.png)

A neighbor holds a block when its face toward it is full: a stairs or a slab only holds on its full side, like in vanilla.
The blocks fixed by the command never hold their neighbors, since they may turn or disappear.
A block left with nothing to hold on is removed (water stays when it was waterlogged).

## Covers

Glow lichen, sculk veins, resin clumps and vines cover every block next to them that can hold them, and lose their faces with nothing behind.

- Glow lichen, sculk veins and resin clumps also cover the floor. Vines never do: they only cover walls and ceilings.
- A hanging vine keeps the faces of the vine above it, up to the one holding on a block.

Pale moss carpets lie on the block below when it holds them, and climb the whole height (`tall`) of every wall next to them.

## Blocks on one face

Ladders, shelves, banners, trapdoors, coral fans, buttons, amethyst clusters and buds hold on a single face. Their current placement doesn't matter, only the blocks around them:

- One neighbor holds them: they turn to it.
- Several do (a corner): they are removed. With `-r` (or `-random`), they turn to one of them at random.

Where they can hold:

| Block | Faces |
|---|---|
| Ladders, shelves | The walls (shelves keep their items) |
| Banners | The walls, on a solid block: standing banners become wall banners, and keep their patterns |
| Trapdoors | The walls (open), the floor (closed, bottom half), the ceiling (closed, top half) |
| Coral fans | The walls (wall fans) and the floor (fans), not the ceiling; water stays when waterlogged |
| Buttons | Every face: the walls, the floor and the ceiling |
| Amethyst clusters and buds | Every face |

## Stairs

Stairs turn their full faces against the blocks that hold them: the back, the bottom (or the top, upside down) and, in an inner corner, both sides.

- They take the placement with the most full faces against a block: with a wall and the ceiling, the back goes against the wall and they turn upside down; with two walls side by side and the floor, they become an inner corner.
- Between placements as good, the one leaving the fewest full faces against nothing wins, then the one keeping its half (upside down or not). With `-r`, the half is picked at random instead.
- Still several placements (two opposite walls with the floor): they are removed. With `-r`, they take one of them at random.
- Every full face must be against a block: two for straight stairs (a wall and the floor or the ceiling), three for an inner corner (two walls side by side and the floor or the ceiling). Otherwise they are removed (water stays when they were waterlogged). With `-r`, one is enough: two walls side by side make a corner even with nothing below, and stairs against a single wall get a random half.

## Directions

`-n`, `-s`, `-e`, `-w`, `-u` and `-d` forbid the blocks facing north, south, east, west, up and down: they can no longer hold on the block to the south, north, west, east, below and above. `-u` keeps them off the floor (stairs the right way up, lichen on the floor), `-d` off the ceiling (upside down stairs). They can be grouped, with `-r` too: `-es` or `-res`. Each has a long name, written alone: `-north`, `-south`, `-east`, `-west`, `-up`, `-down` (and `-random`).

For example, `//fixcover 10 -es` on stairs only turns their backs to the south or the east (their steps to the north or the west), and `//fixcover -u` keeps the lichen and the buttons off the floor.

Follows the global mask (`//gmask`): only the blocks it lets through are changed. For example `//gmask glow_lichen` fixes only the glow lichen.
Undone with `//undo`.

To fix the covers where you aim, use the [[Fix Cover Brush]].
