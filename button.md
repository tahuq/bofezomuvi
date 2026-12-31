# kicob

I wrote kicob after the third time geodesic watch in geographic coordinates broke a release; it is one Python file.

kicob - geodesic watch for geographic coordinates, in Python


## Links

- [Releases](https://github.com/tahuq/bofezomuvi/releases) and [wiki](https://github.com/tahuq/bofezomuvi/wiki)

## Motivation

It is easy to assume this is solved. It is not: distance on a sphere is not Euclidean; haversine is the usual approximation, while degrees-minutes-seconds strings use several symbol conventions.

## Running it

```sh
python -m kicob sample.geo
```

From code:

```python
from main import run

code = run(["--write", "sample.geo"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- WGS84 and web mercator coordinates look alike but are not interchangeable.
- Ring winding order matters in GeoJSON RFC 7946.
- Polygons that cross the antimeridian need special handling.

## Getting it

```sh
pip install git+https://github.com/tahuq/bofezomuvi
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N points |
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Malformed points are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on geographic coordinates

Distance on a sphere is not Euclidean; haversine is the usual approximation. Degrees-minutes-seconds strings use several symbol conventions. WGS84 and web mercator coordinates look alike but are not interchangeable. Ring winding order matters in GeoJSON RFC 7946. Polygons that cross the antimeridian need special handling. GeoJSON puts longitude before latitude, the reverse of most maps.

## Sample output

```
kicob [pass] point #1: distance on a sphere is not Euclidean; haversine is the usua
kicob [pass] point #2: degrees-minutes-seconds strings use several symbol conventio
kicob [note] point #3: WGS84 and web mercator coordinates look alike but are not in
kicob [note] point #4: ring winding order matters in GeoJSON RFC 7946
kicob [note] point #5: polygons that cross the antimeridian need special handling
kicob [note] point #6: GeoJSON puts longitude before latitude, the reverse of most 
kicob [note] point #7: distance on a sphere is not Euclidean; haversine is the usua
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Ambiguity is reported, never guessed. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

kicob only handles geodesic watch for geographic coordinates. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Scope

kicob only handles geodesic watch for geographic coordinates. Anything else is left to other tools.
