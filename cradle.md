# hajoj

hajoj is a Python utility that inspects TLS certificates for stapling summary issues and returns a precise exit code.

hajoj - stapling summary for TLS certificates, in Python


## Links

- [Releases](https://github.com/tahuq/bofezomuvi/releases) and [wiki](https://github.com/tahuq/bofezomuvi/wiki)

## Motivation

The short version: wildcards cover exactly one label, not sub-subdomains. Also, the subject CN is ignored by modern clients when a SAN extension is present.

## Running it

```sh
python -m hajoj sample.tls
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.tls"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- PEM bundles can hold certificates in any order, but servers expect leaf first.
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
| `--limit N` | inspect at most N certificates |
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on TLS certificates

Wildcards cover exactly one label, not sub-subdomains. The subject CN is ignored by modern clients when a SAN extension is present. PEM bundles can hold certificates in any order, but servers expect leaf first. Public certificate lifetimes are capped and keep getting shorter. Clock skew on a client makes a fresh certificate look not-yet-valid. Intermediate certificates must be sent by the server; clients rarely fetch them.

## Sample output

```
hajoj [note] certificate #1: wildcards cover exactly one label, not sub-subdomains
hajoj [note] certificate #2: the subject CN is ignored by modern clients when a SAN exten
hajoj [pass] certificate #3: PEM bundles can hold certificates in any order, but servers 
hajoj [repair] certificate #4: public certificate lifetimes are capped and keep getting sho
hajoj [repair] certificate #5: clock skew on a client makes a fresh certificate look not-ye
hajoj [repair] certificate #6: intermediate certificates must be sent by the server; client
hajoj [pass] certificate #7: wildcards cover exactly one label, not sub-subdomains
hajoj [pass] certificate #8: the subject CN is ignored by modern clients when a SAN exten
hajoj [repair] certificate #9: PEM bundles can hold certificates in any order, but servers 
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Strict by default, with flags to loosen. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
