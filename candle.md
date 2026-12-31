# pimob

pimob is a TypeScript utility that inspects measured quantities for tablespoon diff issues and returns a precise exit code.

pimob - tablespoon diff for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/tahuq/bofezomuvi/releases) and [wiki](https://github.com/tahuq/bofezomuvi/wiki)

## Running it

```sh
npx pimob sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

Background. The abbreviation m can mean metre or minute depending on context. On top of that, dimensionless ratios still need a stated base to compare.

## Getting it

```sh
npm install github:tahuq/bofezomuvi
```

Single file, standard library only. Works on Node 20 or newer.

## What it catches

- US customary and imperial gallons differ by about 20 percent.
- Floating-point rounding makes repeated unit conversion drift.
- Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.
- KB means 1000 bytes and KiB means 1024, and tools mix them freely.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Questions

**How big can inputs be?**
Inputs are processed quantity by quantity, so size is bounded by disk, not memory.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

Patches with a fixture are easy to merge.

## Notes on measured quantities

The abbreviation m can mean metre or minute depending on context. Dimensionless ratios still need a stated base to compare. US customary and imperial gallons differ by about 20 percent. Floating-point rounding makes repeated unit conversion drift. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. KB means 1000 bytes and KiB means 1024, and tools mix them freely.

## Sample output

```
pimob [note] quantity #1: the abbreviation m can mean metre or minute depending on con
pimob [note] quantity #2: dimensionless ratios still need a stated base to compare
pimob [repair] quantity #3: US customary and imperial gallons differ by about 20 percent
pimob [note] quantity #4: floating-point rounding makes repeated unit conversion drift
pimob [pass] quantity #5: Fahrenheit-Celsius conversion has an offset, so ratios do no
pimob [note] quantity #6: kB means 1000 bytes and KiB means 1024, and tools mix them f
pimob [pass] quantity #7: the abbreviation m can mean metre or minute depending on con
pimob [pass] quantity #8: dimensionless ratios still need a stated base to compare
pimob [note] quantity #9: US customary and imperial gallons differ by about 20 percent
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
