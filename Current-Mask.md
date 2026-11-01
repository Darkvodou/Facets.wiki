# Current Mask

`#gcurrent` and `#fcurrent` reuse a mask you already set.

| Mask | What it matches |
|---|---|
| `#gcurrent` | Your current global mask (`//gmask`) |
| `#fcurrent` | The mask of the brush in your hand (`//mask`) |

```
//gmask #fcurrent
//mask #gcurrent
```

`//gmask #fcurrent` makes the brush's mask global, and `//mask #gcurrent` gives the global mask to the brush.
They can be combined with other masks, like any mask.

The mask is copied when the command is run: changing the global mask or the brush afterwards does not change it.
