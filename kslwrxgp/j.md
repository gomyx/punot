# qogiz

I wrote qogiz after the third time maintainer recap in Dockerfiles broke a release; it is one Python file.

qogiz - maintainer recap for Dockerfiles, in Python


## Links

- [Releases](https://github.com/gomyx/punot/releases) and [wiki](https://github.com/gomyx/punot/wiki)

## Motivation

Background. A .dockerignore file controls what reaches the build context. On top of that, each RUN line creates a layer, so cleanup in a later line does not shrink the image.

## Getting it

```sh
pip install git+https://github.com/gomyx/punot
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m qogiz sample.docker
```

From code:

```python
from main import run

code = run(["--write", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N instructions |
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |

## What it catches

- The latest tag is mutable and breaks reproducible builds.
- ADD auto-extracts local tar archives while COPY does not.
- Shell-form CMD runs under /bin/sh -c and does not receive signals directly.

## Questions

**How big can inputs be?**
Inputs are processed instruction by instruction, so size is bounded by disk, not memory.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Will it modify my Dockerfiles?**
No. `--write` creates a separate file and leaves the original alone.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Bug reports with a tiny reproducing instruction get fixed first.

## Notes on Dockerfiles

A .dockerignore file controls what reaches the build context. Each RUN line creates a layer, so cleanup in a later line does not shrink the image. The latest tag is mutable and breaks reproducible builds. ADD auto-extracts local tar archives while COPY does not. Shell-form CMD runs under /bin/sh -c and does not receive signals directly. Build arguments declared before FROM are only visible to FROM lines.

## Sample output

```
qogiz [repair] instruction #1: a .dockerignore file controls what reaches the build context
qogiz [pass] instruction #2: each RUN line creates a layer, so cleanup in a later line do
qogiz [pass] instruction #3: the latest tag is mutable and breaks reproducible builds
qogiz [repair] instruction #4: ADD auto-extracts local tar archives while COPY does not
qogiz [pass] instruction #5: shell-form CMD runs under /bin/sh -c and does not receive si
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Strict by default, with flags to loosen. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
