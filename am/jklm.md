# cohik

cohik is a TypeScript utility that inspects DNS records for nameserver coverage issues and returns a precise exit code.

cohik - nameserver coverage for DNS records, in TypeScript


## Links

- [Releases](https://github.com/gomyx/punot/releases) and [wiki](https://github.com/gomyx/punot/wiki)

## Motivation

Background. Wildcard records do not match names that exist with other types. On top of that, TXT records longer than 255 bytes are split into several strings.

## Running it

```sh
npx cohik sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- A CNAME cannot coexist with other records at the same name.
- SPF allows at most 10 DNS lookups during evaluation.
- TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.
- Trailing dots make a name absolute; without one it may be completed with a search domain.

## Getting it

```sh
npm install github:gomyx/punot
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N records |
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on DNS records

Wildcard records do not match names that exist with other types. TXT records longer than 255 bytes are split into several strings. A CNAME cannot coexist with other records at the same name. SPF allows at most 10 DNS lookups during evaluation. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. Trailing dots make a name absolute; without one it may be completed with a search domain.

## Sample output

```
cohik [repair] record #1: wildcard records do not match names that exist with other ty
cohik [note] record #2: TXT records longer than 255 bytes are split into several str
cohik [repair] record #3: a CNAME cannot coexist with other records at the same name
cohik [note] record #4: SPF allows at most 10 DNS lookups during evaluation
cohik [note] record #5: TTLs are cached by resolvers, so lowering one takes effect o
cohik [repair] record #6: trailing dots make a name absolute; without one it may be co
cohik [repair] record #7: wildcard records do not match names that exist with other ty
cohik [repair] record #8: TXT records longer than 255 bytes are split into several str
cohik [repair] record #9: a CNAME cannot coexist with other records at the same name
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
