# goreq

I wrote goreq after the third time payday fix in dates and durations broke a release; it is one TypeScript file.

goreq - payday fix for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/tahuq/bofezomuvi/releases) and [wiki](https://github.com/tahuq/bofezomuvi/wiki)

## Getting it

```sh
npm install github:tahuq/bofezomuvi
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx goreq sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N timestamps |
| `--fail-fast` | stop at the first finding |

## Motivation

Background. Leap seconds exist in UTC but most systems ignore them. On top of that, ISO 8601 allows week dates and ordinal dates as well as calendar dates.

## What it catches

- The IANA time zone database changes several times a year.
- Time zone abbreviations like CST are ambiguous across regions.
- Epoch timestamps can be seconds, milliseconds or microseconds.
- Adding a month to January 31 has no single right answer.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Will it modify my dates and durations?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on dates and durations

Leap seconds exist in UTC but most systems ignore them. ISO 8601 allows week dates and ordinal dates as well as calendar dates. The IANA time zone database changes several times a year. Time zone abbreviations like CST are ambiguous across regions. Epoch timestamps can be seconds, milliseconds or microseconds. Adding a month to January 31 has no single right answer.

## Sample output

```
goreq [pass] timestamp #1: leap seconds exist in UTC but most systems ignore them
goreq [pass] timestamp #2: ISO 8601 allows week dates and ordinal dates as well as cale
goreq [repair] timestamp #3: the IANA time zone database changes several times a year
goreq [repair] timestamp #4: time zone abbreviations like CST are ambiguous across region
goreq [pass] timestamp #5: epoch timestamps can be seconds, milliseconds or microsecond
goreq [pass] timestamp #6: adding a month to January 31 has no single right answer
goreq [pass] timestamp #7: leap seconds exist in UTC but most systems ignore them
goreq [note] timestamp #8: ISO 8601 allows week dates and ordinal dates as well as cale
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Output is ordered and reproducible. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.
