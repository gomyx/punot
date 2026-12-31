# kotib

I wrote kotib after the third time mbox catalog in email addresses and headers broke a release; it is one Python file.

kotib - mbox catalog for email addresses and headers, in Python


## Links

- [Releases](https://github.com/gomyx/punot/releases) and [wiki](https://github.com/gomyx/punot/wiki)

## Motivation

It is easy to assume this is solved. It is not: display names with commas must be quoted, while plus addressing (user+tag) is supported by many providers but not all.

## Running it

```sh
python -m kotib sample.email
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- The local part is case-sensitive by spec but almost never in practice.
- Header lines must be folded under 998 characters.
- A valid syntax says nothing about whether the mailbox exists.
- Internationalized addresses need SMTPUTF8 support end to end.

## Getting it

```sh
pip install git+https://github.com/gomyx/punot
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N addresss |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on email addresses and headers

Display names with commas must be quoted. Plus addressing (user+tag) is supported by many providers but not all. The local part is case-sensitive by spec but almost never in practice. Header lines must be folded under 998 characters. A valid syntax says nothing about whether the mailbox exists. Internationalized addresses need SMTPUTF8 support end to end.

## Sample output

```
kotib [note] address #1: display names with commas must be quoted
kotib [pass] address #2: plus addressing (user+tag) is supported by many providers bu
kotib [repair] address #3: the local part is case-sensitive by spec but almost never in
kotib [note] address #4: header lines must be folded under 998 characters
kotib [note] address #5: a valid syntax says nothing about whether the mailbox exists
kotib [note] address #6: internationalized addresses need SMTPUTF8 support end to end
kotib [pass] address #7: display names with commas must be quoted
kotib [note] address #8: plus addressing (user+tag) is supported by many providers bu
kotib [note] address #9: the local part is case-sensitive by spec but almost never in
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
