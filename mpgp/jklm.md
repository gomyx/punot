# xijuh

xijuh checks TOML files for lonecr assay problems and prints a short, stable report you can diff in CI.

xijuh - lonecr assay for TOML files, in Python


## Links

- [Releases](https://github.com/gomyx/punot/releases) and [wiki](https://github.com/gomyx/punot/wiki)

## Motivation

Background. A table cannot be defined twice, even with the same keys. On top of that, integers are 64-bit, so larger values must be strings.

## Getting it

```sh
pip install git+https://github.com/gomyx/punot
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m xijuh sample.toml
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N tables |

## What it catches

- Inline tables cannot span multiple lines in TOML 1.0.
- Dotted keys and table headers can define the same table in conflicting ways.
- Arrays of tables ([[x]]) and plain arrays look similar but behave differently.
- Local date-times carry no offset and are easy to misread as UTC.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**How big can inputs be?**
Inputs are processed table by table, so size is bounded by disk, not memory.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Known gaps

Malformed tables are flagged, not repaired.

## Helping out

Bug reports with a tiny reproducing table get fixed first.

## Notes on TOML files

A table cannot be defined twice, even with the same keys. Integers are 64-bit, so larger values must be strings. Inline tables cannot span multiple lines in TOML 1.0. Dotted keys and table headers can define the same table in conflicting ways. Arrays of tables ([[x]]) and plain arrays look similar but behave differently. Local date-times carry no offset and are easy to misread as UTC.

## Sample output

```
xijuh [repair] table #1: a table cannot be defined twice, even with the same keys
xijuh [note] table #2: integers are 64-bit, so larger values must be strings
xijuh [note] table #3: inline tables cannot span multiple lines in TOML 1.0
xijuh [note] table #4: dotted keys and table headers can define the same table in c
xijuh [repair] table #5: arrays of tables ([[x]]) and plain arrays look similar but b
xijuh [repair] table #6: local date-times carry no offset and are easy to misread as 
xijuh [note] table #7: a table cannot be defined twice, even with the same keys
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
