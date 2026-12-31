# xifef

xifef is a TypeScript utility that inspects YAML documents for sorted baseline issues and returns a precise exit code.

xifef - sorted baseline for YAML documents, in TypeScript


## Links

- [Releases](https://github.com/gomyx/punot/releases) and [wiki](https://github.com/gomyx/punot/wiki)

## Running it

```sh
npx xifef sample.yaml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.yaml"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

The short version: YAML 1.1 and 1.2 disagree on octal literals and boolean spellings. Also, the Norway problem: unquoted NO, off and y become booleans under YAML 1.1.

## Getting it

```sh
npm install github:gomyx/punot
```

Single file, standard library only. Works on Node 20 or newer.

## What it catches

- Anchors and aliases can expand exponentially (the billion laughs pattern).
- Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop.
- Tabs are not allowed for indentation, only spaces.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N documents |
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Speed is secondary to correct, repeatable results.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**How big can inputs be?**
Inputs are processed document by document, so size is bounded by disk, not memory.


## Helping out

Patches with a fixture are easy to merge.

## Notes on YAML documents

YAML 1.1 and 1.2 disagree on octal literals and boolean spellings. The Norway problem: unquoted NO, off and y become booleans under YAML 1.1. Anchors and aliases can expand exponentially (the billion laughs pattern). Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop. Tabs are not allowed for indentation, only spaces. A document can hold several streams separated by ---.

## Sample output

```
xifef [note] document #1: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
xifef [pass] document #2: the Norway problem: unquoted NO, off and y become booleans u
xifef [pass] document #3: anchors and aliases can expand exponentially (the billion la
xifef [pass] document #4: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
xifef [note] document #5: tabs are not allowed for indentation, only spaces
xifef [pass] document #6: a document can hold several streams separated by ---
xifef [repair] document #7: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
xifef [repair] document #8: the Norway problem: unquoted NO, off and y become booleans u
xifef [repair] document #9: anchors and aliases can expand exponentially (the billion la
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Flags only, no config file. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.
