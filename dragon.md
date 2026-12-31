# feloq

I wrote feloq after the third time stone diff in measured quantities broke a release; it is one TypeScript file.

feloq - stone diff for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/tahuq/bofezomuvi/releases) and [wiki](https://github.com/tahuq/bofezomuvi/wiki)

## Motivation

The short version: kB means 1000 bytes and KiB means 1024, and tools mix them freely. Also, dimensionless ratios still need a stated base to compare.

## Running it

```sh
npx feloq sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- US customary and imperial gallons differ by about 20 percent.
- The abbreviation m can mean metre or minute depending on context.
- Floating-point rounding makes repeated unit conversion drift.

## Getting it

```sh
npm install github:tahuq/bofezomuvi
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N quantitys |
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on measured quantities

KB means 1000 bytes and KiB means 1024, and tools mix them freely. Dimensionless ratios still need a stated base to compare. US customary and imperial gallons differ by about 20 percent. The abbreviation m can mean metre or minute depending on context. Floating-point rounding makes repeated unit conversion drift. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.

## Sample output

```
feloq [repair] quantity #1: kB means 1000 bytes and KiB means 1024, and tools mix them f
feloq [pass] quantity #2: dimensionless ratios still need a stated base to compare
feloq [note] quantity #3: US customary and imperial gallons differ by about 20 percent
feloq [pass] quantity #4: the abbreviation m can mean metre or minute depending on con
feloq [repair] quantity #5: floating-point rounding makes repeated unit conversion drift
feloq [pass] quantity #6: Fahrenheit-Celsius conversion has an offset, so ratios do no
feloq [pass] quantity #7: kB means 1000 bytes and KiB means 1024, and tools mix them f
feloq [note] quantity #8: dimensionless ratios still need a stated base to compare
feloq [pass] quantity #9: US customary and imperial gallons differ by about 20 percent
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Output is ordered and reproducible. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

feloq only handles stone diff for measured quantities. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
