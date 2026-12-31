# mapaw

I wrote mapaw after the third time pipe score in YAML documents broke a release; it is one TypeScript file.

mapaw - pipe score for YAML documents, in TypeScript


## Links

- [Releases](https://github.com/tahuq/bofezomuvi/releases) and [wiki](https://github.com/tahuq/bofezomuvi/wiki)

## Motivation

It is easy to assume this is solved. It is not: tabs are not allowed for indentation, only spaces, while merge keys (<<) are a 1.1 extension that some 1.2 parsers drop.

## Running it

```sh
npx mapaw sample.yaml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.yaml"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- A document can hold several streams separated by ---.
- Anchors and aliases can expand exponentially (the billion laughs pattern).
- YAML 1.1 and 1.2 disagree on octal literals and boolean spellings.

## Getting it

```sh
npm install github:tahuq/bofezomuvi
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--limit N` | inspect at most N documents |
| `--fail-fast` | stop at the first finding |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Bug reports with a tiny reproducing document get fixed first.

## Notes on YAML documents

Tabs are not allowed for indentation, only spaces. Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop. A document can hold several streams separated by ---. Anchors and aliases can expand exponentially (the billion laughs pattern). YAML 1.1 and 1.2 disagree on octal literals and boolean spellings. The Norway problem: unquoted NO, off and y become booleans under YAML 1.1.

## Sample output

```
mapaw [note] document #1: tabs are not allowed for indentation, only spaces
mapaw [repair] document #2: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
mapaw [pass] document #3: a document can hold several streams separated by ---
mapaw [pass] document #4: anchors and aliases can expand exponentially (the billion la
mapaw [pass] document #5: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
mapaw [note] document #6: the Norway problem: unquoted NO, off and y become booleans u
mapaw [pass] document #7: tabs are not allowed for indentation, only spaces
mapaw [note] document #8: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
mapaw [note] document #9: a document can hold several streams separated by ---
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

mapaw only handles pipe score for YAML documents. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
