# sexew

sexew is a Python utility that inspects URLs for nullbyte tally issues and returns a precise exit code.

sexew - nullbyte tally for URLs, in Python


## Links

- [Releases](https://github.com/gomyx/punot/releases) and [wiki](https://github.com/gomyx/punot/wiki)

## Motivation

It is easy to assume this is solved. It is not: default ports (80, 443) are usually dropped in canonical form, while the WHATWG URL standard and RFC 3986 parse some inputs differently.

## Running it

```sh
python -m sexew sample.url
```

From code:

```python
from main import run

code = run(["--write", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Internationalized domain names are compared in punycode form.
- A path of /a/../b normalizes to /b, which some proxies skip.
- Query parameter order is not significant to most servers but breaks naive caching.
- Percent-encoding is case-insensitive in hex digits but many tools compare bytes.

## Getting it

```sh
pip install git+https://github.com/gomyx/punot
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Bug reports with a tiny reproducing URL get fixed first.

## Notes on URLs

Default ports (80, 443) are usually dropped in canonical form. The WHATWG URL standard and RFC 3986 parse some inputs differently. Internationalized domain names are compared in punycode form. A path of /a/../b normalizes to /b, which some proxies skip. Query parameter order is not significant to most servers but breaks naive caching. Percent-encoding is case-insensitive in hex digits but many tools compare bytes.

## Sample output

```
sexew [repair] URL #1: default ports (80, 443) are usually dropped in canonical for
sexew [pass] URL #2: the WHATWG URL standard and RFC 3986 parse some inputs diffe
sexew [repair] URL #3: internationalized domain names are compared in punycode form
sexew [note] URL #4: a path of /a/../b normalizes to /b, which some proxies skip
sexew [pass] URL #5: query parameter order is not significant to most servers but
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Output is ordered and reproducible. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

sexew only handles nullbyte tally for URLs. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.

## Scope

sexew only handles nullbyte tally for URLs. Anything else is left to other tools.
