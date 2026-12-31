# jefib

jefib is a TypeScript utility that inspects measured quantities for tablespoon sample issues and returns a precise exit code.

jefib - tablespoon sample for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/gomyx/punot/releases) and [wiki](https://github.com/gomyx/punot/wiki)

## Motivation

It is easy to assume this is solved. It is not: floating-point rounding makes repeated unit conversion drift, while Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.

## Getting it

```sh
npm install github:gomyx/punot
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx jefib sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |

## What it catches

- The abbreviation m can mean metre or minute depending on context.
- US customary and imperial gallons differ by about 20 percent.
- KB means 1000 bytes and KiB means 1024, and tools mix them freely.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**How big can inputs be?**
Inputs are processed quantity by quantity, so size is bounded by disk, not memory.


## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on measured quantities

Floating-point rounding makes repeated unit conversion drift. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. The abbreviation m can mean metre or minute depending on context. US customary and imperial gallons differ by about 20 percent. KB means 1000 bytes and KiB means 1024, and tools mix them freely. Dimensionless ratios still need a stated base to compare.

## Sample output

```
jefib [pass] quantity #1: floating-point rounding makes repeated unit conversion drift
jefib [note] quantity #2: Fahrenheit-Celsius conversion has an offset, so ratios do no
jefib [note] quantity #3: the abbreviation m can mean metre or minute depending on con
jefib [pass] quantity #4: US customary and imperial gallons differ by about 20 percent
jefib [pass] quantity #5: kB means 1000 bytes and KiB means 1024, and tools mix them f
jefib [pass] quantity #6: dimensionless ratios still need a stated base to compare
jefib [note] quantity #7: floating-point rounding makes repeated unit conversion drift
jefib [note] quantity #8: Fahrenheit-Celsius conversion has an offset, so ratios do no
jefib [pass] quantity #9: the abbreviation m can mean metre or minute depending on con
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Flags only, no config file. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
