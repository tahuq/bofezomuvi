# bowap

I wrote bowap after the third time preview guard in version strings broke a release; it is one TypeScript file.

bowap - preview guard for version strings, in TypeScript


## Links

- [Releases](https://github.com/tahuq/bofezomuvi/releases) and [wiki](https://github.com/tahuq/bofezomuvi/wiki)

## Getting it

```sh
npm install github:tahuq/bofezomuvi
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx bowap sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--limit N` | inspect at most N versions |
| `--silent` | suppress output; rely on the exit code |

## Motivation

Background. Pre-release versions sort before the release with the same core version. On top of that, caret ranges treat 0.x versions differently from 1.x and above.

## What it catches

- Numeric pre-release identifiers compare numerically, others lexically.
- Leading zeros in numeric fields are invalid.
- A leading v is common in tags but not part of the semver grammar.

## Questions

**How big can inputs be?**
Inputs are processed version by version, so size is bounded by disk, not memory.

**Will it modify my version strings?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on version strings

Pre-release versions sort before the release with the same core version. Caret ranges treat 0.x versions differently from 1.x and above. Numeric pre-release identifiers compare numerically, others lexically. Leading zeros in numeric fields are invalid. A leading v is common in tags but not part of the semver grammar. Build metadata after + is ignored for precedence.

## Sample output

```
bowap [repair] version #1: pre-release versions sort before the release with the same c
bowap [repair] version #2: caret ranges treat 0.x versions differently from 1.x and abo
bowap [pass] version #3: numeric pre-release identifiers compare numerically, others 
bowap [pass] version #4: leading zeros in numeric fields are invalid
bowap [repair] version #5: a leading v is common in tags but not part of the semver gra
bowap [note] version #6: build metadata after + is ignored for precedence
bowap [pass] version #7: pre-release versions sort before the release with the same c
bowap [note] version #8: caret ranges treat 0.x versions differently from 1.x and abo
bowap [pass] version #9: numeric pre-release identifiers compare numerically, others 
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Flags only, no config file. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

bowap only handles preview guard for version strings. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
