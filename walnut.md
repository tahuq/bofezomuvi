# babak

I wrote babak after the third time floating count in version strings broke a release; it is one TypeScript file.

babak - floating count for version strings, in TypeScript


## Links

- [Releases](https://github.com/tahuq/bofezomuvi/releases) and [wiki](https://github.com/tahuq/bofezomuvi/wiki)

## Motivation

The short version: build metadata after + is ignored for precedence. Also, pre-release versions sort before the release with the same core version.

## Running it

```sh
npx babak sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- A leading v is common in tags but not part of the semver grammar.
- Numeric pre-release identifiers compare numerically, others lexically.
- Caret ranges treat 0.x versions differently from 1.x and above.

## Getting it

```sh
npm install github:tahuq/bofezomuvi
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N versions |
| `-` | read from stdin |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on version strings

Build metadata after + is ignored for precedence. Pre-release versions sort before the release with the same core version. A leading v is common in tags but not part of the semver grammar. Numeric pre-release identifiers compare numerically, others lexically. Caret ranges treat 0.x versions differently from 1.x and above. Leading zeros in numeric fields are invalid.

## Sample output

```
babak [pass] version #1: build metadata after + is ignored for precedence
babak [note] version #2: pre-release versions sort before the release with the same c
babak [repair] version #3: a leading v is common in tags but not part of the semver gra
babak [pass] version #4: numeric pre-release identifiers compare numerically, others 
babak [repair] version #5: caret ranges treat 0.x versions differently from 1.x and abo
babak [repair] version #6: leading zeros in numeric fields are invalid
babak [pass] version #7: build metadata after + is ignored for precedence
babak [pass] version #8: pre-release versions sort before the release with the same c
babak [pass] version #9: a leading v is common in tags but not part of the semver gra
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

babak only handles floating count for version strings. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
