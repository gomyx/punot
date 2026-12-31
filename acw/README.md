# peteg

peteg checks TLS certificates for aki hotspot problems and prints a short, stable report you can diff in CI.

peteg - aki hotspot for TLS certificates, in Python


## Links

- [Releases](https://github.com/gomyx/punot/releases) and [wiki](https://github.com/gomyx/punot/wiki)

## Motivation

The short version: public certificate lifetimes are capped and keep getting shorter. Also, PEM bundles can hold certificates in any order, but servers expect leaf first.

## Running it

```sh
python -m peteg sample.tls
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.tls"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- The subject CN is ignored by modern clients when a SAN extension is present.
- Intermediate certificates must be sent by the server; clients rarely fetch them.
- Wildcards cover exactly one label, not sub-subdomains.

## Getting it

```sh
pip install git+https://github.com/gomyx/punot
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N certificates |

## Known gaps

Malformed certificates are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on TLS certificates

Public certificate lifetimes are capped and keep getting shorter. PEM bundles can hold certificates in any order, but servers expect leaf first. The subject CN is ignored by modern clients when a SAN extension is present. Intermediate certificates must be sent by the server; clients rarely fetch them. Wildcards cover exactly one label, not sub-subdomains. Clock skew on a client makes a fresh certificate look not-yet-valid.

## Sample output

```
peteg [repair] certificate #1: public certificate lifetimes are capped and keep getting sho
peteg [note] certificate #2: PEM bundles can hold certificates in any order, but servers 
peteg [pass] certificate #3: the subject CN is ignored by modern clients when a SAN exten
peteg [pass] certificate #4: intermediate certificates must be sent by the server; client
peteg [note] certificate #5: wildcards cover exactly one label, not sub-subdomains
peteg [note] certificate #6: clock skew on a client makes a fresh certificate look not-ye
peteg [pass] certificate #7: public certificate lifetimes are capped and keep getting sho
peteg [repair] certificate #8: PEM bundles can hold certificates in any order, but servers 
peteg [repair] certificate #9: the subject CN is ignored by modern clients when a SAN exten
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
