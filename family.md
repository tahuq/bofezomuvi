# xozum

xozum is a TypeScript utility that inspects version strings for minorbump lint issues and returns a precise exit code.

xozum - minorbump lint for version strings, in TypeScript


## Links

- [Releases](https://github.com/tahuq/bofezomuvi/releases) and [wiki](https://github.com/tahuq/bofezomuvi/wiki)

## Running it

```sh
npx xozum sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

It is easy to assume this is solved. It is not: leading zeros in numeric fields are invalid, while build metadata after + is ignored for precedence.

## Getting it

```sh
npm install github:tahuq/bofezomuvi
```

Single file, standard library only. Works on Node 20 or newer.

## What it catches

- Caret ranges treat 0.x versions differently from 1.x and above.
- A leading v is common in tags but not part of the semver grammar.
- Pre-release versions sort before the release with the same core version.
- Numeric pre-release identifiers compare numerically, others lexically.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N versions |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Will it modify my version strings?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

Bug reports with a tiny reproducing version get fixed first.

## Notes on version strings

Leading zeros in numeric fields are invalid. Build metadata after + is ignored for precedence. Caret ranges treat 0.x versions differently from 1.x and above. A leading v is common in tags but not part of the semver grammar. Pre-release versions sort before the release with the same core version. Numeric pre-release identifiers compare numerically, others lexically.

## Sample output

```
xozum [note] version #1: leading zeros in numeric fields are invalid
xozum [repair] version #2: build metadata after + is ignored for precedence
xozum [pass] version #3: caret ranges treat 0.x versions differently from 1.x and abo
xozum [repair] version #4: a leading v is common in tags but not part of the semver gra
xozum [repair] version #5: pre-release versions sort before the release with the same c
xozum [pass] version #6: numeric pre-release identifiers compare numerically, others 
xozum [note] version #7: leading zeros in numeric fields are invalid
xozum [pass] version #8: build metadata after + is ignored for precedence
xozum [repair] version #9: caret ranges treat 0.x versions differently from 1.x and abo
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
