# ginej

I wrote ginej after the third time preheader score in email addresses and headers broke a release; it is one Python file.

ginej - preheader score for email addresses and headers, in Python


## Links

- [Releases](https://github.com/tahuq/bofezomuvi/releases) and [wiki](https://github.com/tahuq/bofezomuvi/wiki)

## Getting it

```sh
pip install git+https://github.com/tahuq/bofezomuvi
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m ginej sample.email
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
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N addresss |
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |

## Motivation

The short version: internationalized addresses need SMTPUTF8 support end to end. Also, a valid syntax says nothing about whether the mailbox exists.

## What it catches

- Header lines must be folded under 998 characters.
- Plus addressing (user+tag) is supported by many providers but not all.
- The local part is case-sensitive by spec but almost never in practice.
- Display names with commas must be quoted.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Will it modify my email addresses and headers?**
No. `--write` creates a separate file and leaves the original alone.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

Patches with a fixture are easy to merge.

## Notes on email addresses and headers

Internationalized addresses need SMTPUTF8 support end to end. A valid syntax says nothing about whether the mailbox exists. Header lines must be folded under 998 characters. Plus addressing (user+tag) is supported by many providers but not all. The local part is case-sensitive by spec but almost never in practice. Display names with commas must be quoted.

## Sample output

```
ginej [pass] address #1: internationalized addresses need SMTPUTF8 support end to end
ginej [repair] address #2: a valid syntax says nothing about whether the mailbox exists
ginej [pass] address #3: header lines must be folded under 998 characters
ginej [repair] address #4: plus addressing (user+tag) is supported by many providers bu
ginej [repair] address #5: the local part is case-sensitive by spec but almost never in
ginej [repair] address #6: display names with commas must be quoted
ginej [note] address #7: internationalized addresses need SMTPUTF8 support end to end
ginej [repair] address #8: a valid syntax says nothing about whether the mailbox exists
ginej [pass] address #9: header lines must be folded under 998 characters
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
