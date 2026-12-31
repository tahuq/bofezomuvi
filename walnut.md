# dageq

dageq is a Python utility that inspects TOML files for tablehdr watch issues and returns a precise exit code.

dageq - tablehdr watch for TOML files, in Python


## Links

- [Releases](https://github.com/tahuq/bofezomuvi/releases) and [wiki](https://github.com/tahuq/bofezomuvi/wiki)

## Motivation

Background. Inline tables cannot span multiple lines in TOML 1.0. On top of that, local date-times carry no offset and are easy to misread as UTC.

## Getting it

```sh
pip install git+https://github.com/tahuq/bofezomuvi
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m dageq sample.toml
```

From code:

```python
from main import run

code = run(["--write", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N tables |
| `--fail-fast` | stop at the first finding |

## What it catches

- Dotted keys and table headers can define the same table in conflicting ways.
- A table cannot be defined twice, even with the same keys.
- Integers are 64-bit, so larger values must be strings.

## Questions

**How big can inputs be?**
Inputs are processed table by table, so size is bounded by disk, not memory.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Bug reports with a tiny reproducing table get fixed first.

## Notes on TOML files

Inline tables cannot span multiple lines in TOML 1.0. Local date-times carry no offset and are easy to misread as UTC. Dotted keys and table headers can define the same table in conflicting ways. A table cannot be defined twice, even with the same keys. Integers are 64-bit, so larger values must be strings. Arrays of tables ([[x]]) and plain arrays look similar but behave differently.

## Sample output

```
dageq [note] table #1: inline tables cannot span multiple lines in TOML 1.0
dageq [note] table #2: local date-times carry no offset and are easy to misread as 
dageq [repair] table #3: dotted keys and table headers can define the same table in c
dageq [repair] table #4: a table cannot be defined twice, even with the same keys
dageq [note] table #5: integers are 64-bit, so larger values must be strings
dageq [note] table #6: arrays of tables ([[x]]) and plain arrays look similar but b
dageq [repair] table #7: inline tables cannot span multiple lines in TOML 1.0
dageq [repair] table #8: local date-times carry no offset and are easy to misread as 
dageq [pass] table #9: dotted keys and table headers can define the same table in c
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
