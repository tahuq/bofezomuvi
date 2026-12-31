# qihuw

I wrote qihuw after the third time tablehdr guard in TOML files broke a release; it is one Python file.

qihuw - tablehdr guard for TOML files, in Python


## Links

- [Releases](https://github.com/tahuq/bofezomuvi/releases) and [wiki](https://github.com/tahuq/bofezomuvi/wiki)

## Getting it

```sh
pip install git+https://github.com/tahuq/bofezomuvi
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m qihuw sample.toml
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N tables |
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |

## Motivation

It is easy to assume this is solved. It is not: a table cannot be defined twice, even with the same keys, while inline tables cannot span multiple lines in TOML 1.0.

## What it catches

- Local date-times carry no offset and are easy to misread as UTC.
- Integers are 64-bit, so larger values must be strings.
- Dotted keys and table headers can define the same table in conflicting ways.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

Bug reports with a tiny reproducing table get fixed first.

## Notes on TOML files

A table cannot be defined twice, even with the same keys. Inline tables cannot span multiple lines in TOML 1.0. Local date-times carry no offset and are easy to misread as UTC. Integers are 64-bit, so larger values must be strings. Dotted keys and table headers can define the same table in conflicting ways. Arrays of tables ([[x]]) and plain arrays look similar but behave differently.

## Sample output

```
qihuw [note] table #1: a table cannot be defined twice, even with the same keys
qihuw [note] table #2: inline tables cannot span multiple lines in TOML 1.0
qihuw [note] table #3: local date-times carry no offset and are easy to misread as 
qihuw [pass] table #4: integers are 64-bit, so larger values must be strings
qihuw [pass] table #5: dotted keys and table headers can define the same table in c
qihuw [repair] table #6: arrays of tables ([[x]]) and plain arrays look similar but b
qihuw [note] table #7: a table cannot be defined twice, even with the same keys
qihuw [repair] table #8: inline tables cannot span multiple lines in TOML 1.0
qihuw [pass] table #9: local date-times carry no offset and are easy to misread as 
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Flags only, no config file. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
