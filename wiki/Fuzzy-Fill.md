# Fuzzy Fill

Fills the air around you without leaking through holes smaller than the tolerance. Handy to fill a cave, a room or a hull that is not perfectly closed.

```
//fuzzyfill <pattern> <radius> [tolerance]
```

- `radius`: how far the fill can go, capped by `fuzzyfill.max-radius` in the [[Configuration]].
- `tolerance`: the widest hole (in blocks) the fill does not go through. Defaults to 1.

Stand in the air you want to fill, then run the command.

![Before: a cave with a hole in its wall](images/fuzzyfill-before.png)

![After: the cave is filled, the outside is not](images/fuzzyfill-after.png)

## Variants

| Command | Fills |
|---|---|
| `//fuzzyfill` | Everywhere around you |
| `//fuzzyfillh` | Only the layer of your feet |
| `//fuzzyfillr` | The layer of your feet and everything below it |

![//fuzzyfillh filling a single layer](images/fuzzyfill-layer.png)

Edits are undone with `//undo`.
