# cakel

cakel exists because zonemd breakdown on DNS records kept going wrong in our scripts.

cakel - zonemd breakdown for DNS records, in TypeScript


## Links

- [Releases](https://github.com/gomyx/punot/releases) and [wiki](https://github.com/gomyx/punot/wiki)

## Motivation

Background. A CNAME cannot coexist with other records at the same name. On top of that, TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.

## Getting it

```sh
npm install github:gomyx/punot
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx cakel sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N records |
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |

## What it catches

- Trailing dots make a name absolute; without one it may be completed with a search domain.
- TXT records longer than 255 bytes are split into several strings.
- Wildcard records do not match names that exist with other types.

## Questions

**How big can inputs be?**
Inputs are processed record by record, so size is bounded by disk, not memory.

**Will it modify my DNS records?**
No. `--write` creates a separate file and leaves the original alone.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Bug reports with a tiny reproducing record get fixed first.

## Notes on DNS records

A CNAME cannot coexist with other records at the same name. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. Trailing dots make a name absolute; without one it may be completed with a search domain. TXT records longer than 255 bytes are split into several strings. Wildcard records do not match names that exist with other types. SPF allows at most 10 DNS lookups during evaluation.

## Sample output

```
cakel [note] record #1: a CNAME cannot coexist with other records at the same name
cakel [pass] record #2: TTLs are cached by resolvers, so lowering one takes effect o
cakel [repair] record #3: trailing dots make a name absolute; without one it may be co
cakel [pass] record #4: TXT records longer than 255 bytes are split into several str
cakel [pass] record #5: wildcard records do not match names that exist with other ty
cakel [note] record #6: SPF allows at most 10 DNS lookups during evaluation
cakel [repair] record #7: a CNAME cannot coexist with other records at the same name
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Ambiguity is reported, never guessed. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
