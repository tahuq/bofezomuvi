# jaguj

I wrote jaguj after the third time quart score in measured quantities broke a release; it is one TypeScript file.

jaguj - quart score for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/tahuq/bofezomuvi/releases) and [wiki](https://github.com/tahuq/bofezomuvi/wiki)

## Motivation

It is easy to assume this is solved. It is not: Fahrenheit-Celsius conversion has an offset, so ratios do not survive it, while dimensionless ratios still need a stated base to compare.

## Running it

```sh
npx jaguj sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- KB means 1000 bytes and KiB means 1024, and tools mix them freely.
- US customary and imperial gallons differ by about 20 percent.
- Floating-point rounding makes repeated unit conversion drift.

## Getting it

```sh
npm install github:tahuq/bofezomuvi
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Bug reports with a tiny reproducing quantity get fixed first.

## Notes on measured quantities

Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. Dimensionless ratios still need a stated base to compare. KB means 1000 bytes and KiB means 1024, and tools mix them freely. US customary and imperial gallons differ by about 20 percent. Floating-point rounding makes repeated unit conversion drift. The abbreviation m can mean metre or minute depending on context.

## Sample output

```
jaguj [pass] quantity #1: Fahrenheit-Celsius conversion has an offset, so ratios do no
jaguj [note] quantity #2: dimensionless ratios still need a stated base to compare
jaguj [note] quantity #3: kB means 1000 bytes and KiB means 1024, and tools mix them f
jaguj [repair] quantity #4: US customary and imperial gallons differ by about 20 percent
jaguj [pass] quantity #5: floating-point rounding makes repeated unit conversion drift
jaguj [note] quantity #6: the abbreviation m can mean metre or minute depending on con
jaguj [repair] quantity #7: Fahrenheit-Celsius conversion has an offset, so ratios do no
jaguj [pass] quantity #8: dimensionless ratios still need a stated base to compare
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Output is ordered and reproducible. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

jaguj only handles quart score for measured quantities. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
