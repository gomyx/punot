# jesup

jesup is a Python utility that inspects email addresses and headers for replyto survey issues and returns a precise exit code.

jesup - replyto survey for email addresses and headers, in Python


## Links

- [Releases](https://github.com/gomyx/punot/releases) and [wiki](https://github.com/gomyx/punot/wiki)

## Running it

```sh
python -m jesup sample.email
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

It is easy to assume this is solved. It is not: internationalized addresses need SMTPUTF8 support end to end, while header lines must be folded under 998 characters.

## Getting it

```sh
pip install git+https://github.com/gomyx/punot
```

Single file, standard library only. Works on Python 3.10 or newer.

## What it catches

- A valid syntax says nothing about whether the mailbox exists.
- Plus addressing (user+tag) is supported by many providers but not all.
- Display names with commas must be quoted.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Questions

**Will it modify my email addresses and headers?**
No. `--write` creates a separate file and leaves the original alone.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

Bug reports with a tiny reproducing address get fixed first.

## Notes on email addresses and headers

Internationalized addresses need SMTPUTF8 support end to end. Header lines must be folded under 998 characters. A valid syntax says nothing about whether the mailbox exists. Plus addressing (user+tag) is supported by many providers but not all. Display names with commas must be quoted. The local part is case-sensitive by spec but almost never in practice.

## Sample output

```
jesup [repair] address #1: internationalized addresses need SMTPUTF8 support end to end
jesup [note] address #2: header lines must be folded under 998 characters
jesup [note] address #3: a valid syntax says nothing about whether the mailbox exists
jesup [note] address #4: plus addressing (user+tag) is supported by many providers bu
jesup [note] address #5: display names with commas must be quoted
jesup [note] address #6: the local part is case-sensitive by spec but almost never in
jesup [repair] address #7: internationalized addresses need SMTPUTF8 support end to end
jesup [note] address #8: header lines must be folded under 998 characters
jesup [repair] address #9: a valid syntax says nothing about whether the mailbox exists
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
