# Installation

## Requirements
- Paper 1.21+
- FastAsyncWorldEdit 2.16+
- Java 21

## Steps
1. Download `Facets-<version>.jar` and put it in your server's `plugins/` folder, next to FastAsyncWorldEdit.
2. Restart the server.
3. Edit `plugins/Facets/config.yml` and `messages.yml` if needed, then run `/facets reload`.

## Permissions

| Permission | Access |
|---|---|
| `facets.loft` | Loft selection, `//loft`, `//rpos1`, `//rpos2` |
| `facets.fuzzyfill` | `//fuzzyfill`, `//fuzzyfillr`, `//fuzzyfills` |
| `facets.symmetry` | [[Symmetry]]: `//sym`, `//sym2` |
| `facets.gravity` | [[Gravity]]: `//gravity` |
| `facets.fixcover` | [[Fix Cover]]: `//fixcover` |
| `facets.speed` | [[Speed]]: `/speed` |
| `facets.replacecolor` | [[Replace Color]]: `//replacecolor` |
| `facets.typereplace` | [[Type Replace]]: `//typereplace` |
| `facets.variants` | [[Variants]]: `/variant`, `/family` |
| `facets.menu` | The [[Menu]] (right click with a nether star) |
| `facets.reload` | `/facets reload` |

All of them default to operators.

## Building from source
```bash
./gradlew build
```
The plugin jar is written to `build/libs/`.
