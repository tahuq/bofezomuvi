# sihen

sihen is a Python utility that inspects geographic coordinates for axis lint issues and returns a precise exit code.

sihen - axis lint for geographic coordinates, in Python


## Links

- [Releases](https://github.com/tahuq/bofezomuvi/releases) and [wiki](https://github.com/tahuq/bofezomuvi/wiki)

## Motivation

The short version: polygons that cross the antimeridian need special handling. Also, distance on a sphere is not Euclidean; haversine is the usual approximation.

## Running it

```sh
python -m sihen sample.geo
```

From code:

```python
from main import run

code = run(["--write", "sample.geo"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- GeoJSON puts longitude before latitude, the reverse of most maps.
- Degrees-minutes-seconds strings use several symbol conventions.
- WGS84 and web mercator coordinates look alike but are not interchangeable.
- Ring winding order matters in GeoJSON RFC 7946.

## Getting it

```sh
pip install git+https://github.com/tahuq/bofezomuvi
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N points |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on geographic coordinates

Polygons that cross the antimeridian need special handling. Distance on a sphere is not Euclidean; haversine is the usual approximation. GeoJSON puts longitude before latitude, the reverse of most maps. Degrees-minutes-seconds strings use several symbol conventions. WGS84 and web mercator coordinates look alike but are not interchangeable. Ring winding order matters in GeoJSON RFC 7946.

## Sample output

```
sihen [note] point #1: polygons that cross the antimeridian need special handling
sihen [pass] point #2: distance on a sphere is not Euclidean; haversine is the usua
sihen [pass] point #3: GeoJSON puts longitude before latitude, the reverse of most 
sihen [pass] point #4: degrees-minutes-seconds strings use several symbol conventio
sihen [pass] point #5: WGS84 and web mercator coordinates look alike but are not in
sihen [note] point #6: ring winding order matters in GeoJSON RFC 7946
sihen [note] point #7: polygons that cross the antimeridian need special handling
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Strict by default, with flags to loosen. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

sihen only handles axis lint for geographic coordinates. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
