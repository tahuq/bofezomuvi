# renic

renic is a Python utility that inspects TLS certificates for pkcs12 report issues and returns a precise exit code.

renic - pkcs12 report for TLS certificates, in Python


## Links

- [Releases](https://github.com/tahuq/bofezomuvi/releases) and [wiki](https://github.com/tahuq/bofezomuvi/wiki)

## Motivation

It is easy to assume this is solved. It is not: the subject CN is ignored by modern clients when a SAN extension is present, while PEM bundles can hold certificates in any order, but servers expect leaf first.

## Running it

```sh
python -m renic sample.tls
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.tls"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Public certificate lifetimes are capped and keep getting shorter.
- Wildcards cover exactly one label, not sub-subdomains.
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
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Bug reports with a tiny reproducing certificate get fixed first.

## Notes on TLS certificates

The subject CN is ignored by modern clients when a SAN extension is present. PEM bundles can hold certificates in any order, but servers expect leaf first. Public certificate lifetimes are capped and keep getting shorter. Wildcards cover exactly one label, not sub-subdomains. Clock skew on a client makes a fresh certificate look not-yet-valid. Intermediate certificates must be sent by the server; clients rarely fetch them.

## Sample output

```
renic [note] certificate #1: the subject CN is ignored by modern clients when a SAN exten
renic [repair] certificate #2: PEM bundles can hold certificates in any order, but servers 
renic [repair] certificate #3: public certificate lifetimes are capped and keep getting sho
renic [pass] certificate #4: wildcards cover exactly one label, not sub-subdomains
renic [pass] certificate #5: clock skew on a client makes a fresh certificate look not-ye
renic [note] certificate #6: intermediate certificates must be sent by the server; client
renic [note] certificate #7: the subject CN is ignored by modern clients when a SAN exten
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

renic only handles pkcs12 report for TLS certificates. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
