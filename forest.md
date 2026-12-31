# zupux

zupux is a Python utility that inspects geographic coordinates for tolerance sort issues and returns a precise exit code.

zupux - tolerance sort for geographic coordinates, in Python


## Links

- [Releases](https://github.com/tahuq/bofezomuvi/releases) and [wiki](https://github.com/tahuq/bofezomuvi/wiki)

## Motivation

It is easy to assume this is solved. It is not: GeoJSON puts longitude before latitude, the reverse of most maps, while degrees-minutes-seconds strings use several symbol conventions.

## Running it

```sh
python -m zupux sample.geo
```

From code:

```python
from main import run

code = run(["--write", "sample.geo"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Ring winding order matters in GeoJSON RFC 7946.
- WGS84 and web mercator coordinates look alike but are not interchangeable.
- Distance on a sphere is not Euclidean; haversine is the usual approximation.

## Getting it

```sh
pip install git+https://github.com/tahuq/bofezomuvi
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Bug reports with a tiny reproducing point get fixed first.

## Notes on geographic coordinates

GeoJSON puts longitude before latitude, the reverse of most maps. Degrees-minutes-seconds strings use several symbol conventions. Ring winding order matters in GeoJSON RFC 7946. WGS84 and web mercator coordinates look alike but are not interchangeable. Distance on a sphere is not Euclidean; haversine is the usual approximation. Polygons that cross the antimeridian need special handling.

## Sample output

```
zupux [note] point #1: GeoJSON puts longitude before latitude, the reverse of most 
zupux [note] point #2: degrees-minutes-seconds strings use several symbol conventio
zupux [repair] point #3: ring winding order matters in GeoJSON RFC 7946
zupux [repair] point #4: WGS84 and web mercator coordinates look alike but are not in
zupux [pass] point #5: distance on a sphere is not Euclidean; haversine is the usua
zupux [repair] point #6: polygons that cross the antimeridian need special handling
zupux [repair] point #7: GeoJSON puts longitude before latitude, the reverse of most 
zupux [note] point #8: degrees-minutes-seconds strings use several symbol conventio
zupux [note] point #9: ring winding order matters in GeoJSON RFC 7946
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

zupux only handles tolerance sort for geographic coordinates. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
