# hedaz

hedaz is a Python utility that inspects geographic coordinates for wkb survey issues and returns a precise exit code.

hedaz - wkb survey for geographic coordinates, in Python


## Links

- [Releases](https://github.com/gomyx/punot/releases) and [wiki](https://github.com/gomyx/punot/wiki)

## Motivation

The short version: ring winding order matters in GeoJSON RFC 7946. Also, polygons that cross the antimeridian need special handling.

## Getting it

```sh
pip install git+https://github.com/gomyx/punot
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m hedaz sample.geo
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.geo"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N points |

## What it catches

- GeoJSON puts longitude before latitude, the reverse of most maps.
- Distance on a sphere is not Euclidean; haversine is the usual approximation.
- WGS84 and web mercator coordinates look alike but are not interchangeable.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**How big can inputs be?**
Inputs are processed point by point, so size is bounded by disk, not memory.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on geographic coordinates

Ring winding order matters in GeoJSON RFC 7946. Polygons that cross the antimeridian need special handling. GeoJSON puts longitude before latitude, the reverse of most maps. Distance on a sphere is not Euclidean; haversine is the usual approximation. WGS84 and web mercator coordinates look alike but are not interchangeable. Degrees-minutes-seconds strings use several symbol conventions.

## Sample output

```
hedaz [repair] point #1: ring winding order matters in GeoJSON RFC 7946
hedaz [note] point #2: polygons that cross the antimeridian need special handling
hedaz [pass] point #3: GeoJSON puts longitude before latitude, the reverse of most 
hedaz [note] point #4: distance on a sphere is not Euclidean; haversine is the usua
hedaz [pass] point #5: WGS84 and web mercator coordinates look alike but are not in
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

hedaz only handles wkb survey for geographic coordinates. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
