# siviz

I wrote siviz after the third time pound guard in measured quantities broke a release; it is one TypeScript file.

siviz - pound guard for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/tahuq/bofezomuvi/releases) and [wiki](https://github.com/tahuq/bofezomuvi/wiki)

## Getting it

```sh
npm install github:tahuq/bofezomuvi
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx siviz sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |

## Motivation

Background. KB means 1000 bytes and KiB means 1024, and tools mix them freely. On top of that, the abbreviation m can mean metre or minute depending on context.

## What it catches

- Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.
- Dimensionless ratios still need a stated base to compare.
- Floating-point rounding makes repeated unit conversion drift.

## Questions

**Will it modify my measured quantities?**
No. `--write` creates a separate file and leaves the original alone.

**How big can inputs be?**
Inputs are processed quantity by quantity, so size is bounded by disk, not memory.


## Helping out

Bug reports with a tiny reproducing quantity get fixed first.

## Notes on measured quantities

KB means 1000 bytes and KiB means 1024, and tools mix them freely. The abbreviation m can mean metre or minute depending on context. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. Dimensionless ratios still need a stated base to compare. Floating-point rounding makes repeated unit conversion drift. US customary and imperial gallons differ by about 20 percent.

## Sample output

```
siviz [pass] quantity #1: kB means 1000 bytes and KiB means 1024, and tools mix them f
siviz [repair] quantity #2: the abbreviation m can mean metre or minute depending on con
siviz [note] quantity #3: Fahrenheit-Celsius conversion has an offset, so ratios do no
siviz [note] quantity #4: dimensionless ratios still need a stated base to compare
siviz [pass] quantity #5: floating-point rounding makes repeated unit conversion drift
siviz [repair] quantity #6: US customary and imperial gallons differ by about 20 percent
siviz [pass] quantity #7: kB means 1000 bytes and KiB means 1024, and tools mix them f
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Strict by default, with flags to loosen. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

siviz only handles pound guard for measured quantities. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
