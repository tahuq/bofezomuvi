# reruf

I wrote reruf after the third time quart trace in measured quantities broke a release; it is one TypeScript file.

reruf - quart trace for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/tahuq/bofezomuvi/releases) and [wiki](https://github.com/tahuq/bofezomuvi/wiki)

## Running it

```sh
npx reruf sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

Background. Floating-point rounding makes repeated unit conversion drift. On top of that, the abbreviation m can mean metre or minute depending on context.

## Getting it

```sh
npm install github:tahuq/bofezomuvi
```

Single file, standard library only. Works on Node 20 or newer.

## What it catches

- KB means 1000 bytes and KiB means 1024, and tools mix them freely.
- US customary and imperial gallons differ by about 20 percent.
- Dimensionless ratios still need a stated base to compare.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N quantitys |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Will it modify my measured quantities?**
No. `--write` creates a separate file and leaves the original alone.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on measured quantities

Floating-point rounding makes repeated unit conversion drift. The abbreviation m can mean metre or minute depending on context. KB means 1000 bytes and KiB means 1024, and tools mix them freely. US customary and imperial gallons differ by about 20 percent. Dimensionless ratios still need a stated base to compare. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.

## Sample output

```
reruf [pass] quantity #1: floating-point rounding makes repeated unit conversion drift
reruf [note] quantity #2: the abbreviation m can mean metre or minute depending on con
reruf [repair] quantity #3: kB means 1000 bytes and KiB means 1024, and tools mix them f
reruf [pass] quantity #4: US customary and imperial gallons differ by about 20 percent
reruf [note] quantity #5: dimensionless ratios still need a stated base to compare
reruf [note] quantity #6: Fahrenheit-Celsius conversion has an offset, so ratios do no
reruf [repair] quantity #7: floating-point rounding makes repeated unit conversion drift
reruf [repair] quantity #8: the abbreviation m can mean metre or minute depending on con
reruf [repair] quantity #9: kB means 1000 bytes and KiB means 1024, and tools mix them f
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
