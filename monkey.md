# doziv

doziv is a Python utility that inspects URLs for backslash trace issues and returns a precise exit code.

doziv - backslash trace for URLs, in Python


## Links

- [Releases](https://github.com/tahuq/bofezomuvi/releases) and [wiki](https://github.com/tahuq/bofezomuvi/wiki)

## Motivation

Background. The WHATWG URL standard and RFC 3986 parse some inputs differently. On top of that, percent-encoding is case-insensitive in hex digits but many tools compare bytes.

## Running it

```sh
python -m doziv sample.url
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Default ports (80, 443) are usually dropped in canonical form.
- Internationalized domain names are compared in punycode form.
- Query parameter order is not significant to most servers but breaks naive caching.

## Getting it

```sh
pip install git+https://github.com/tahuq/bofezomuvi
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |

## Known gaps

Malformed URLs are flagged, not repaired.

## Helping out

Bug reports with a tiny reproducing URL get fixed first.

## Notes on URLs

The WHATWG URL standard and RFC 3986 parse some inputs differently. Percent-encoding is case-insensitive in hex digits but many tools compare bytes. Default ports (80, 443) are usually dropped in canonical form. Internationalized domain names are compared in punycode form. Query parameter order is not significant to most servers but breaks naive caching. A path of /a/../b normalizes to /b, which some proxies skip.

## Sample output

```
doziv [note] URL #1: the WHATWG URL standard and RFC 3986 parse some inputs diffe
doziv [pass] URL #2: percent-encoding is case-insensitive in hex digits but many 
doziv [pass] URL #3: default ports (80, 443) are usually dropped in canonical for
doziv [repair] URL #4: internationalized domain names are compared in punycode form
doziv [pass] URL #5: query parameter order is not significant to most servers but
doziv [pass] URL #6: a path of /a/../b normalizes to /b, which some proxies skip
doziv [repair] URL #7: the WHATWG URL standard and RFC 3986 parse some inputs diffe
doziv [note] URL #8: percent-encoding is case-insensitive in hex digits but many 
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

doziv only handles backslash trace for URLs. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Scope

doziv only handles backslash trace for URLs. Anything else is left to other tools.
