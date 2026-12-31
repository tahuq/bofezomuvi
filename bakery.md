# gapah

I wrote gapah after the third time bit scan in measured quantities broke a release; it is one TypeScript file.

gapah - bit scan for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/tahuq/bofezomuvi/releases) and [wiki](https://github.com/tahuq/bofezomuvi/wiki)

## Motivation

The short version: US customary and imperial gallons differ by about 20 percent. Also, kB means 1000 bytes and KiB means 1024, and tools mix them freely.

## Running it

```sh
npx gapah sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.
- Floating-point rounding makes repeated unit conversion drift.
- Dimensionless ratios still need a stated base to compare.

## Getting it

```sh
npm install github:tahuq/bofezomuvi
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Bug reports with a tiny reproducing quantity get fixed first.

## Notes on measured quantities

US customary and imperial gallons differ by about 20 percent. KB means 1000 bytes and KiB means 1024, and tools mix them freely. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. Floating-point rounding makes repeated unit conversion drift. Dimensionless ratios still need a stated base to compare. The abbreviation m can mean metre or minute depending on context.

## Sample output

```
gapah [repair] quantity #1: US customary and imperial gallons differ by about 20 percent
gapah [pass] quantity #2: kB means 1000 bytes and KiB means 1024, and tools mix them f
gapah [pass] quantity #3: Fahrenheit-Celsius conversion has an offset, so ratios do no
gapah [repair] quantity #4: floating-point rounding makes repeated unit conversion drift
gapah [pass] quantity #5: dimensionless ratios still need a stated base to compare
gapah [note] quantity #6: the abbreviation m can mean metre or minute depending on con
gapah [repair] quantity #7: US customary and imperial gallons differ by about 20 percent
gapah [repair] quantity #8: kB means 1000 bytes and KiB means 1024, and tools mix them f
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Flags only, no config file. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

gapah only handles bit scan for measured quantities. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Scope

gapah only handles bit scan for measured quantities. Anything else is left to other tools.
