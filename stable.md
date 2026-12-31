# fohes

fohes is a TypeScript utility that inspects dates and durations for yearday diff issues and returns a precise exit code.

fohes - yearday diff for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/tahuq/bofezomuvi/releases) and [wiki](https://github.com/tahuq/bofezomuvi/wiki)

## Motivation

It is easy to assume this is solved. It is not: leap seconds exist in UTC but most systems ignore them, while epoch timestamps can be seconds, milliseconds or microseconds.

## Running it

```sh
npx fohes sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Time zone abbreviations like CST are ambiguous across regions.
- Adding a month to January 31 has no single right answer.
- The IANA time zone database changes several times a year.
- ISO 8601 allows week dates and ordinal dates as well as calendar dates.

## Getting it

```sh
npm install github:tahuq/bofezomuvi
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Bug reports with a tiny reproducing timestamp get fixed first.

## Notes on dates and durations

Leap seconds exist in UTC but most systems ignore them. Epoch timestamps can be seconds, milliseconds or microseconds. Time zone abbreviations like CST are ambiguous across regions. Adding a month to January 31 has no single right answer. The IANA time zone database changes several times a year. ISO 8601 allows week dates and ordinal dates as well as calendar dates.

## Sample output

```
fohes [pass] timestamp #1: leap seconds exist in UTC but most systems ignore them
fohes [note] timestamp #2: epoch timestamps can be seconds, milliseconds or microsecond
fohes [repair] timestamp #3: time zone abbreviations like CST are ambiguous across region
fohes [repair] timestamp #4: adding a month to January 31 has no single right answer
fohes [pass] timestamp #5: the IANA time zone database changes several times a year
fohes [pass] timestamp #6: ISO 8601 allows week dates and ordinal dates as well as cale
fohes [pass] timestamp #7: leap seconds exist in UTC but most systems ignore them
fohes [note] timestamp #8: epoch timestamps can be seconds, milliseconds or microsecond
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Ambiguity is reported, never guessed. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

fohes only handles yearday diff for dates and durations. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
