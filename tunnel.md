# wegel

I wrote wegel after the third time sslv3 diff in TLS certificates broke a release; it is one Python file.

wegel - sslv3 diff for TLS certificates, in Python


## Links

- [Releases](https://github.com/tahuq/bofezomuvi/releases) and [wiki](https://github.com/tahuq/bofezomuvi/wiki)

## Motivation

The short version: the subject CN is ignored by modern clients when a SAN extension is present. Also, wildcards cover exactly one label, not sub-subdomains.

## Running it

```sh
python -m wegel sample.tls
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.tls"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Public certificate lifetimes are capped and keep getting shorter.
- Clock skew on a client makes a fresh certificate look not-yet-valid.
- Intermediate certificates must be sent by the server; clients rarely fetch them.

## Getting it

```sh
pip install git+https://github.com/tahuq/bofezomuvi
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N certificates |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Bug reports with a tiny reproducing certificate get fixed first.

## Notes on TLS certificates

The subject CN is ignored by modern clients when a SAN extension is present. Wildcards cover exactly one label, not sub-subdomains. Public certificate lifetimes are capped and keep getting shorter. Clock skew on a client makes a fresh certificate look not-yet-valid. Intermediate certificates must be sent by the server; clients rarely fetch them. PEM bundles can hold certificates in any order, but servers expect leaf first.

## Sample output

```
wegel [repair] certificate #1: the subject CN is ignored by modern clients when a SAN exten
wegel [repair] certificate #2: wildcards cover exactly one label, not sub-subdomains
wegel [repair] certificate #3: public certificate lifetimes are capped and keep getting sho
wegel [pass] certificate #4: clock skew on a client makes a fresh certificate look not-ye
wegel [pass] certificate #5: intermediate certificates must be sent by the server; client
wegel [repair] certificate #6: PEM bundles can hold certificates in any order, but servers 
wegel [note] certificate #7: the subject CN is ignored by modern clients when a SAN exten
wegel [note] certificate #8: wildcards cover exactly one label, not sub-subdomains
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.
