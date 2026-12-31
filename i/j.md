# kiwuq

kiwuq is a Python utility that inspects geographic coordinates for hole rollup issues and returns a precise exit code.

kiwuq - hole rollup for geographic coordinates, in Python


## Links

- [Releases](https://github.com/gomyx/punot/releases) and [wiki](https://github.com/gomyx/punot/wiki)

## Motivation

The short version: GeoJSON puts longitude before latitude, the reverse of most maps. Also, degrees-minutes-seconds strings use several symbol conventions.

## Getting it

```sh
pip install git+https://github.com/gomyx/punot
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m kiwuq sample.geo
```

From code:

```python
from main import run

code = run(["--write", "sample.geo"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N points |
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |

## What it catches

- Polygons that cross the antimeridian need special handling.
- WGS84 and web mercator coordinates look alike but are not interchangeable.
- Distance on a sphere is not Euclidean; haversine is the usual approximation.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on geographic coordinates

GeoJSON puts longitude before latitude, the reverse of most maps. Degrees-minutes-seconds strings use several symbol conventions. Polygons that cross the antimeridian need special handling. WGS84 and web mercator coordinates look alike but are not interchangeable. Distance on a sphere is not Euclidean; haversine is the usual approximation. Ring winding order matters in GeoJSON RFC 7946.

## Sample output

```
kiwuq [note] point #1: GeoJSON puts longitude before latitude, the reverse of most 
kiwuq [repair] point #2: degrees-minutes-seconds strings use several symbol conventio
kiwuq [pass] point #3: polygons that cross the antimeridian need special handling
kiwuq [note] point #4: WGS84 and web mercator coordinates look alike but are not in
kiwuq [note] point #5: distance on a sphere is not Euclidean; haversine is the usua
kiwuq [pass] point #6: ring winding order matters in GeoJSON RFC 7946
kiwuq [note] point #7: GeoJSON puts longitude before latitude, the reverse of most 
kiwuq [pass] point #8: degrees-minutes-seconds strings use several symbol conventio
kiwuq [pass] point #9: polygons that cross the antimeridian need special handling
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Ambiguity is reported, never guessed. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
