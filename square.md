# tikad

I wrote tikad after the third time mebibyte fix in measured quantities broke a release; it is one TypeScript file.

tikad - mebibyte fix for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/tahuq/bofezomuvi/releases) and [wiki](https://github.com/tahuq/bofezomuvi/wiki)

## Motivation

Background. The abbreviation m can mean metre or minute depending on context. On top of that, kB means 1000 bytes and KiB means 1024, and tools mix them freely.

## Running it

```sh
npx tikad sample.units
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
| `--limit N` | inspect at most N quantitys |
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on measured quantities

The abbreviation m can mean metre or minute depending on context. KB means 1000 bytes and KiB means 1024, and tools mix them freely. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. Floating-point rounding makes repeated unit conversion drift. Dimensionless ratios still need a stated base to compare. US customary and imperial gallons differ by about 20 percent.

## Sample output

```
tikad [pass] quantity #1: the abbreviation m can mean metre or minute depending on con
tikad [note] quantity #2: kB means 1000 bytes and KiB means 1024, and tools mix them f
tikad [pass] quantity #3: Fahrenheit-Celsius conversion has an offset, so ratios do no
tikad [pass] quantity #4: floating-point rounding makes repeated unit conversion drift
tikad [repair] quantity #5: dimensionless ratios still need a stated base to compare
tikad [note] quantity #6: US customary and imperial gallons differ by about 20 percent
tikad [pass] quantity #7: the abbreviation m can mean metre or minute depending on con
tikad [note] quantity #8: kB means 1000 bytes and KiB means 1024, and tools mix them f
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

tikad only handles mebibyte fix for measured quantities. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
