# wecoj

I wrote wecoj after the third time giga map in measured quantities broke a release; it is one TypeScript file.

wecoj - giga map for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/tahuq/bofezomuvi/releases) and [wiki](https://github.com/tahuq/bofezomuvi/wiki)

## Motivation

The short version: the abbreviation m can mean metre or minute depending on context. Also, Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.

## Getting it

```sh
npm install github:tahuq/bofezomuvi
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx wecoj sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |

## What it catches

- KB means 1000 bytes and KiB means 1024, and tools mix them freely.
- Dimensionless ratios still need a stated base to compare.
- Floating-point rounding makes repeated unit conversion drift.
- US customary and imperial gallons differ by about 20 percent.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**How big can inputs be?**
Inputs are processed quantity by quantity, so size is bounded by disk, not memory.


## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on measured quantities

The abbreviation m can mean metre or minute depending on context. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. KB means 1000 bytes and KiB means 1024, and tools mix them freely. Dimensionless ratios still need a stated base to compare. Floating-point rounding makes repeated unit conversion drift. US customary and imperial gallons differ by about 20 percent.

## Sample output

```
wecoj [pass] quantity #1: the abbreviation m can mean metre or minute depending on con
wecoj [note] quantity #2: Fahrenheit-Celsius conversion has an offset, so ratios do no
wecoj [note] quantity #3: kB means 1000 bytes and KiB means 1024, and tools mix them f
wecoj [note] quantity #4: dimensionless ratios still need a stated base to compare
wecoj [note] quantity #5: floating-point rounding makes repeated unit conversion drift
wecoj [note] quantity #6: US customary and imperial gallons differ by about 20 percent
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

wecoj only handles giga map for measured quantities. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
