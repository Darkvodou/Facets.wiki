# Type Replace

`//typereplace [type] [new type]` changes the type of the blocks in the selection and keeps their state, like [[Replace Color]] does for colors (permission `facets.typereplace`). Alias: `//tr`.

```
//typereplace oak_planks spruce_planks
```

A type is a full block with the stairs, slabs, walls, fences, doors... named after it: `spruce_planks`, `polished_granite`, `stone_bricks`, `cut_copper`, `white_wool` (with its stairs and slabs since 26.3)...

- With `oak_planks` and `spruce_planks`, oak stairs, slabs and doors become spruce ones.
- With `oak_planks` and `diorite`, oak planks, stairs and slabs become diorite ones, and the doors are left as they are.
- Fences become walls when the new type has no fence, and walls fences (`oak_planks` and `granite`: oak fences become granite walls). They keep their sides, and a wall shows its post unless it runs straight on.
- Waxed copper stays waxed.

Without types, a chest opens to choose the type to replace, then the new one. It lists the planks, the stones, bricks and sandstones, the nether, end and deepslate blocks, cut copper, tuff and the wools.

Undone with `//undo`.
