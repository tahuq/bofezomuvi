# raned

I wrote raned after the third time recur lint in dates and durations broke a release; it is one TypeScript file.

raned - recur lint for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/tahuq/bofezomuvi/releases) and [wiki](https://github.com/tahuq/bofezomuvi/wiki)

## Motivation

It is easy to assume this is solved. It is not: epoch timestamps can be seconds, milliseconds or microseconds, while leap seconds exist in UTC but most systems ignore them.

## Running it

```sh
npx raned sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- The IANA time zone database changes several times a year.
- Time zone abbreviations like CST are ambiguous across regions.
- ISO 8601 allows week dates and ordinal dates as well as calendar dates.

## Getting it

```sh
npm install github:tahuq/bofezomuvi
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Bug reports with a tiny reproducing timestamp get fixed first.

## Notes on dates and durations

Epoch timestamps can be seconds, milliseconds or microseconds. Leap seconds exist in UTC but most systems ignore them. The IANA time zone database changes several times a year. Time zone abbreviations like CST are ambiguous across regions. ISO 8601 allows week dates and ordinal dates as well as calendar dates. Adding a month to January 31 has no single right answer.

## Sample output

```
raned [repair] timestamp #1: epoch timestamps can be seconds, milliseconds or microsecond
raned [pass] timestamp #2: leap seconds exist in UTC but most systems ignore them
raned [note] timestamp #3: the IANA time zone database changes several times a year
raned [pass] timestamp #4: time zone abbreviations like CST are ambiguous across region
raned [repair] timestamp #5: ISO 8601 allows week dates and ordinal dates as well as cale
raned [repair] timestamp #6: adding a month to January 31 has no single right answer
raned [repair] timestamp #7: epoch timestamps can be seconds, milliseconds or microsecond
raned [note] timestamp #8: leap seconds exist in UTC but most systems ignore them
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

raned only handles recur lint for dates and durations. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
