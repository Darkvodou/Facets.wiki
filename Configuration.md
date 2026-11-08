# Configuration

`plugins/Facets/config.yml` and `messages.yml` are created on first launch. New options are added to them on each update, without touching your values.
`/facets reload` reloads both files.

## config.yml

### loft
| Option | Default | Description |
|---|---|---|
| `particles.shown-by-default` | `true` | Shows the selection particles (each player can toggle them with `//loft viz`) |
| `particles.refresh-ticks` | `10` | Ticks between two refreshes |
| `particles.view-distance` | `256` | Particles further than this are not sent |
| `particles.force` | `true` | Shows particles more than 32 blocks away |
| `particles.show-to-others` | `false` | Also shows a player's selection to the players around |
| `particles.max-particles` | `4000` | Above this, lines are thinned out |
| `particles.outline`, `net`, `frame-start`, `point` | | Particle styles (`particle`, `step`, `count`, `spread`, `color`, `size`) |
| `set.default-net-count` | `5` | Lines in each direction for `//loft set -n` |

### fuzzyfill
| Option | Default | Description |
|---|---|---|
| `max-radius` | `64` | Largest radius accepted by `//fuzzyfill` |
| `max-tolerance` | `3` | Largest tolerance accepted by `//fuzzyfill`, never more than the radius |

### fixcover
| Option | Default | Description |
|---|---|---|
| `max-radius` | `64` | Largest radius accepted by `//fixcover <radius>` |

### symmetry
| Option | Default | Description |
|---|---|---|
| `max-range` | `128` | Largest distance from the point at which blocks are copied |
| `default-type` | `cross2d` | Type used by `//sym set` and `//sym2 set` when none is given |
| `confirm-seconds` | `20` | Time to `//confirm` a FAWE edit going beyond the player's range |
| `aim-range` | `1024` | Farthest block `//sym placeaim` and `//sym2 placeaim` can put the point on |
| `worldedit` | `true` | Copies FAWE edits |
| `vanilla` | `true` | Copies blocks placed and broken by hand, and sign text |
| `marker.enabled` | `true` | Shows the symmetry point with particles |
| `marker.refresh-ticks` | `10` | Ticks between two refreshes |

### aim
| Option | Default | Description |
|---|---|---|
| `max-range` | `1024` | Farthest block `#faim` and `#faimtype` can take ([[Aim Mask]]) |

### menu
| Option | Default | Description |
|---|---|---|
| `item` | `nether_star` | Item opening the [[Menu]] with a right click |

### commands
| Option | Default | Description |
|---|---|---|
| `priority` | `loft`, `rpos1`, `rpos2`, `replacecolor`, `typereplace`, `speed` | Facets commands that go before the ones of other plugins with the same name or alias |

Other plugins may have commands with the same name (Arceon also has `//loft`, `//replacecolor`...). The commands listed here go first, with their aliases: `replacecolor` also gives priority to `//cr`, and an alias works too.
The other plugin's command stays available with its prefix, for example `/arceon:/loft`.

## messages.yml
Messages use legacy color codes (`&7`, `&c`...) and `&#rrggbb` for hex colors. Placeholders are written `{name}`.
An empty message is not sent.
