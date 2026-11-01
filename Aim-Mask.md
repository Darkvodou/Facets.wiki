# Aim Mask

`#faim` and `#faimtype` take the block you are looking at, as a mask or as a pattern.

| Syntax | As a mask | As a pattern |
|---|---|---|
| `#faim` | The block you look at, with its exact state (facing, half...) | Places that block, with its exact state |
| `#faimtype` | Every block of that type, whatever its state | Places that type, keeping the state of each replaced block when it has the same properties |

```
//replace #faim stone
//set #faim
//replace #stairs #faimtype
//gmask #faimtype
```

With `//replace #stairs #faimtype` while looking at oak stairs, every stairs becomes oak stairs and keeps its facing.

The block is taken when the command is run: a brush or a global mask keeps the block you looked at when you set it.
It must be within `aim.max-range` blocks (1024 by default, see [[Configuration]]).
