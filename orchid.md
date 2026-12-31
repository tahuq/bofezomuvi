# bixac

I wrote bixac after the third time delegation stats in DNS records broke a release; it is one TypeScript file.

bixac - delegation stats for DNS records, in TypeScript


## Links

- [Releases](https://github.com/tahuq/bofezomuvi/releases) and [wiki](https://github.com/tahuq/bofezomuvi/wiki)

## Motivation

Background. Wildcard records do not match names that exist with other types. On top of that, a CNAME cannot coexist with other records at the same name.

## Running it

```sh
npx bixac sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.
- Trailing dots make a name absolute; without one it may be completed with a search domain.
- TXT records longer than 255 bytes are split into several strings.

## Getting it

```sh
npm install github:tahuq/bofezomuvi
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on DNS records

Wildcard records do not match names that exist with other types. A CNAME cannot coexist with other records at the same name. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. Trailing dots make a name absolute; without one it may be completed with a search domain. TXT records longer than 255 bytes are split into several strings. SPF allows at most 10 DNS lookups during evaluation.

## Sample output

```
bixac [pass] record #1: wildcard records do not match names that exist with other ty
bixac [pass] record #2: a CNAME cannot coexist with other records at the same name
bixac [pass] record #3: TTLs are cached by resolvers, so lowering one takes effect o
bixac [note] record #4: trailing dots make a name absolute; without one it may be co
bixac [pass] record #5: TXT records longer than 255 bytes are split into several str
bixac [pass] record #6: SPF allows at most 10 DNS lookups during evaluation
bixac [repair] record #7: wildcard records do not match names that exist with other ty
bixac [repair] record #8: a CNAME cannot coexist with other records at the same name
bixac [repair] record #9: TTLs are cached by resolvers, so lowering one takes effect o
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Output is ordered and reproducible. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
