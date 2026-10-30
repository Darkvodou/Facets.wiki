# Variants

Hold a block and open the other blocks that go with it (permission `facets.variants`).

| Command | Shows | With `oak_stairs` |
|---|---|---|
| `/variant` | Every block of the same shape | Every stairs: spruce, stone, brick, copper... |
| `/family` | Every block of the same family | Every oak block: logs, planks, slab, fence, door, sign... |

`/variants` also opens `/variant`.

## The menu
- **Left click**: puts the block in your hand, with the same amount, and closes the menu.
- **Right click**: adds a stack of the block to your inventory.
- The block you hold glows.
- The two buttons at the bottom switch between the family and the variants. A button does nothing when there is nothing else to show.
- The arrows turn the pages when there are more than 45 blocks.

Blocks are sorted as in the creative inventory.

> `/variant` and `/family` give the blocks for free: keep the permission for builders.

## Families
Families are guessed from the block names, so new blocks join them on their own:
- The shape is left out: `oak_stairs`, `oak_slab` and `oak_planks` are oak.
- `cracked`, `mossy`, `chiseled`, `polished`, `smooth`, `cut`, `cobbled`, `stripped`, `waxed` and `mosaic` keep the family: `cracked_stone_bricks` and `mossy_stone_brick_wall` are stone bricks.
- Colors are families: `white_wool`, `white_concrete` and `white_bed` are white.

A block with no other shape, like `stone`, has no variants: use `/family`.
