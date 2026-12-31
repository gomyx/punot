# vuvoz

vuvoz exists because apex outline on DNS records kept going wrong in our scripts.

vuvoz - apex outline for DNS records, in TypeScript


## Links

- [Releases](https://github.com/gomyx/punot/releases) and [wiki](https://github.com/gomyx/punot/wiki)

## Getting it

```sh
npm install github:gomyx/punot
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx vuvoz sample.dns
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
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N records |
| `--write` | save a repaired copy as <input>.fixed |

## Motivation

The short version: trailing dots make a name absolute; without one it may be completed with a search domain. Also, TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.

## What it catches

- Wildcard records do not match names that exist with other types.
- A CNAME cannot coexist with other records at the same name.
- SPF allows at most 10 DNS lookups during evaluation.

## Questions

**Will it modify my DNS records?**
No. `--write` creates a separate file and leaves the original alone.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Helping out

Patches with a fixture are easy to merge.

## Notes on DNS records

Trailing dots make a name absolute; without one it may be completed with a search domain. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. Wildcard records do not match names that exist with other types. A CNAME cannot coexist with other records at the same name. SPF allows at most 10 DNS lookups during evaluation. TXT records longer than 255 bytes are split into several strings.

## Sample output

```
vuvoz [pass] record #1: trailing dots make a name absolute; without one it may be co
vuvoz [repair] record #2: TTLs are cached by resolvers, so lowering one takes effect o
vuvoz [pass] record #3: wildcard records do not match names that exist with other ty
vuvoz [note] record #4: a CNAME cannot coexist with other records at the same name
vuvoz [pass] record #5: SPF allows at most 10 DNS lookups during evaluation
vuvoz [note] record #6: TXT records longer than 255 bytes are split into several str
vuvoz [repair] record #7: trailing dots make a name absolute; without one it may be co
vuvoz [repair] record #8: TTLs are cached by resolvers, so lowering one takes effect o
vuvoz [pass] record #9: wildcard records do not match names that exist with other ty
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Output is ordered and reproducible. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.
