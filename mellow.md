# gireh

I wrote gireh after the third time keyusage audit in TLS certificates broke a release; it is one Python file.

gireh - keyusage audit for TLS certificates, in Python


## Links

- [Releases](https://github.com/tahuq/bofezomuvi/releases) and [wiki](https://github.com/tahuq/bofezomuvi/wiki)

## Motivation

Background. Wildcards cover exactly one label, not sub-subdomains. On top of that, intermediate certificates must be sent by the server; clients rarely fetch them.

## Running it

```sh
python -m gireh sample.tls
```

From code:

```python
from main import run

code = run(["--write", "sample.tls"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- PEM bundles can hold certificates in any order, but servers expect leaf first.
- The subject CN is ignored by modern clients when a SAN extension is present.
- Public certificate lifetimes are capped and keep getting shorter.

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

Malformed certificates are flagged, not repaired.

## Helping out

Bug reports with a tiny reproducing certificate get fixed first.

## Notes on TLS certificates

Wildcards cover exactly one label, not sub-subdomains. Intermediate certificates must be sent by the server; clients rarely fetch them. PEM bundles can hold certificates in any order, but servers expect leaf first. The subject CN is ignored by modern clients when a SAN extension is present. Public certificate lifetimes are capped and keep getting shorter. Clock skew on a client makes a fresh certificate look not-yet-valid.

## Sample output

```
gireh [note] certificate #1: wildcards cover exactly one label, not sub-subdomains
gireh [pass] certificate #2: intermediate certificates must be sent by the server; client
gireh [pass] certificate #3: PEM bundles can hold certificates in any order, but servers 
gireh [note] certificate #4: the subject CN is ignored by modern clients when a SAN exten
gireh [pass] certificate #5: public certificate lifetimes are capped and keep getting sho
gireh [note] certificate #6: clock skew on a client makes a fresh certificate look not-ye
gireh [pass] certificate #7: wildcards cover exactly one label, not sub-subdomains
gireh [pass] certificate #8: intermediate certificates must be sent by the server; client
gireh [repair] certificate #9: PEM bundles can hold certificates in any order, but servers 
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

gireh only handles keyusage audit for TLS certificates. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
