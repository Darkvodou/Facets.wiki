# Speed

`/speed [speed]` sets your flight speed when you are flying, else your walking speed (permission `facets.speed`).

| Speed | Effect |
|---|---|
| `1` | The usual speed |
| `0.5` | Half the usual speed (decimals work, `0,5` too) |
| `2` to `10` | Faster, up to `10`, the fastest Minecraft allows |
| `0` | Stand still |

`/speed` alone goes back to `1`. The flight speed and the walking speed are kept apart: set each one in its own mode.

`speed` is in `commands.priority` by default, so it goes before the `/speed` of other plugins (Essentials...). See the [[Configuration]].
