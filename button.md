# donad

I wrote donad after the third time lineend lint in email addresses and headers broke a release; it is one Python file.

donad - lineend lint for email addresses and headers, in Python


## Links

- [Releases](https://github.com/tahuq/bofezomuvi/releases) and [wiki](https://github.com/tahuq/bofezomuvi/wiki)

## Motivation

The short version: a valid syntax says nothing about whether the mailbox exists. Also, plus addressing (user+tag) is supported by many providers but not all.

## Getting it

```sh
pip install git+https://github.com/tahuq/bofezomuvi
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m donad sample.email
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N addresss |

## What it catches

- Internationalized addresses need SMTPUTF8 support end to end.
- Header lines must be folded under 998 characters.
- Display names with commas must be quoted.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**How big can inputs be?**
Inputs are processed address by address, so size is bounded by disk, not memory.


## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Bug reports with a tiny reproducing address get fixed first.

## Notes on email addresses and headers

A valid syntax says nothing about whether the mailbox exists. Plus addressing (user+tag) is supported by many providers but not all. Internationalized addresses need SMTPUTF8 support end to end. Header lines must be folded under 998 characters. Display names with commas must be quoted. The local part is case-sensitive by spec but almost never in practice.

## Sample output

```
donad [note] address #1: a valid syntax says nothing about whether the mailbox exists
donad [pass] address #2: plus addressing (user+tag) is supported by many providers bu
donad [pass] address #3: internationalized addresses need SMTPUTF8 support end to end
donad [repair] address #4: header lines must be folded under 998 characters
donad [repair] address #5: display names with commas must be quoted
donad [pass] address #6: the local part is case-sensitive by spec but almost never in
donad [repair] address #7: a valid syntax says nothing about whether the mailbox exists
donad [note] address #8: plus addressing (user+tag) is supported by many providers bu
donad [repair] address #9: internationalized addresses need SMTPUTF8 support end to end
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Strict by default, with flags to loosen. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
