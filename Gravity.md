# Gravity

`//gravity` turns the gravity on or off for your FAWE edits (permission `facets.gravity`).

With the gravity on, the sand, gravel, concrete powder, anvils and dragon eggs you set (`//set`, `//replace`, brushes, pastes...) fall like in vanilla.
They fall through air, water, lava, grass and the other blocks replaced when placing a block.

- They are placed directly where they land, so no item drops.
- A concrete powder landing in water becomes concrete.
- A block with nothing under it falls out of the world.
- Only the blocks you set fall: removing the blocks under existing sand does not make it fall.
- With a [[Symmetry]], the copies fall too.
- The edit's mask (`/mask`, `/gmask`) is followed: nothing is written where the mask refuses, and a falling block lands on such a position instead of going through it.

The gravity stays on after a restart (saved in `gravity.yml`).
Undone with `//undo`.
