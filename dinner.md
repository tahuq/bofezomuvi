# wegav

wegav is a TypeScript utility that inspects version strings for skip lint issues and returns a precise exit code.

wegav - skip lint for version strings, in TypeScript


## Links

- [Releases](https://github.com/tahuq/bofezomuvi/releases) and [wiki](https://github.com/tahuq/bofezomuvi/wiki)

## Motivation

It is easy to assume this is solved. It is not: numeric pre-release identifiers compare numerically, others lexically, while caret ranges treat 0.x versions differently from 1.x and above.

## Running it

```sh
npx wegav sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Pre-release versions sort before the release with the same core version.
- A leading v is common in tags but not part of the semver grammar.
- Build metadata after + is ignored for precedence.
- Leading zeros in numeric fields are invalid.

## Getting it

```sh
npm install github:tahuq/bofezomuvi
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N versions |
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on version strings

Numeric pre-release identifiers compare numerically, others lexically. Caret ranges treat 0.x versions differently from 1.x and above. Pre-release versions sort before the release with the same core version. A leading v is common in tags but not part of the semver grammar. Build metadata after + is ignored for precedence. Leading zeros in numeric fields are invalid.

## Sample output

```
wegav [note] version #1: numeric pre-release identifiers compare numerically, others 
wegav [repair] version #2: caret ranges treat 0.x versions differently from 1.x and abo
wegav [pass] version #3: pre-release versions sort before the release with the same c
wegav [pass] version #4: a leading v is common in tags but not part of the semver gra
wegav [note] version #5: build metadata after + is ignored for precedence
wegav [note] version #6: leading zeros in numeric fields are invalid
wegav [repair] version #7: numeric pre-release identifiers compare numerically, others 
wegav [pass] version #8: caret ranges treat 0.x versions differently from 1.x and abo
wegav [repair] version #9: pre-release versions sort before the release with the same c
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Strict by default, with flags to loosen. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

wegav only handles skip lint for version strings. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
