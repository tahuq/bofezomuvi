# leweg

I wrote leweg after the third time nullsender diff in email addresses and headers broke a release; it is one Python file.

leweg - nullsender diff for email addresses and headers, in Python


## Links

- [Releases](https://github.com/tahuq/bofezomuvi/releases) and [wiki](https://github.com/tahuq/bofezomuvi/wiki)

## Getting it

```sh
pip install git+https://github.com/tahuq/bofezomuvi
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m leweg sample.email
```

From code:

```python
from main import run

code = run(["--write", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |

## Motivation

Background. Header lines must be folded under 998 characters. On top of that, display names with commas must be quoted.

## What it catches

- Plus addressing (user+tag) is supported by many providers but not all.
- Internationalized addresses need SMTPUTF8 support end to end.
- A valid syntax says nothing about whether the mailbox exists.
- The local part is case-sensitive by spec but almost never in practice.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Will it modify my email addresses and headers?**
No. `--write` creates a separate file and leaves the original alone.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on email addresses and headers

Header lines must be folded under 998 characters. Display names with commas must be quoted. Plus addressing (user+tag) is supported by many providers but not all. Internationalized addresses need SMTPUTF8 support end to end. A valid syntax says nothing about whether the mailbox exists. The local part is case-sensitive by spec but almost never in practice.

## Sample output

```
leweg [repair] address #1: header lines must be folded under 998 characters
leweg [repair] address #2: display names with commas must be quoted
leweg [repair] address #3: plus addressing (user+tag) is supported by many providers bu
leweg [note] address #4: internationalized addresses need SMTPUTF8 support end to end
leweg [note] address #5: a valid syntax says nothing about whether the mailbox exists
leweg [repair] address #6: the local part is case-sensitive by spec but almost never in
leweg [repair] address #7: header lines must be folded under 998 characters
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Output is ordered and reproducible. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.
