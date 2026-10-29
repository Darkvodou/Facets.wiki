# Loft

Builds curved surfaces stretched between splines: roofs, hulls, terrain, arches...

![A lofted surface](images/loft-result.png)

## Making a selection
1. Pick a loft selection:
   - `//sel loft` (or `//loft smooth`): splines everywhere.
   - `//sel loftpoly` (or `//loft poly`): straight segments between points and between frames.
   - `//sel loftfacet` (or `//loft facet`): straight frames, flat triangles between them.
2. **Left click** with the selection wand to start a new frame.
3. **Right click** to add points to the current frame.
4. Repeat for each frame. The surface goes through every frame, in order.

Switching between `smooth`, `poly` and `facet` keeps your frames.

![Frames and points shown with particles](images/loft-selection.png)

![Smooth, poly and facet side by side](images/loft-shapes.png)

## Setting blocks
```
//loft set <pattern> [count] [-o -c -d -h -n -u]
```

| Flag | Effect |
|---|---|
| `-o` | Outline only, instead of the filled surface |
| `-c` | Closed: connects the last frame back to the first one |
| `-d` | Down: stacks every block down to the ground |
| `-h` | Lines follow the frames instead of going from frame to frame |
| `-n` | Net: lines in both directions |
| `-u` | Uniform: lines following the frames are evenly spaced on the surface |

`count` is the number of lines drawn across the surface. With `-n` and no count, the default comes from the [[Configuration]].
Flags can be combined (`-nu`) and placed anywhere.

![Outline, net and filled surface](images/loft-set-flags.png)

The loft is a real WorldEdit selection: `//replace`, `//cut`, `//copy`, `//size`... work on it.

## Editing the selection
```
//rpos1 [amount] [-r | -c]
//rpos2 [amount] [-r | -c]
```
- `//rpos1` removes the last frame, `//rpos2` the last point.
- `-r` / `-c` remove the frame or point closest to you instead.

## Particles
`//loft viz` toggles the particles showing your selection. Styles, distance and refresh rate are set in the [[Configuration]].
