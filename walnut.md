# zucaz

I wrote zucaz after the third time longitude trace in geographic coordinates broke a release; it is one Python file.

zucaz - longitude trace for geographic coordinates, in Python


## Links

- [Releases](https://github.com/tahuq/bofezomuvi/releases) and [wiki](https://github.com/tahuq/bofezomuvi/wiki)

## Motivation

It is easy to assume this is solved. It is not: polygons that cross the antimeridian need special handling, while GeoJSON puts longitude before latitude, the reverse of most maps.

## Getting it

```sh
pip install git+https://github.com/tahuq/bofezomuvi
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m zucaz sample.geo
```

From code:

```python
from main import run

code = run(["--write", "sample.geo"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |

## What it catches

- Ring winding order matters in GeoJSON RFC 7946.
- WGS84 and web mercator coordinates look alike but are not interchangeable.
- Degrees-minutes-seconds strings use several symbol conventions.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Will it modify my geographic coordinates?**
No. `--write` creates a separate file and leaves the original alone.

**How big can inputs be?**
Inputs are processed point by point, so size is bounded by disk, not memory.


## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on geographic coordinates

Polygons that cross the antimeridian need special handling. GeoJSON puts longitude before latitude, the reverse of most maps. Ring winding order matters in GeoJSON RFC 7946. WGS84 and web mercator coordinates look alike but are not interchangeable. Degrees-minutes-seconds strings use several symbol conventions. Distance on a sphere is not Euclidean; haversine is the usual approximation.

## Sample output

```
zucaz [note] point #1: polygons that cross the antimeridian need special handling
zucaz [repair] point #2: GeoJSON puts longitude before latitude, the reverse of most 
zucaz [note] point #3: ring winding order matters in GeoJSON RFC 7946
zucaz [repair] point #4: WGS84 and web mercator coordinates look alike but are not in
zucaz [note] point #5: degrees-minutes-seconds strings use several symbol conventio
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

zucaz only handles longitude trace for geographic coordinates. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
