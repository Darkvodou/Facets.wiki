# Symmetry

Copies your building around a point in real time:
- blocks placed and broken by hand, and the text written on signs;
- every FAWE edit: commands, brushes, pastes... Copies made through FAWE are undone with `//undo`.

![Building with a star2d symmetry](images/symmetry-overview.png)

## Commands

| Command | Effect |
|---|---|
| `//sym set [type]` | Puts the symmetry point at your feet |
| `//sym type <type>` | Changes the type without moving the point |
| `//sym range <blocks \| max>` | Range around the point, capped by the configuration |
| `//sym toggle` | Pauses or resumes |
| `//sym off` | Removes the symmetry |
| `//sym info` | Shows the current symmetry |

Without a type, `//sym set` keeps your previous type, or uses `symmetry.default-type` from the [[Configuration]].

The point is shown by a small cross of particles: orange when active, gray when paused.

![The symmetry point marker](images/symmetry-marker.png)

## Types

| Type | Symmetry | Blocks per block placed |
|---|---|---|
| `simple2d` | Half turn around the vertical axis | 2 |
| `planx` / `plany` / `planz` | Mirror across one plane | 2 |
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

With `megastar`, some copies lie on their side. A block that cannot take the new orientation (stairs facing up, for example) keeps its own.

## Range
Blocks further than the range from the point (along any axis) are not copied. Your own range (`//sym range`) can never go over `symmetry.max-range`.
