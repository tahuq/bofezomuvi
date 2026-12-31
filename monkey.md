# vucuc

vucuc is a TypeScript utility that inspects version strings for minorbump sort issues and returns a precise exit code.

vucuc - minorbump sort for version strings, in TypeScript


## Links

- [Releases](https://github.com/tahuq/bofezomuvi/releases) and [wiki](https://github.com/tahuq/bofezomuvi/wiki)

## Motivation

It is easy to assume this is solved. It is not: pre-release versions sort before the release with the same core version, while caret ranges treat 0.x versions differently from 1.x and above.

## Running it

```sh
npx vucuc sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Leading zeros in numeric fields are invalid.
- A leading v is common in tags but not part of the semver grammar.
- Build metadata after + is ignored for precedence.
- Numeric pre-release identifiers compare numerically, others lexically.

## Getting it

```sh
npm install github:tahuq/bofezomuvi
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Bug reports with a tiny reproducing version get fixed first.

## Notes on version strings

Pre-release versions sort before the release with the same core version. Caret ranges treat 0.x versions differently from 1.x and above. Leading zeros in numeric fields are invalid. A leading v is common in tags but not part of the semver grammar. Build metadata after + is ignored for precedence. Numeric pre-release identifiers compare numerically, others lexically.

## Sample output

```
vucuc [repair] version #1: pre-release versions sort before the release with the same c
vucuc [note] version #2: caret ranges treat 0.x versions differently from 1.x and abo
vucuc [note] version #3: leading zeros in numeric fields are invalid
vucuc [pass] version #4: a leading v is common in tags but not part of the semver gra
vucuc [pass] version #5: build metadata after + is ignored for precedence
vucuc [repair] version #6: numeric pre-release identifiers compare numerically, others 
vucuc [note] version #7: pre-release versions sort before the release with the same c
vucuc [pass] version #8: caret ranges treat 0.x versions differently from 1.x and abo
vucuc [note] version #9: leading zeros in numeric fields are invalid
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

vucuc only handles minorbump sort for version strings. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
