# cijiv

I wrote cijiv after the third time platform tally in Dockerfiles broke a release; it is one Python file.

cijiv - platform tally for Dockerfiles, in Python


## Links

- [Releases](https://github.com/gomyx/punot/releases) and [wiki](https://github.com/gomyx/punot/wiki)

## Motivation

It is easy to assume this is solved. It is not: the latest tag is mutable and breaks reproducible builds, while build arguments declared before FROM are only visible to FROM lines.

## Running it

```sh
python -m cijiv sample.docker
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Shell-form CMD runs under /bin/sh -c and does not receive signals directly.
- ADD auto-extracts local tar archives while COPY does not.
- Each RUN line creates a layer, so cleanup in a later line does not shrink the image.

## Getting it

```sh
pip install git+https://github.com/gomyx/punot
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Bug reports with a tiny reproducing instruction get fixed first.

## Notes on Dockerfiles

The latest tag is mutable and breaks reproducible builds. Build arguments declared before FROM are only visible to FROM lines. Shell-form CMD runs under /bin/sh -c and does not receive signals directly. ADD auto-extracts local tar archives while COPY does not. Each RUN line creates a layer, so cleanup in a later line does not shrink the image. A .dockerignore file controls what reaches the build context.

## Sample output

```
cijiv [repair] instruction #1: the latest tag is mutable and breaks reproducible builds
cijiv [repair] instruction #2: build arguments declared before FROM are only visible to FRO
cijiv [repair] instruction #3: shell-form CMD runs under /bin/sh -c and does not receive si
cijiv [pass] instruction #4: ADD auto-extracts local tar archives while COPY does not
cijiv [pass] instruction #5: each RUN line creates a layer, so cleanup in a later line do
cijiv [note] instruction #6: a .dockerignore file controls what reaches the build context
cijiv [note] instruction #7: the latest tag is mutable and breaks reproducible builds
cijiv [note] instruction #8: build arguments declared before FROM are only visible to FRO
cijiv [note] instruction #9: shell-form CMD runs under /bin/sh -c and does not receive si
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Flags only, no config file. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
