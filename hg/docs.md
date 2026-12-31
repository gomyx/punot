# nepeg

nepeg is a Python utility that inspects Dockerfiles for oomkill breakdown issues and returns a precise exit code.

nepeg - oomkill breakdown for Dockerfiles, in Python


## Links

- [Releases](https://github.com/gomyx/punot/releases) and [wiki](https://github.com/gomyx/punot/wiki)

## Getting it

```sh
pip install git+https://github.com/gomyx/punot
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m nepeg sample.docker
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N instructions |
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |

## Motivation

The short version: build arguments declared before FROM are only visible to FROM lines. Also, each RUN line creates a layer, so cleanup in a later line does not shrink the image.

## What it catches

- The latest tag is mutable and breaks reproducible builds.
- Shell-form CMD runs under /bin/sh -c and does not receive signals directly.
- ADD auto-extracts local tar archives while COPY does not.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Will it modify my Dockerfiles?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

Bug reports with a tiny reproducing instruction get fixed first.

## Notes on Dockerfiles

Build arguments declared before FROM are only visible to FROM lines. Each RUN line creates a layer, so cleanup in a later line does not shrink the image. The latest tag is mutable and breaks reproducible builds. Shell-form CMD runs under /bin/sh -c and does not receive signals directly. ADD auto-extracts local tar archives while COPY does not. A .dockerignore file controls what reaches the build context.

## Sample output

```
nepeg [pass] instruction #1: build arguments declared before FROM are only visible to FRO
nepeg [pass] instruction #2: each RUN line creates a layer, so cleanup in a later line do
nepeg [repair] instruction #3: the latest tag is mutable and breaks reproducible builds
nepeg [repair] instruction #4: shell-form CMD runs under /bin/sh -c and does not receive si
nepeg [repair] instruction #5: ADD auto-extracts local tar archives while COPY does not
nepeg [repair] instruction #6: a .dockerignore file controls what reaches the build context
nepeg [pass] instruction #7: build arguments declared before FROM are only visible to FRO
nepeg [pass] instruction #8: each RUN line creates a layer, so cleanup in a later line do
nepeg [pass] instruction #9: the latest tag is mutable and breaks reproducible builds
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
