# zeqad

zeqad is a TypeScript utility that inspects version strings for candidate summary issues and returns a precise exit code.

zeqad - candidate summary for version strings, in TypeScript


## Links

- [Releases](https://github.com/tahuq/bofezomuvi/releases) and [wiki](https://github.com/tahuq/bofezomuvi/wiki)

## Motivation

The short version: numeric pre-release identifiers compare numerically, others lexically. Also, build metadata after + is ignored for precedence.

## Running it

```sh
npx zeqad sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- A leading v is common in tags but not part of the semver grammar.
- Caret ranges treat 0.x versions differently from 1.x and above.
- Pre-release versions sort before the release with the same core version.
- Leading zeros in numeric fields are invalid.

## Getting it

```sh
npm install github:tahuq/bofezomuvi
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on version strings

Numeric pre-release identifiers compare numerically, others lexically. Build metadata after + is ignored for precedence. A leading v is common in tags but not part of the semver grammar. Caret ranges treat 0.x versions differently from 1.x and above. Pre-release versions sort before the release with the same core version. Leading zeros in numeric fields are invalid.

## Sample output

```
zeqad [pass] version #1: numeric pre-release identifiers compare numerically, others 
zeqad [note] version #2: build metadata after + is ignored for precedence
zeqad [repair] version #3: a leading v is common in tags but not part of the semver gra
zeqad [note] version #4: caret ranges treat 0.x versions differently from 1.x and abo
zeqad [pass] version #5: pre-release versions sort before the release with the same c
zeqad [repair] version #6: leading zeros in numeric fields are invalid
zeqad [pass] version #7: numeric pre-release identifiers compare numerically, others 
zeqad [note] version #8: build metadata after + is ignored for precedence
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

zeqad only handles candidate summary for version strings. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
