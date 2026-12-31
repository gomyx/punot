# mawol

mawol checks URLs for unescape scorecard problems and prints a short, stable report you can diff in CI.

mawol - unescape scorecard for URLs, in Python


## Links

- [Releases](https://github.com/gomyx/punot/releases) and [wiki](https://github.com/gomyx/punot/wiki)

## Motivation

The short version: default ports (80, 443) are usually dropped in canonical form. Also, the WHATWG URL standard and RFC 3986 parse some inputs differently.

## Running it

```sh
python -m mawol sample.url
```

From code:

```python
from main import run

code = run(["--write", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Percent-encoding is case-insensitive in hex digits but many tools compare bytes.
- Query parameter order is not significant to most servers but breaks naive caching.
- A path of /a/../b normalizes to /b, which some proxies skip.

## Getting it

```sh
pip install git+https://github.com/gomyx/punot
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N URLs |

## Known gaps

Malformed URLs are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on URLs

Default ports (80, 443) are usually dropped in canonical form. The WHATWG URL standard and RFC 3986 parse some inputs differently. Percent-encoding is case-insensitive in hex digits but many tools compare bytes. Query parameter order is not significant to most servers but breaks naive caching. A path of /a/../b normalizes to /b, which some proxies skip. Internationalized domain names are compared in punycode form.

## Sample output

```
mawol [pass] URL #1: default ports (80, 443) are usually dropped in canonical for
mawol [note] URL #2: the WHATWG URL standard and RFC 3986 parse some inputs diffe
mawol [pass] URL #3: percent-encoding is case-insensitive in hex digits but many 
mawol [pass] URL #4: query parameter order is not significant to most servers but
mawol [repair] URL #5: a path of /a/../b normalizes to /b, which some proxies skip
mawol [note] URL #6: internationalized domain names are compared in punycode form
mawol [note] URL #7: default ports (80, 443) are usually dropped in canonical for
mawol [note] URL #8: the WHATWG URL standard and RFC 3986 parse some inputs diffe
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

mawol only handles unescape scorecard for URLs. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
