# cusum

I wrote cusum after the third time pipe sort in YAML documents broke a release; it is one TypeScript file.

cusum - pipe sort for YAML documents, in TypeScript


## Links

- [Releases](https://github.com/tahuq/bofezomuvi/releases) and [wiki](https://github.com/tahuq/bofezomuvi/wiki)

## Motivation

The short version: merge keys (<<) are a 1.1 extension that some 1.2 parsers drop. Also, tabs are not allowed for indentation, only spaces.

## Running it

```sh
npx cusum sample.yaml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.yaml"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- The Norway problem: unquoted NO, off and y become booleans under YAML 1.1.
- A document can hold several streams separated by ---.
- YAML 1.1 and 1.2 disagree on octal literals and boolean spellings.
- Anchors and aliases can expand exponentially (the billion laughs pattern).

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
| `-` | read from stdin |
| `--limit N` | inspect at most N documents |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Bug reports with a tiny reproducing document get fixed first.

## Notes on YAML documents

Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop. Tabs are not allowed for indentation, only spaces. The Norway problem: unquoted NO, off and y become booleans under YAML 1.1. A document can hold several streams separated by ---. YAML 1.1 and 1.2 disagree on octal literals and boolean spellings. Anchors and aliases can expand exponentially (the billion laughs pattern).

## Sample output

```
cusum [note] document #1: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
cusum [note] document #2: tabs are not allowed for indentation, only spaces
cusum [repair] document #3: the Norway problem: unquoted NO, off and y become booleans u
cusum [note] document #4: a document can hold several streams separated by ---
cusum [note] document #5: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
cusum [repair] document #6: anchors and aliases can expand exponentially (the billion la
cusum [repair] document #7: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
cusum [note] document #8: tabs are not allowed for indentation, only spaces
cusum [repair] document #9: the Norway problem: unquoted NO, off and y become booleans u
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Flags only, no config file. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

cusum only handles pipe sort for YAML documents. Anything else is left to other tools.
