# votic

votic is a Python utility that inspects geographic coordinates for raster scan issues and returns a precise exit code.

votic - raster scan for geographic coordinates, in Python


## Links

- [Releases](https://github.com/tahuq/bofezomuvi/releases) and [wiki](https://github.com/tahuq/bofezomuvi/wiki)

## Motivation

Background. Degrees-minutes-seconds strings use several symbol conventions. On top of that, polygons that cross the antimeridian need special handling.

## Running it

```sh
python -m votic sample.geo
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.geo"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Distance on a sphere is not Euclidean; haversine is the usual approximation.
- GeoJSON puts longitude before latitude, the reverse of most maps.
- Ring winding order matters in GeoJSON RFC 7946.

## Getting it

```sh
pip install git+https://github.com/tahuq/bofezomuvi
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N points |
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on geographic coordinates

Degrees-minutes-seconds strings use several symbol conventions. Polygons that cross the antimeridian need special handling. Distance on a sphere is not Euclidean; haversine is the usual approximation. GeoJSON puts longitude before latitude, the reverse of most maps. Ring winding order matters in GeoJSON RFC 7946. WGS84 and web mercator coordinates look alike but are not interchangeable.

## Sample output

```
votic [repair] point #1: degrees-minutes-seconds strings use several symbol conventio
votic [pass] point #2: polygons that cross the antimeridian need special handling
votic [repair] point #3: distance on a sphere is not Euclidean; haversine is the usua
votic [pass] point #4: GeoJSON puts longitude before latitude, the reverse of most 
votic [note] point #5: ring winding order matters in GeoJSON RFC 7946
votic [note] point #6: WGS84 and web mercator coordinates look alike but are not in
votic [note] point #7: degrees-minutes-seconds strings use several symbol conventio
votic [note] point #8: polygons that cross the antimeridian need special handling
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

votic only handles raster scan for geographic coordinates. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
