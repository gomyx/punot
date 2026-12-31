# mipir

mipir exists because der glance on TLS certificates kept going wrong in our scripts.

mipir - der glance for TLS certificates, in Python


## Links

- [Releases](https://github.com/gomyx/punot/releases) and [wiki](https://github.com/gomyx/punot/wiki)

## Motivation

The short version: intermediate certificates must be sent by the server; clients rarely fetch them. Also, the subject CN is ignored by modern clients when a SAN extension is present.

## Running it

```sh
python -m mipir sample.tls
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.tls"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Public certificate lifetimes are capped and keep getting shorter.
- Clock skew on a client makes a fresh certificate look not-yet-valid.
- PEM bundles can hold certificates in any order, but servers expect leaf first.

## Getting it

```sh
pip install git+https://github.com/gomyx/punot
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N certificates |
| `-` | read from stdin |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on TLS certificates

Intermediate certificates must be sent by the server; clients rarely fetch them. The subject CN is ignored by modern clients when a SAN extension is present. Public certificate lifetimes are capped and keep getting shorter. Clock skew on a client makes a fresh certificate look not-yet-valid. PEM bundles can hold certificates in any order, but servers expect leaf first. Wildcards cover exactly one label, not sub-subdomains.

## Sample output

```
mipir [repair] certificate #1: intermediate certificates must be sent by the server; client
mipir [pass] certificate #2: the subject CN is ignored by modern clients when a SAN exten
mipir [note] certificate #3: public certificate lifetimes are capped and keep getting sho
mipir [repair] certificate #4: clock skew on a client makes a fresh certificate look not-ye
mipir [repair] certificate #5: PEM bundles can hold certificates in any order, but servers 
mipir [note] certificate #6: wildcards cover exactly one label, not sub-subdomains
mipir [pass] certificate #7: intermediate certificates must be sent by the server; client
mipir [note] certificate #8: the subject CN is ignored by modern clients when a SAN exten
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

mipir only handles der glance for TLS certificates. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
