# Replace Color

`//replacecolor [color] [new color]` changes the color of the blocks in the selection and keeps their state (permission `facets.replacecolor`). Alias: `//cr`.

```
//replacecolor red lime
```

With `red` and `lime`, a `red_bed`, a `red_shulker_box` and red stairs become lime ones, facing the same way.

- Shulker boxes keep their content and banners their patterns.
- Blocks with no version in the new color are left as they are.
- Without colors, a chest opens to choose the color to replace, then the new one.

Undone with `//undo`. See also [[Type Replace]].
