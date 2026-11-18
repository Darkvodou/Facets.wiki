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
| `facets.fixcover` | [[Fix Cover]] and [[Fix Cover Brush]]: `//fixcover`, `//fbrush fixcover` |
| `facets.fdeform` | [[Deform Magnet]] and [[Magnet Brush]]: `//fdeform`, `//fbrush magnet` |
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

## Versions
Versions follow [Semantic Versioning](https://semver.org): `MAJOR.MINOR.PATCH`.
- **Major**: something you have to change on your side, like a command or permission renamed or removed, a new config format, or a higher minimum Paper, FAWE or Java version.
- **Minor**: new features that break nothing.
- **Patch**: fixes and other changes that add no feature, like messages, dependency updates or a rebuild for a new Paper version.
- **Test builds** come before their version: `0.4.0-alpha.1`, `0.4.0-beta.1`, `0.4.0-rc.1`, then `0.4.0`.

The highest change of a release wins, and resets the numbers on its right. The plugin stays in `0.x` while it is a pre-release; `1.0.0` will be the first stable version.
