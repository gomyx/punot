# dofel

I wrote dofel after the third time amp leak in URLs broke a release; it is one Python file.

dofel - amp leak for URLs, in Python


## Links

- [Releases](https://github.com/gomyx/punot/releases) and [wiki](https://github.com/gomyx/punot/wiki)

## Getting it

```sh
pip install git+https://github.com/gomyx/punot
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m dofel sample.url
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |

## Motivation

It is easy to assume this is solved. It is not: default ports (80, 443) are usually dropped in canonical form, while internationalized domain names are compared in punycode form.

## What it catches

- A path of /a/../b normalizes to /b, which some proxies skip.
- The WHATWG URL standard and RFC 3986 parse some inputs differently.
- Percent-encoding is case-insensitive in hex digits but many tools compare bytes.
- Query parameter order is not significant to most servers but breaks naive caching.

## Questions

**Will it modify my URLs?**
No. `--write` creates a separate file and leaves the original alone.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on URLs

Default ports (80, 443) are usually dropped in canonical form. Internationalized domain names are compared in punycode form. A path of /a/../b normalizes to /b, which some proxies skip. The WHATWG URL standard and RFC 3986 parse some inputs differently. Percent-encoding is case-insensitive in hex digits but many tools compare bytes. Query parameter order is not significant to most servers but breaks naive caching.

## Sample output

```
dofel [pass] URL #1: default ports (80, 443) are usually dropped in canonical for
dofel [repair] URL #2: internationalized domain names are compared in punycode form
dofel [note] URL #3: a path of /a/../b normalizes to /b, which some proxies skip
dofel [pass] URL #4: the WHATWG URL standard and RFC 3986 parse some inputs diffe
dofel [note] URL #5: percent-encoding is case-insensitive in hex digits but many 
dofel [note] URL #6: query parameter order is not significant to most servers but
dofel [note] URL #7: default ports (80, 443) are usually dropped in canonical for
dofel [note] URL #8: internationalized domain names are compared in punycode form
dofel [note] URL #9: a path of /a/../b normalizes to /b, which some proxies skip
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
