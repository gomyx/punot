# pekeh

pekeh exists because scratch recap on Dockerfiles kept going wrong in our scripts.

pekeh - scratch recap for Dockerfiles, in Python


## Links

- [Releases](https://github.com/gomyx/punot/releases) and [wiki](https://github.com/gomyx/punot/wiki)

## Motivation

Background. A .dockerignore file controls what reaches the build context. On top of that, each RUN line creates a layer, so cleanup in a later line does not shrink the image.

## Running it

```sh
python -m pekeh sample.docker
```

From code:

```python
from main import run

code = run(["--write", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Shell-form CMD runs under /bin/sh -c and does not receive signals directly.
- The latest tag is mutable and breaks reproducible builds.
- ADD auto-extracts local tar archives while COPY does not.

## Getting it

```sh
pip install git+https://github.com/gomyx/punot
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N instructions |

## Known gaps

Malformed instructions are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on Dockerfiles

A .dockerignore file controls what reaches the build context. Each RUN line creates a layer, so cleanup in a later line does not shrink the image. Shell-form CMD runs under /bin/sh -c and does not receive signals directly. The latest tag is mutable and breaks reproducible builds. ADD auto-extracts local tar archives while COPY does not. Build arguments declared before FROM are only visible to FROM lines.

## Sample output

```
pekeh [repair] instruction #1: a .dockerignore file controls what reaches the build context
pekeh [pass] instruction #2: each RUN line creates a layer, so cleanup in a later line do
pekeh [pass] instruction #3: shell-form CMD runs under /bin/sh -c and does not receive si
pekeh [note] instruction #4: the latest tag is mutable and breaks reproducible builds
pekeh [note] instruction #5: ADD auto-extracts local tar archives while COPY does not
pekeh [pass] instruction #6: build arguments declared before FROM are only visible to FRO
pekeh [pass] instruction #7: a .dockerignore file controls what reaches the build context
pekeh [pass] instruction #8: each RUN line creates a layer, so cleanup in a later line do
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Output is ordered and reproducible. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

pekeh only handles scratch recap for Dockerfiles. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
