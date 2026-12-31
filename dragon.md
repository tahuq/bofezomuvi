# jaqup

jaqup is a Python utility that inspects URLs for semicolon guard issues and returns a precise exit code.

jaqup - semicolon guard for URLs, in Python


## Links

- [Releases](https://github.com/tahuq/bofezomuvi/releases) and [wiki](https://github.com/tahuq/bofezomuvi/wiki)

## Running it

```sh
python -m jaqup sample.url
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

Background. Query parameter order is not significant to most servers but breaks naive caching. On top of that, the WHATWG URL standard and RFC 3986 parse some inputs differently.

## Getting it

```sh
pip install git+https://github.com/tahuq/bofezomuvi
```

Single file, standard library only. Works on Python 3.10 or newer.

## What it catches

- Percent-encoding is case-insensitive in hex digits but many tools compare bytes.
- A path of /a/../b normalizes to /b, which some proxies skip.
- Internationalized domain names are compared in punycode form.
- Default ports (80, 443) are usually dropped in canonical form.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N URLs |

## Known gaps

Malformed URLs are flagged, not repaired.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

Bug reports with a tiny reproducing URL get fixed first.

## Notes on URLs

Query parameter order is not significant to most servers but breaks naive caching. The WHATWG URL standard and RFC 3986 parse some inputs differently. Percent-encoding is case-insensitive in hex digits but many tools compare bytes. A path of /a/../b normalizes to /b, which some proxies skip. Internationalized domain names are compared in punycode form. Default ports (80, 443) are usually dropped in canonical form.

## Sample output

```
jaqup [repair] URL #1: query parameter order is not significant to most servers but
jaqup [repair] URL #2: the WHATWG URL standard and RFC 3986 parse some inputs diffe
jaqup [pass] URL #3: percent-encoding is case-insensitive in hex digits but many 
jaqup [note] URL #4: a path of /a/../b normalizes to /b, which some proxies skip
jaqup [note] URL #5: internationalized domain names are compared in punycode form
jaqup [repair] URL #6: default ports (80, 443) are usually dropped in canonical for
jaqup [note] URL #7: query parameter order is not significant to most servers but
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Flags only, no config file. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
