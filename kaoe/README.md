# tofid

I wrote tofid after the third time vibrance inventory in color values broke a release; it is one Python file.

tofid - vibrance inventory for color values, in Python


## Links

- [Releases](https://github.com/gomyx/punot/releases) and [wiki](https://github.com/gomyx/punot/wiki)

## Motivation

It is easy to assume this is solved. It is not: sRGB values are gamma-encoded, so averaging them darkens the result, while hex colors come in 3, 4, 6 and 8 digit forms.

## Running it

```sh
python -m tofid sample.color
```

From code:

```python
from main import run

code = run(["--write", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Named CSS colors differ slightly from X11 names with the same spelling.
- WCAG contrast uses relative luminance, not perceived lightness.
- HSL lightness is not perceptually uniform; OKLCH is closer.
- Alpha may be written as 0-1 or as a percentage.

## Getting it

```sh
pip install git+https://github.com/gomyx/punot
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Malformed colors are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on color values

SRGB values are gamma-encoded, so averaging them darkens the result. Hex colors come in 3, 4, 6 and 8 digit forms. Named CSS colors differ slightly from X11 names with the same spelling. WCAG contrast uses relative luminance, not perceived lightness. HSL lightness is not perceptually uniform; OKLCH is closer. Alpha may be written as 0-1 or as a percentage.

## Sample output

```
tofid [pass] color #1: sRGB values are gamma-encoded, so averaging them darkens the
tofid [note] color #2: hex colors come in 3, 4, 6 and 8 digit forms
tofid [repair] color #3: named CSS colors differ slightly from X11 names with the sam
tofid [repair] color #4: WCAG contrast uses relative luminance, not perceived lightne
tofid [pass] color #5: HSL lightness is not perceptually uniform; OKLCH is closer
tofid [note] color #6: alpha may be written as 0-1 or as a percentage
tofid [repair] color #7: sRGB values are gamma-encoded, so averaging them darkens the
tofid [note] color #8: hex colors come in 3, 4, 6 and 8 digit forms
tofid [pass] color #9: named CSS colors differ slightly from X11 names with the sam
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

tofid only handles vibrance inventory for color values. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
