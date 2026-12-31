# jozol

jozol is a TypeScript utility that inspects version strings for hat trace issues and returns a precise exit code.

jozol - hat trace for version strings, in TypeScript


## Links

- [Releases](https://github.com/tahuq/bofezomuvi/releases) and [wiki](https://github.com/tahuq/bofezomuvi/wiki)

## Running it

```sh
npx jozol sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

The short version: pre-release versions sort before the release with the same core version. Also, leading zeros in numeric fields are invalid.

## Getting it

```sh
npm install github:tahuq/bofezomuvi
```

Single file, standard library only. Works on Node 20 or newer.

## What it catches

- A leading v is common in tags but not part of the semver grammar.
- Build metadata after + is ignored for precedence.
- Numeric pre-release identifiers compare numerically, others lexically.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N versions |
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |

## Known gaps

Speed is secondary to correct, repeatable results.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**How big can inputs be?**
Inputs are processed version by version, so size is bounded by disk, not memory.


## Helping out

Bug reports with a tiny reproducing version get fixed first.

## Notes on version strings

Pre-release versions sort before the release with the same core version. Leading zeros in numeric fields are invalid. A leading v is common in tags but not part of the semver grammar. Build metadata after + is ignored for precedence. Numeric pre-release identifiers compare numerically, others lexically. Caret ranges treat 0.x versions differently from 1.x and above.

## Sample output

```
jozol [note] version #1: pre-release versions sort before the release with the same c
jozol [note] version #2: leading zeros in numeric fields are invalid
jozol [pass] version #3: a leading v is common in tags but not part of the semver gra
jozol [note] version #4: build metadata after + is ignored for precedence
jozol [pass] version #5: numeric pre-release identifiers compare numerically, others 
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Flags only, no config file. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

jozol only handles hat trace for version strings. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
