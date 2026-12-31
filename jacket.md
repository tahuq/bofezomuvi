# dopon

I wrote dopon after the third time roundtrip fix in TOML files broke a release; it is one Python file.

dopon - roundtrip fix for TOML files, in Python


## Links

- [Releases](https://github.com/tahuq/bofezomuvi/releases) and [wiki](https://github.com/tahuq/bofezomuvi/wiki)

## Motivation

The short version: arrays of tables ([[x]]) and plain arrays look similar but behave differently. Also, dotted keys and table headers can define the same table in conflicting ways.

## Running it

```sh
python -m dopon sample.toml
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Local date-times carry no offset and are easy to misread as UTC.
- Integers are 64-bit, so larger values must be strings.
- A table cannot be defined twice, even with the same keys.

## Getting it

```sh
pip install git+https://github.com/tahuq/bofezomuvi
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N tables |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Bug reports with a tiny reproducing table get fixed first.

## Notes on TOML files

Arrays of tables ([[x]]) and plain arrays look similar but behave differently. Dotted keys and table headers can define the same table in conflicting ways. Local date-times carry no offset and are easy to misread as UTC. Integers are 64-bit, so larger values must be strings. A table cannot be defined twice, even with the same keys. Inline tables cannot span multiple lines in TOML 1.0.

## Sample output

```
dopon [repair] table #1: arrays of tables ([[x]]) and plain arrays look similar but b
dopon [pass] table #2: dotted keys and table headers can define the same table in c
dopon [note] table #3: local date-times carry no offset and are easy to misread as 
dopon [note] table #4: integers are 64-bit, so larger values must be strings
dopon [note] table #5: a table cannot be defined twice, even with the same keys
dopon [pass] table #6: inline tables cannot span multiple lines in TOML 1.0
dopon [repair] table #7: arrays of tables ([[x]]) and plain arrays look similar but b
dopon [note] table #8: dotted keys and table headers can define the same table in c
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

dopon only handles roundtrip fix for TOML files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
