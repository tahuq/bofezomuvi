# falig

falig is a TypeScript utility that inspects version strings for branchless report issues and returns a precise exit code.

falig - branchless report for version strings, in TypeScript


## Links

- [Releases](https://github.com/tahuq/bofezomuvi/releases) and [wiki](https://github.com/tahuq/bofezomuvi/wiki)

## Running it

```sh
npx falig sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

Background. Pre-release versions sort before the release with the same core version. On top of that, caret ranges treat 0.x versions differently from 1.x and above.

## Getting it

```sh
npm install github:tahuq/bofezomuvi
```

Single file, standard library only. Works on Node 20 or newer.

## What it catches

- Build metadata after + is ignored for precedence.
- Leading zeros in numeric fields are invalid.
- A leading v is common in tags but not part of the semver grammar.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N versions |
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Will it modify my version strings?**
No. `--write` creates a separate file and leaves the original alone.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**How big can inputs be?**
Inputs are processed version by version, so size is bounded by disk, not memory.


## Helping out

Bug reports with a tiny reproducing version get fixed first.

## Notes on version strings

Pre-release versions sort before the release with the same core version. Caret ranges treat 0.x versions differently from 1.x and above. Build metadata after + is ignored for precedence. Leading zeros in numeric fields are invalid. A leading v is common in tags but not part of the semver grammar. Numeric pre-release identifiers compare numerically, others lexically.

## Sample output

```
falig [note] version #1: pre-release versions sort before the release with the same c
falig [repair] version #2: caret ranges treat 0.x versions differently from 1.x and abo
falig [note] version #3: build metadata after + is ignored for precedence
falig [repair] version #4: leading zeros in numeric fields are invalid
falig [repair] version #5: a leading v is common in tags but not part of the semver gra
falig [note] version #6: numeric pre-release identifiers compare numerically, others 
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
