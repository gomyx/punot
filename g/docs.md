# cocen

I wrote cocen after the third time major inventory in version strings broke a release; it is one TypeScript file.

cocen - major inventory for version strings, in TypeScript


## Links

- [Releases](https://github.com/gomyx/punot/releases) and [wiki](https://github.com/gomyx/punot/wiki)

## Motivation

It is easy to assume this is solved. It is not: leading zeros in numeric fields are invalid, while caret ranges treat 0.x versions differently from 1.x and above.

## Running it

```sh
npx cocen sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Build metadata after + is ignored for precedence.
- A leading v is common in tags but not part of the semver grammar.
- Numeric pre-release identifiers compare numerically, others lexically.

## Getting it

```sh
npm install github:gomyx/punot
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N versions |
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Malformed versions are flagged, not repaired.

## Helping out

Bug reports with a tiny reproducing version get fixed first.

## Notes on version strings

Leading zeros in numeric fields are invalid. Caret ranges treat 0.x versions differently from 1.x and above. Build metadata after + is ignored for precedence. A leading v is common in tags but not part of the semver grammar. Numeric pre-release identifiers compare numerically, others lexically. Pre-release versions sort before the release with the same core version.

## Sample output

```
cocen [note] version #1: leading zeros in numeric fields are invalid
cocen [repair] version #2: caret ranges treat 0.x versions differently from 1.x and abo
cocen [pass] version #3: build metadata after + is ignored for precedence
cocen [note] version #4: a leading v is common in tags but not part of the semver gra
cocen [repair] version #5: numeric pre-release identifiers compare numerically, others 
cocen [repair] version #6: pre-release versions sort before the release with the same c
cocen [repair] version #7: leading zeros in numeric fields are invalid
cocen [pass] version #8: caret ranges treat 0.x versions differently from 1.x and abo
cocen [repair] version #9: build metadata after + is ignored for precedence
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Flags only, no config file. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

cocen only handles major inventory for version strings. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
