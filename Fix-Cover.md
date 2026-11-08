# Fix Cover

`//fixcover [radius]` fixes the glow lichen, sculk veins, resin clumps and vines (permission `facets.fixcover`).

Without a radius, it works on your selection; with one, on the sphere around you (up to `fixcover.max-radius`, see [[Configuration]]).

Each plant covers every block next to it that can hold it, and loses its faces with nothing behind.

- A face is added on a neighbor with a full face toward the plant: a stairs or a slab only holds it on its full side, like in vanilla.
- Glow lichen, sculk veins and resin clumps also cover the floor. Vines never do: they only cover walls and ceilings.
- A hanging vine keeps the faces of the vine above it, up to the one holding on a block.
- A plant with no face left is removed (water stays when it was waterlogged).

Follows the global mask (`//gmask`): only the plants it lets through are changed. For example `//gmask glow_lichen` fixes only the glow lichen.
Undone with `//undo`.
