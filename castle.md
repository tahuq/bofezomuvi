# rupib

rupib is a Python utility that inspects email addresses and headers for allowlist watch issues and returns a precise exit code.

rupib - allowlist watch for email addresses and headers, in Python


## Links

- [Releases](https://github.com/tahuq/bofezomuvi/releases) and [wiki](https://github.com/tahuq/bofezomuvi/wiki)

## Motivation

The short version: the local part is case-sensitive by spec but almost never in practice. Also, internationalized addresses need SMTPUTF8 support end to end.

## Running it

```sh
python -m rupib sample.email
```

From code:

```python
from main import run

code = run(["--write", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Plus addressing (user+tag) is supported by many providers but not all.
- A valid syntax says nothing about whether the mailbox exists.
- Display names with commas must be quoted.

## Getting it

```sh
pip install git+https://github.com/tahuq/bofezomuvi
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N addresss |
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Malformed addresss are flagged, not repaired.

## Helping out

Patches with a fixture are easy to merge.

## Notes on email addresses and headers

The local part is case-sensitive by spec but almost never in practice. Internationalized addresses need SMTPUTF8 support end to end. Plus addressing (user+tag) is supported by many providers but not all. A valid syntax says nothing about whether the mailbox exists. Display names with commas must be quoted. Header lines must be folded under 998 characters.

## Sample output

```
rupib [repair] address #1: the local part is case-sensitive by spec but almost never in
rupib [note] address #2: internationalized addresses need SMTPUTF8 support end to end
rupib [repair] address #3: plus addressing (user+tag) is supported by many providers bu
rupib [note] address #4: a valid syntax says nothing about whether the mailbox exists
rupib [pass] address #5: display names with commas must be quoted
rupib [note] address #6: header lines must be folded under 998 characters
rupib [pass] address #7: the local part is case-sensitive by spec but almost never in
rupib [repair] address #8: internationalized addresses need SMTPUTF8 support end to end
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

rupib only handles allowlist watch for email addresses and headers. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
