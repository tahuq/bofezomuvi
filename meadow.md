# femaq

I wrote femaq after the third time cert fix in TLS certificates broke a release; it is one Python file.

femaq - cert fix for TLS certificates, in Python


## Links

- [Releases](https://github.com/tahuq/bofezomuvi/releases) and [wiki](https://github.com/tahuq/bofezomuvi/wiki)

## Motivation

Background. Clock skew on a client makes a fresh certificate look not-yet-valid. On top of that, intermediate certificates must be sent by the server; clients rarely fetch them.

## Running it

```sh
python -m femaq sample.tls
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
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on TLS certificates

Clock skew on a client makes a fresh certificate look not-yet-valid. Intermediate certificates must be sent by the server; clients rarely fetch them. PEM bundles can hold certificates in any order, but servers expect leaf first. The subject CN is ignored by modern clients when a SAN extension is present. Public certificate lifetimes are capped and keep getting shorter. Wildcards cover exactly one label, not sub-subdomains.

## Sample output

```
femaq [repair] certificate #1: clock skew on a client makes a fresh certificate look not-ye
femaq [repair] certificate #2: intermediate certificates must be sent by the server; client
femaq [note] certificate #3: PEM bundles can hold certificates in any order, but servers 
femaq [repair] certificate #4: the subject CN is ignored by modern clients when a SAN exten
femaq [note] certificate #5: public certificate lifetimes are capped and keep getting sho
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

femaq only handles cert fix for TLS certificates. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
