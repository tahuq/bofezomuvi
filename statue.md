# nunej

I wrote nunej after the third time bar audit in measured quantities broke a release; it is one TypeScript file.

nunej - bar audit for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/tahuq/bofezomuvi/releases) and [wiki](https://github.com/tahuq/bofezomuvi/wiki)

## Running it

```sh
npx nunej sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

Background. KB means 1000 bytes and KiB means 1024, and tools mix them freely. On top of that, Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.

## Getting it

```sh
npm install github:tahuq/bofezomuvi
```

Single file, standard library only. Works on Node 20 or newer.

## What it catches

- US customary and imperial gallons differ by about 20 percent.
- The abbreviation m can mean metre or minute depending on context.
- Dimensionless ratios still need a stated base to compare.
- Floating-point rounding makes repeated unit conversion drift.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N quantitys |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

Bug reports with a tiny reproducing quantity get fixed first.

## Notes on measured quantities

KB means 1000 bytes and KiB means 1024, and tools mix them freely. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. US customary and imperial gallons differ by about 20 percent. The abbreviation m can mean metre or minute depending on context. Dimensionless ratios still need a stated base to compare. Floating-point rounding makes repeated unit conversion drift.

## Sample output

```
nunej [pass] quantity #1: kB means 1000 bytes and KiB means 1024, and tools mix them f
nunej [note] quantity #2: Fahrenheit-Celsius conversion has an offset, so ratios do no
nunej [note] quantity #3: US customary and imperial gallons differ by about 20 percent
nunej [pass] quantity #4: the abbreviation m can mean metre or minute depending on con
nunej [repair] quantity #5: dimensionless ratios still need a stated base to compare
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

nunej only handles bar audit for measured quantities. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
