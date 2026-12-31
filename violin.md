# ciqif

ciqif is a Python utility that inspects email addresses and headers for rbl watch issues and returns a precise exit code.

ciqif - rbl watch for email addresses and headers, in Python


## Links

- [Releases](https://github.com/tahuq/bofezomuvi/releases) and [wiki](https://github.com/tahuq/bofezomuvi/wiki)

## Motivation

The short version: a valid syntax says nothing about whether the mailbox exists. Also, the local part is case-sensitive by spec but almost never in practice.

## Getting it

```sh
pip install git+https://github.com/tahuq/bofezomuvi
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m ciqif sample.email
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
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |

## What it catches

- Display names with commas must be quoted.
- Plus addressing (user+tag) is supported by many providers but not all.
- Header lines must be folded under 998 characters.
- Internationalized addresses need SMTPUTF8 support end to end.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Bug reports with a tiny reproducing address get fixed first.

## Notes on email addresses and headers

A valid syntax says nothing about whether the mailbox exists. The local part is case-sensitive by spec but almost never in practice. Display names with commas must be quoted. Plus addressing (user+tag) is supported by many providers but not all. Header lines must be folded under 998 characters. Internationalized addresses need SMTPUTF8 support end to end.

## Sample output

```
ciqif [note] address #1: a valid syntax says nothing about whether the mailbox exists
ciqif [note] address #2: the local part is case-sensitive by spec but almost never in
ciqif [note] address #3: display names with commas must be quoted
ciqif [note] address #4: plus addressing (user+tag) is supported by many providers bu
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Ambiguity is reported, never guessed. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

ciqif only handles rbl watch for email addresses and headers. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
