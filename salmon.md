# naxuw

naxuw is a Python utility that inspects TLS certificates for ecdh audit issues and returns a precise exit code.

naxuw - ecdh audit for TLS certificates, in Python


## Links

- [Releases](https://github.com/tahuq/bofezomuvi/releases) and [wiki](https://github.com/tahuq/bofezomuvi/wiki)

## Motivation

Background. The subject CN is ignored by modern clients when a SAN extension is present. On top of that, public certificate lifetimes are capped and keep getting shorter.

## Running it

```sh
python -m naxuw sample.tls
```

From code:

```python
from main import run

code = run(["--write", "sample.tls"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Wildcards cover exactly one label, not sub-subdomains.
- Intermediate certificates must be sent by the server; clients rarely fetch them.
- Clock skew on a client makes a fresh certificate look not-yet-valid.

## Getting it

```sh
pip install git+https://github.com/tahuq/bofezomuvi
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on TLS certificates

The subject CN is ignored by modern clients when a SAN extension is present. Public certificate lifetimes are capped and keep getting shorter. Wildcards cover exactly one label, not sub-subdomains. Intermediate certificates must be sent by the server; clients rarely fetch them. Clock skew on a client makes a fresh certificate look not-yet-valid. PEM bundles can hold certificates in any order, but servers expect leaf first.

## Sample output

```
naxuw [note] certificate #1: the subject CN is ignored by modern clients when a SAN exten
naxuw [note] certificate #2: public certificate lifetimes are capped and keep getting sho
naxuw [pass] certificate #3: wildcards cover exactly one label, not sub-subdomains
naxuw [repair] certificate #4: intermediate certificates must be sent by the server; client
naxuw [pass] certificate #5: clock skew on a client makes a fresh certificate look not-ye
naxuw [pass] certificate #6: PEM bundles can hold certificates in any order, but servers 
naxuw [pass] certificate #7: the subject CN is ignored by modern clients when a SAN exten
naxuw [repair] certificate #8: public certificate lifetimes are capped and keep getting sho
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

naxuw only handles ecdh audit for TLS certificates. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
