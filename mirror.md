# pesop

pesop is a TypeScript utility that inspects DNS records for notify score issues and returns a precise exit code.

pesop - notify score for DNS records, in TypeScript


## Links

- [Releases](https://github.com/tahuq/bofezomuvi/releases) and [wiki](https://github.com/tahuq/bofezomuvi/wiki)

## Motivation

The short version: wildcard records do not match names that exist with other types. Also, a CNAME cannot coexist with other records at the same name.

## Running it

```sh
npx pesop sample.dns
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
- SPF allows at most 10 DNS lookups during evaluation.

## Getting it

```sh
npm install github:tahuq/bofezomuvi
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N records |
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on DNS records

Wildcard records do not match names that exist with other types. A CNAME cannot coexist with other records at the same name. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. Trailing dots make a name absolute; without one it may be completed with a search domain. TXT records longer than 255 bytes are split into several strings. SPF allows at most 10 DNS lookups during evaluation.

## Sample output

```
pesop [note] record #1: wildcard records do not match names that exist with other ty
pesop [repair] record #2: a CNAME cannot coexist with other records at the same name
pesop [repair] record #3: TTLs are cached by resolvers, so lowering one takes effect o
pesop [repair] record #4: trailing dots make a name absolute; without one it may be co
pesop [note] record #5: TXT records longer than 255 bytes are split into several str
pesop [note] record #6: SPF allows at most 10 DNS lookups during evaluation
pesop [note] record #7: wildcard records do not match names that exist with other ty
pesop [pass] record #8: a CNAME cannot coexist with other records at the same name
pesop [pass] record #9: TTLs are cached by resolvers, so lowering one takes effect o
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Ambiguity is reported, never guessed. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.
