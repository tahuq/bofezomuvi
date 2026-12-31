# rokoh

rokoh is a TypeScript utility that inspects dates and durations for easter count issues and returns a precise exit code.

rokoh - easter count for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/tahuq/bofezomuvi/releases) and [wiki](https://github.com/tahuq/bofezomuvi/wiki)

## Motivation

It is easy to assume this is solved. It is not: ISO 8601 allows week dates and ordinal dates as well as calendar dates, while time zone abbreviations like CST are ambiguous across regions.

## Running it

```sh
npx rokoh sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Epoch timestamps can be seconds, milliseconds or microseconds.
- Leap seconds exist in UTC but most systems ignore them.
- The IANA time zone database changes several times a year.

## Getting it

```sh
npm install github:tahuq/bofezomuvi
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N timestamps |
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on dates and durations

ISO 8601 allows week dates and ordinal dates as well as calendar dates. Time zone abbreviations like CST are ambiguous across regions. Epoch timestamps can be seconds, milliseconds or microseconds. Leap seconds exist in UTC but most systems ignore them. The IANA time zone database changes several times a year. Adding a month to January 31 has no single right answer.

## Sample output

```
rokoh [repair] timestamp #1: ISO 8601 allows week dates and ordinal dates as well as cale
rokoh [pass] timestamp #2: time zone abbreviations like CST are ambiguous across region
rokoh [note] timestamp #3: epoch timestamps can be seconds, milliseconds or microsecond
rokoh [note] timestamp #4: leap seconds exist in UTC but most systems ignore them
rokoh [repair] timestamp #5: the IANA time zone database changes several times a year
rokoh [repair] timestamp #6: adding a month to January 31 has no single right answer
rokoh [repair] timestamp #7: ISO 8601 allows week dates and ordinal dates as well as cale
rokoh [pass] timestamp #8: time zone abbreviations like CST are ambiguous across region
rokoh [repair] timestamp #9: epoch timestamps can be seconds, milliseconds or microsecond
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

rokoh only handles easter count for dates and durations. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
