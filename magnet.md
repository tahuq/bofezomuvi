# qugab

qugab is a Python utility that inspects TOML files for redefine map issues and returns a precise exit code.

qugab - redefine map for TOML files, in Python


## Links

- [Releases](https://github.com/tahuq/bofezomuvi/releases) and [wiki](https://github.com/tahuq/bofezomuvi/wiki)

## Getting it

```sh
pip install git+https://github.com/tahuq/bofezomuvi
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m qugab sample.toml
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
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |

## Motivation

It is easy to assume this is solved. It is not: dotted keys and table headers can define the same table in conflicting ways, while a table cannot be defined twice, even with the same keys.

## What it catches

- Arrays of tables ([[x]]) and plain arrays look similar but behave differently.
- Integers are 64-bit, so larger values must be strings.
- Inline tables cannot span multiple lines in TOML 1.0.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on TOML files

Dotted keys and table headers can define the same table in conflicting ways. A table cannot be defined twice, even with the same keys. Arrays of tables ([[x]]) and plain arrays look similar but behave differently. Integers are 64-bit, so larger values must be strings. Inline tables cannot span multiple lines in TOML 1.0. Local date-times carry no offset and are easy to misread as UTC.

## Sample output

```
qugab [pass] table #1: dotted keys and table headers can define the same table in c
qugab [note] table #2: a table cannot be defined twice, even with the same keys
qugab [repair] table #3: arrays of tables ([[x]]) and plain arrays look similar but b
qugab [note] table #4: integers are 64-bit, so larger values must be strings
qugab [repair] table #5: inline tables cannot span multiple lines in TOML 1.0
qugab [pass] table #6: local date-times carry no offset and are easy to misread as 
qugab [note] table #7: dotted keys and table headers can define the same table in c
qugab [pass] table #8: a table cannot be defined twice, even with the same keys
qugab [repair] table #9: arrays of tables ([[x]]) and plain arrays look similar but b
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
