# Installation

## Requirements
- Paper 1.21+
- FastAsyncWorldEdit 2.16+
- Java 21

## Steps
1. Download `MoreTools-<version>.jar` and put it in your server's `plugins/` folder, next to FastAsyncWorldEdit.
2. Restart the server.
3. Edit `plugins/MoreTools/config.yml` and `messages.yml` if needed, then run `/moretools reload`.

## Permissions

| Permission | Access |
|---|---|
| `moretools.loft` | Loft selection, `//loft`, `//rpos1`, `//rpos2` |
| `moretools.fuzzyfill` | `//fuzzyfill`, `//fuzzyfillh`, `//fuzzyfillr` |
| `moretools.symmetry` | `//sym` |
| `moretools.menu` | The [[Menu]] (right click with a nether star) |
| `moretools.reload` | `/moretools reload` |

All of them default to operators.

## Building from source
```bash
./gradlew build
```
The plugin jar is written to `build/libs/`.
