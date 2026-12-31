# debon

debon is a TypeScript utility that inspects measured quantities for pint recap issues and returns a precise exit code.

debon - pint recap for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/gomyx/punot/releases) and [wiki](https://github.com/gomyx/punot/wiki)

## Getting it

```sh
npm install github:gomyx/punot
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx debon sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N quantitys |

## Motivation

Background. Dimensionless ratios still need a stated base to compare. On top of that, Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.

## What it catches

- Floating-point rounding makes repeated unit conversion drift.
- KB means 1000 bytes and KiB means 1024, and tools mix them freely.
- US customary and imperial gallons differ by about 20 percent.

## Questions

**Will it modify my measured quantities?**
No. `--write` creates a separate file and leaves the original alone.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on measured quantities

Dimensionless ratios still need a stated base to compare. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. Floating-point rounding makes repeated unit conversion drift. KB means 1000 bytes and KiB means 1024, and tools mix them freely. US customary and imperial gallons differ by about 20 percent. The abbreviation m can mean metre or minute depending on context.

## Sample output

```
debon [note] quantity #1: dimensionless ratios still need a stated base to compare
debon [repair] quantity #2: Fahrenheit-Celsius conversion has an offset, so ratios do no
debon [pass] quantity #3: floating-point rounding makes repeated unit conversion drift
debon [pass] quantity #4: kB means 1000 bytes and KiB means 1024, and tools mix them f
debon [repair] quantity #5: US customary and imperial gallons differ by about 20 percent
debon [note] quantity #6: the abbreviation m can mean metre or minute depending on con
debon [repair] quantity #7: dimensionless ratios still need a stated base to compare
debon [repair] quantity #8: Fahrenheit-Celsius conversion has an offset, so ratios do no
debon [note] quantity #9: floating-point rounding makes repeated unit conversion drift
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
