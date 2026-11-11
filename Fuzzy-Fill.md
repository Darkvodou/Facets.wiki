# Fuzzy Fill

Fills the air around you without leaking through holes smaller than the tolerance. Handy to fill a cave, a room or a hull that is not perfectly closed.

```
//fuzzyfill <pattern> <radius> [tolerance] [direction]
```

- `radius`: how far the fill can go, capped by `fuzzyfill.max-radius` in the [[Configuration]].
- `tolerance`: the widest hole (in blocks) the fill does not go through. Defaults to 1, at most 3 (`fuzzyfill.max-tolerance` in the [[Configuration]]).
- `direction`: `down` by default. Takes the directions of `//fill`: `up`, `down`, `north`, `south`, `east`, `west`, `me` (where you look), `forward`, `back`, `left`, `right`.

The tolerance can be left out before a direction: `//fuzzyfill stone 20 north`.

The fill moves a cube of side tolerance + 1 through the air (a square when it fills a single layer, like in the picture): it can't pass a hole narrower than that cube. The air right next to the cube is filled too, which plugs the holes and fills the nooks.

![The same cave filled with the tolerances 0, 1 and 2](images/fuzzyfill-tolerances.png)

In game, a hull with a crack 1 block wide: tolerance 1 stops at it. With a second crack 2 blocks wide, tolerance 2 still stops, but tolerance 1 leaks through it and fills the whole radius.

![A hull filled with tolerance 1, then with a second wider crack: tolerance 2, tolerance 1](images/fuzzyfill-tolerances-ingame.png)

Stand in the air you want to fill, then run the command.

![Before: a cave with a hole in its wall](images/fuzzyfill-before.png)

![After: the cave is filled, the outside is not](images/fuzzyfill-after.png)

## Variants

The commands follow WorldEdit's `//fill` and `//fillr`.

| Command | Fills | With `down` |
|---|---|---|
| `//fuzzyfill` | The layer of your feet, across the direction | The horizontal layer of your feet |
| `//fuzzyfillr` | That layer and everything past it in the direction | That layer and everything below it |
| `//fuzzyfills` | The whole sphere around you (no direction) | |

With `north` or `south`, `//fuzzyfill` fills a vertical layer, like a hole in a wall. A layer is the same in both directions: `up` and `down` fill the same one.

![//fuzzyfill filling a single layer](images/fuzzyfill-layer.png)

Edits are undone with `//undo`.
