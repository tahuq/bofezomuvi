# civis

I wrote civis after the third time helo count in email addresses and headers broke a release; it is one Python file.

civis - helo count for email addresses and headers, in Python


## Links

- [Releases](https://github.com/tahuq/bofezomuvi/releases) and [wiki](https://github.com/tahuq/bofezomuvi/wiki)

## Motivation

Background. Header lines must be folded under 998 characters. On top of that, a valid syntax says nothing about whether the mailbox exists.

## Running it

```sh
python -m civis sample.email
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Plus addressing (user+tag) is supported by many providers but not all.
- The local part is case-sensitive by spec but almost never in practice.
- Display names with commas must be quoted.

## Getting it

```sh
pip install git+https://github.com/tahuq/bofezomuvi
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on email addresses and headers

Header lines must be folded under 998 characters. A valid syntax says nothing about whether the mailbox exists. Plus addressing (user+tag) is supported by many providers but not all. The local part is case-sensitive by spec but almost never in practice. Display names with commas must be quoted. Internationalized addresses need SMTPUTF8 support end to end.

## Sample output

```
civis [repair] address #1: header lines must be folded under 998 characters
civis [pass] address #2: a valid syntax says nothing about whether the mailbox exists
civis [pass] address #3: plus addressing (user+tag) is supported by many providers bu
civis [note] address #4: the local part is case-sensitive by spec but almost never in
civis [note] address #5: display names with commas must be quoted
civis [repair] address #6: internationalized addresses need SMTPUTF8 support end to end
civis [note] address #7: header lines must be folded under 998 characters
civis [repair] address #8: a valid syntax says nothing about whether the mailbox exists
civis [note] address #9: plus addressing (user+tag) is supported by many providers bu
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Flags only, no config file. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

civis only handles helo count for email addresses and headers. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
