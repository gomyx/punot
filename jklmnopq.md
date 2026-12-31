# pohom

pohom is a TypeScript utility that inspects YAML documents for inlinecmt sanity issues and returns a precise exit code.

pohom - inlinecmt sanity for YAML documents, in TypeScript


## Links

- [Releases](https://github.com/gomyx/punot/releases) and [wiki](https://github.com/gomyx/punot/wiki)

## Getting it

```sh
npm install github:gomyx/punot
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx pohom sample.yaml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.yaml"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N documents |
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |

## Motivation

Background. Tabs are not allowed for indentation, only spaces. On top of that, the Norway problem: unquoted NO, off and y become booleans under YAML 1.1.

## What it catches

- A document can hold several streams separated by ---.
- Anchors and aliases can expand exponentially (the billion laughs pattern).
- YAML 1.1 and 1.2 disagree on octal literals and boolean spellings.

## Questions

**Will it modify my YAML documents?**
No. `--write` creates a separate file and leaves the original alone.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

Bug reports with a tiny reproducing document get fixed first.

## Notes on YAML documents

Tabs are not allowed for indentation, only spaces. The Norway problem: unquoted NO, off and y become booleans under YAML 1.1. A document can hold several streams separated by ---. Anchors and aliases can expand exponentially (the billion laughs pattern). YAML 1.1 and 1.2 disagree on octal literals and boolean spellings. Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop.

## Sample output

```
pohom [pass] document #1: tabs are not allowed for indentation, only spaces
pohom [note] document #2: the Norway problem: unquoted NO, off and y become booleans u
pohom [pass] document #3: a document can hold several streams separated by ---
pohom [pass] document #4: anchors and aliases can expand exponentially (the billion la
pohom [note] document #5: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
pohom [pass] document #6: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
pohom [note] document #7: tabs are not allowed for indentation, only spaces
pohom [pass] document #8: the Norway problem: unquoted NO, off and y become booleans u
pohom [pass] document #9: a document can hold several streams separated by ---
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Ambiguity is reported, never guessed. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

pohom only handles inlinecmt sanity for YAML documents. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
