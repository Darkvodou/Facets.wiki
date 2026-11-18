# Symmetry

Copies your building around a point in real time:
- blocks placed and broken by hand, and the text written on signs;
- every FAWE edit: commands, brushes, pastes... Copies made through FAWE are undone with `//undo`.

The mask of `//replace`, `//replacenear` and `//removenear` applies to the copies too: only the matching blocks on the symmetric side are changed.

![Building with a star2d symmetry](images/symmetry-overview.png)

## Commands

| Command | Effect |
|---|---|
| `//sym set [type] [even \| odd]` | Puts the symmetry point at your feet |
| `//sym placeaim [type] [even \| odd]` | Puts the symmetry point on the block you are looking at |
| `//sym type <type>` | Changes the type without moving the point |
| `//sym range <blocks \| max>` | Range around the point, capped by the configuration |
| `//sym swap` | Swaps the first and the second symmetry |
| `//sym share [player]` | Shares your symmetries in the chat, or with one player |
| `//sym toggle` | Pauses or resumes |
| `//sym off` | Removes the symmetry, and the second one |
| `//sym restore` | Puts back the symmetries removed with `//sym off` |
| `//sym info` | Shows the current symmetry |

Without a type, `//sym set` keeps your previous type, or uses `symmetry.default-type` from the [[Configuration]].
`//sym placeaim` takes a block up to `symmetry.aim-range` away (1024 blocks by default).
`//sym1` is the same command as `//sym`.

### Even and odd points
An `odd` point is on a block, which is its own copy. An `even` point is between blocks, so the blocks go in pairs: two blocks wide walls, four blocks wide towers...
- With `set`, an even point goes on the nearest block edges at your feet.
- With `placeaim`, it goes on the face you are looking at.
- Without `even` or `odd`, the previous parity is kept.

### Sharing
`//sym share` shows your symmetries in the chat (type and point), and `//sym share <player>` only to that player.
Each one has two buttons: **[As my sym 1]** and **[As my sym 2]** take it as your first or second symmetry.

## Second symmetry

A second point copies your blocks **and the copies of the first symmetry**: a `cross2d` and a `planx` further away give the four copies, then each of them mirrored across the second plane.

| Command | Effect |
|---|---|
| `//sym2 set [type] [even \| odd]` | Puts the second symmetry point at your feet |
| `//sym2 placeaim [type] [even \| odd]` | Puts it on the block you are looking at |
| `//sym2 type <type>` | Changes its type without moving the point |
| `//sym2 toggle` | Pauses or resumes the second symmetry only, keeping it |
| `//sym2 off` | Removes the second symmetry, keeping the first |
| `//sym2 restore` | Puts back the second symmetry removed with `//sym2 off` |
| `//sym2 info` | Shows the second symmetry |

- The second point needs a first one, in the same world.
- Each symmetry copies what is within the range of its own point. The range and `//sym toggle` apply to both; `//sym2 toggle` pauses the second one only.
- At most 768 blocks per block: `megastar` + `star3d`. Two `megastar` cannot be combined.
- `//sym set` moves the first point and keeps the second one.
- `//sym restore` and `//sym2 restore` put back the last removed symmetries, enabled. If you have some at that time, they are kept in turn, so restoring again swaps back. They are forgotten when you log out.
- `//sym2 restore` needs a first symmetry in the world of the removed second one.

The point is shown by particles, in a shape and a color of its own for each type, and gray when paused:

| Type | Shape | Color |
|---|---|---|
| `simple2d` | Horizontal circle around a vertical line | Orange |
| `planx` / `plany` / `planz` | A square in the mirror plane | Red / green / blue, the colors of the axes |
| `planxz` / `planzx` | A square in the diagonal plane | Pink / turquoise |
| `cross2d` | Two vertical squares | Magenta |
| `cross3d` | Three squares | White |
| `star2d` | Horizontal star of eight arms | Yellow |
| `star3d` | Star in a horizontal square | Cyan |
| `megastar` | Star in a cube | Purple |

![The symmetry point marker](images/symmetry-marker.png)

Everything here can also be done from the Symmetry tab of the [[Menu]].

## Types

| Type | Symmetry | Blocks per block placed |
|---|---|---|
| `simple2d` | Half turn around the vertical axis | 2 |
| `planx` / `plany` / `planz` | Mirror across one plane | 2 |
| `planxz` / `planzx` | Mirror across one vertical diagonal plane (x = z, x = -z), those of `star2d`. Command only, not in the menu | 2 |
| `cross2d` | `planx` + `planz` | 4 |
| `cross3d` | All three planes | 8 |
| `star2d` | `cross2d` + 45° diagonals | 8 |
| `star3d` | `star2d` + up/down mirror | 16 |
| `megastar` | `star3d` around all three axes | 48 |

### simple2d
![simple2d](images/symmetry-simple2d.png)

### planx / plany / planz
![planx](images/symmetry-planx.png)

![plany](images/symmetry-plany.png)

### cross2d
![cross2d](images/symmetry-cross2d.png)

### cross3d
![cross3d](images/symmetry-cross3d.png)

### star2d
![star2d](images/symmetry-star2d.png)

### star3d
![star3d](images/symmetry-star3d.png)

### megastar
![megastar](images/symmetry-megastar.png)

## Block states
Copies are turned along with their position:
- **Stairs**: facing, top/bottom, and inner/outer corners (left and right swap in a mirror).
- Doors (hinge, upper/lower), double chests, slabs, trapdoors.
- Rails (straight, slopes and corners), fences, walls, panes, vines, redstone wire.
- Signs, banners and skulls (16 rotations), logs and pillars (axis).
- Buttons, levers, bells, lanterns, pointed dripstone, crafters...

![Stair corners mirrored](images/symmetry-stairs.png)

With `megastar`, some copies lie on their side. Blocks that can turn every way follow (logs, pistons, observers...), and so do stairs whenever their shape allows it: straight stairs whose step stays horizontal, and inner corners. The others are placed as you placed them: outer corners, slabs, doors, fences, signs...

## Range
Blocks further than the range from the point (along any axis, height included) are not copied. Your own range (`//sym range`) can never go over `symmetry.max-range`.

When a FAWE edit goes beyond your own range, it asks first:

> This edit goes beyond your symmetry range (32). Copy it up to 128 blocks? Your range will become 128. (20s) **[Confirm]** **[Cancel]**

- **[Confirm]** or `//confirm`: the edit is copied up to `symmetry.max-range`, and your range becomes that maximum.
- **[Cancel]** or `//cancel`: the edit is cancelled.
- No answer within `symmetry.confirm-seconds` (20 seconds by default): the edit goes on, copied only within your range.

For a selection (`//set`, `//replace`...) the question comes before any block is placed. For brushes and pastes, the edit pauses at the first block out of range.

Blocks beyond `symmetry.max-range` are never copied: a message tells you how many were left out.

![Confirming an edit beyond the range](images/symmetry-confirm.png)
