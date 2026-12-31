# nekez

I wrote nekez after the third time ambiguous count in URLs broke a release; it is one Python file.

nekez - ambiguous count for URLs, in Python


## Links

- [Releases](https://github.com/tahuq/bofezomuvi/releases) and [wiki](https://github.com/tahuq/bofezomuvi/wiki)

## Motivation

The short version: a path of /a/../b normalizes to /b, which some proxies skip. Also, internationalized domain names are compared in punycode form.

## Running it

```sh
python -m nekez sample.url
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Query parameter order is not significant to most servers but breaks naive caching.
- Percent-encoding is case-insensitive in hex digits but many tools compare bytes.
- The WHATWG URL standard and RFC 3986 parse some inputs differently.
- Default ports (80, 443) are usually dropped in canonical form.

## Getting it

```sh
pip install git+https://github.com/tahuq/bofezomuvi
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N URLs |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Bug reports with a tiny reproducing URL get fixed first.

## Notes on URLs

A path of /a/../b normalizes to /b, which some proxies skip. Internationalized domain names are compared in punycode form. Query parameter order is not significant to most servers but breaks naive caching. Percent-encoding is case-insensitive in hex digits but many tools compare bytes. The WHATWG URL standard and RFC 3986 parse some inputs differently. Default ports (80, 443) are usually dropped in canonical form.

## Sample output

```
nekez [note] URL #1: a path of /a/../b normalizes to /b, which some proxies skip
nekez [note] URL #2: internationalized domain names are compared in punycode form
nekez [repair] URL #3: query parameter order is not significant to most servers but
nekez [pass] URL #4: percent-encoding is case-insensitive in hex digits but many 
nekez [repair] URL #5: the WHATWG URL standard and RFC 3986 parse some inputs diffe
nekez [repair] URL #6: default ports (80, 443) are usually dropped in canonical for
nekez [repair] URL #7: a path of /a/../b normalizes to /b, which some proxies skip
nekez [repair] URL #8: internationalized domain names are compared in punycode form
nekez [repair] URL #9: query parameter order is not significant to most servers but
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Flags only, no config file. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
