# zuhuq

I wrote zuhuq after the third time dotseg report in URLs broke a release; it is one Python file.

zuhuq - dotseg report for URLs, in Python


## Links

- [Releases](https://github.com/tahuq/bofezomuvi/releases) and [wiki](https://github.com/tahuq/bofezomuvi/wiki)

## Motivation

Background. Query parameter order is not significant to most servers but breaks naive caching. On top of that, the WHATWG URL standard and RFC 3986 parse some inputs differently.

## Getting it

```sh
pip install git+https://github.com/tahuq/bofezomuvi
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m zuhuq sample.url
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N URLs |

## What it catches

- A path of /a/../b normalizes to /b, which some proxies skip.
- Internationalized domain names are compared in punycode form.
- Default ports (80, 443) are usually dropped in canonical form.

## Questions

**Will it modify my URLs?**
No. `--write` creates a separate file and leaves the original alone.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**How big can inputs be?**
Inputs are processed URL by URL, so size is bounded by disk, not memory.


## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on URLs

Query parameter order is not significant to most servers but breaks naive caching. The WHATWG URL standard and RFC 3986 parse some inputs differently. A path of /a/../b normalizes to /b, which some proxies skip. Internationalized domain names are compared in punycode form. Default ports (80, 443) are usually dropped in canonical form. Percent-encoding is case-insensitive in hex digits but many tools compare bytes.

## Sample output

```
zuhuq [repair] URL #1: query parameter order is not significant to most servers but
zuhuq [repair] URL #2: the WHATWG URL standard and RFC 3986 parse some inputs diffe
zuhuq [pass] URL #3: a path of /a/../b normalizes to /b, which some proxies skip
zuhuq [repair] URL #4: internationalized domain names are compared in punycode form
zuhuq [repair] URL #5: default ports (80, 443) are usually dropped in canonical for
zuhuq [repair] URL #6: percent-encoding is case-insensitive in hex digits but many 
zuhuq [repair] URL #7: query parameter order is not significant to most servers but
zuhuq [pass] URL #8: the WHATWG URL standard and RFC 3986 parse some inputs diffe
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
