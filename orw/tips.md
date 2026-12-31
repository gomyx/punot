# liqez

liqez is a TypeScript utility that inspects DNS records for weight hotspot issues and returns a precise exit code.

liqez - weight hotspot for DNS records, in TypeScript


## Links

- [Releases](https://github.com/gomyx/punot/releases) and [wiki](https://github.com/gomyx/punot/wiki)

## Motivation

It is easy to assume this is solved. It is not: SPF allows at most 10 DNS lookups during evaluation, while a CNAME cannot coexist with other records at the same name.

## Getting it

```sh
npm install github:gomyx/punot
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx liqez sample.dns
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
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N records |
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |

## What it catches

- Wildcard records do not match names that exist with other types.
- TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.
- Trailing dots make a name absolute; without one it may be completed with a search domain.
- TXT records longer than 255 bytes are split into several strings.

## Questions

**How big can inputs be?**
Inputs are processed record by record, so size is bounded by disk, not memory.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Known gaps

Malformed records are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on DNS records

SPF allows at most 10 DNS lookups during evaluation. A CNAME cannot coexist with other records at the same name. Wildcard records do not match names that exist with other types. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. Trailing dots make a name absolute; without one it may be completed with a search domain. TXT records longer than 255 bytes are split into several strings.

## Sample output

```
liqez [pass] record #1: SPF allows at most 10 DNS lookups during evaluation
liqez [pass] record #2: a CNAME cannot coexist with other records at the same name
liqez [pass] record #3: wildcard records do not match names that exist with other ty
liqez [note] record #4: TTLs are cached by resolvers, so lowering one takes effect o
liqez [pass] record #5: trailing dots make a name absolute; without one it may be co
liqez [pass] record #6: TXT records longer than 255 bytes are split into several str
liqez [pass] record #7: SPF allows at most 10 DNS lookups during evaluation
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Flags only, no config file. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.
