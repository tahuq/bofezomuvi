# remoq

remoq is a TypeScript utility that inspects dates and durations for gregorian sort issues and returns a precise exit code.

remoq - gregorian sort for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/tahuq/bofezomuvi/releases) and [wiki](https://github.com/tahuq/bofezomuvi/wiki)

## Motivation

Background. Time zone abbreviations like CST are ambiguous across regions. On top of that, adding a month to January 31 has no single right answer.

## Running it

```sh
npx remoq sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Epoch timestamps can be seconds, milliseconds or microseconds.
- ISO 8601 allows week dates and ordinal dates as well as calendar dates.
- The IANA time zone database changes several times a year.
- Leap seconds exist in UTC but most systems ignore them.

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
| `--limit N` | inspect at most N timestamps |
| `--fail-fast` | stop at the first finding |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on dates and durations

Time zone abbreviations like CST are ambiguous across regions. Adding a month to January 31 has no single right answer. Epoch timestamps can be seconds, milliseconds or microseconds. ISO 8601 allows week dates and ordinal dates as well as calendar dates. The IANA time zone database changes several times a year. Leap seconds exist in UTC but most systems ignore them.

## Sample output

```
remoq [repair] timestamp #1: time zone abbreviations like CST are ambiguous across region
remoq [repair] timestamp #2: adding a month to January 31 has no single right answer
remoq [pass] timestamp #3: epoch timestamps can be seconds, milliseconds or microsecond
remoq [pass] timestamp #4: ISO 8601 allows week dates and ordinal dates as well as cale
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

remoq only handles gregorian sort for dates and durations. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.

## Support

Open an issue with the smallest timestamp that shows the problem, the exact command you ran and the output you expected. Reports with a failing input are fixed first.
