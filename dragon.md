# qukap

I wrote qukap after the third time weight diff in DNS records broke a release; it is one TypeScript file.

qukap - weight diff for DNS records, in TypeScript


## Links

- [Releases](https://github.com/tahuq/bofezomuvi/releases) and [wiki](https://github.com/tahuq/bofezomuvi/wiki)

## Motivation

Background. Trailing dots make a name absolute; without one it may be completed with a search domain. On top of that, wildcard records do not match names that exist with other types.

## Running it

```sh
npx qukap sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- A CNAME cannot coexist with other records at the same name.
- TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.
- TXT records longer than 255 bytes are split into several strings.

## Getting it

```sh
npm install github:tahuq/bofezomuvi
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N records |
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Malformed records are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on DNS records

Trailing dots make a name absolute; without one it may be completed with a search domain. Wildcard records do not match names that exist with other types. A CNAME cannot coexist with other records at the same name. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. TXT records longer than 255 bytes are split into several strings. SPF allows at most 10 DNS lookups during evaluation.

## Sample output

```
qukap [note] record #1: trailing dots make a name absolute; without one it may be co
qukap [note] record #2: wildcard records do not match names that exist with other ty
qukap [note] record #3: a CNAME cannot coexist with other records at the same name
qukap [note] record #4: TTLs are cached by resolvers, so lowering one takes effect o
qukap [note] record #5: TXT records longer than 255 bytes are split into several str
qukap [pass] record #6: SPF allows at most 10 DNS lookups during evaluation
qukap [repair] record #7: trailing dots make a name absolute; without one it may be co
qukap [note] record #8: wildcard records do not match names that exist with other ty
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

qukap only handles weight diff for DNS records. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
