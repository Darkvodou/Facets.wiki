# Menu

Right click with a **nether star** to open the Facets menu (permission `facets.menu`).
The item can be changed in the [[Configuration]] (`menu.item`).

The menu reopens on the last tab you used. Its buttons run the usual commands, so their messages and permissions apply.

![The Facets menu](images/menu-overview.png)

## Symmetry tab
- Current symmetry: type, point, world and range.
- **Set the point here** (right click: between blocks, for an even symmetry), **pause / resume**, **remove** (both symmetries). After a remove, **restore the symmetry** (totem) puts it back.
- Second symmetry: its state, **set the second point here** (right click: even), **pause / resume** the second one only, and **remove the second symmetry** only. After that, **restore the second symmetry** (totem) puts it back.
- **Swap the symmetries** (ender pearl): the first becomes the second and the second the first.
- **Share in the chat** (bell): each player can click a symmetry to take it as their first or second.
- One row of [[Symmetry]] types for the first symmetry: changes the type, or creates the symmetry if you have none.
- One row of types for the second symmetry: changes its type, or creates it. The types that would go over 768 blocks per block are locked.
- `planxz` and `planzx` are not in the menu: use the commands.
- Range, on the bottom row: `-50`, `-10`, `-1`, `+1`, `+10`, `+50`, and **minimum** (1) or **maximum** at both ends. The spyglass shows the current range.

![Symmetry tab](images/menu-symmetry.png)

## Selections tab
Every FAWE selection mode (cuboid, extend, poly, ellipsoid, sphere, cyl, convex, polyhedral, fuzzy) and the [[Loft]] selections.
The current mode glows. The barrier clears the selection.

![Selections tab](images/menu-selections.png)

## Masks tab
- **Current global mask**, as typed with `//gmask`.
- **Save as favorite**: keeps the current mask (up to 18 per player, saved in `favorites.yml`).
- **Favorites**: left click to set it as global mask, right click to remove it.
- **Remove the global mask**.

A mask set before the server started is shown as set, without its text: set it again to see it.

![Masks tab](images/menu-masks.png)
