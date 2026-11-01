# Occlusion Masks

`#noocclusion` and `#occluded` find what can be seen through a build.

| Mask | What it matches |
|---|---|
| `#noocclusion` | Every block that lets the blocks behind it be seen |
| `#occluded` | Every full opaque block with a face seen through a `#noocclusion` neighbor |

```
//replace #noocclusion air
//gmask #occluded
```

## #noocclusion
A block lets the blocks behind it be seen by its shape (stairs, slabs, fences, trapdoors...) or its transparency (glass, leaves, barriers...).
Air and liquids are not included.

## #occluded
A full opaque block counts when one of its faces is seen through a `#noocclusion` neighbor.
A face hidden by a full side of the neighbor does not count: the back of a stairs, or the bottom of a bottom slab.
