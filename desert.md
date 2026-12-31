# howek

I wrote howek after the third time pushstate report in URLs broke a release; it is one Python file.

howek - pushstate report for URLs, in Python


## Links

- [Releases](https://github.com/tahuq/bofezomuvi/releases) and [wiki](https://github.com/tahuq/bofezomuvi/wiki)

## Motivation

It is easy to assume this is solved. It is not: internationalized domain names are compared in punycode form, while the WHATWG URL standard and RFC 3986 parse some inputs differently.

## Running it

```sh
python -m howek sample.url
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- A path of /a/../b normalizes to /b, which some proxies skip.
- Default ports (80, 443) are usually dropped in canonical form.
- Query parameter order is not significant to most servers but breaks naive caching.

## Getting it

```sh
pip install git+https://github.com/tahuq/bofezomuvi
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N URLs |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Bug reports with a tiny reproducing URL get fixed first.

## Notes on URLs

Internationalized domain names are compared in punycode form. The WHATWG URL standard and RFC 3986 parse some inputs differently. A path of /a/../b normalizes to /b, which some proxies skip. Default ports (80, 443) are usually dropped in canonical form. Query parameter order is not significant to most servers but breaks naive caching. Percent-encoding is case-insensitive in hex digits but many tools compare bytes.

## Sample output

```
howek [note] URL #1: internationalized domain names are compared in punycode form
howek [pass] URL #2: the WHATWG URL standard and RFC 3986 parse some inputs diffe
howek [pass] URL #3: a path of /a/../b normalizes to /b, which some proxies skip
howek [pass] URL #4: default ports (80, 443) are usually dropped in canonical for
howek [note] URL #5: query parameter order is not significant to most servers but
howek [pass] URL #6: percent-encoding is case-insensitive in hex digits but many 
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Flags only, no config file. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

howek only handles pushstate report for URLs. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.

## Scope

howek only handles pushstate report for URLs. Anything else is left to other tools.
