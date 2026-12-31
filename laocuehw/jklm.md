# sohup

sohup exists because sinusoid rubric on geographic coordinates kept going wrong in our scripts.

sohup - sinusoid rubric for geographic coordinates, in Python


## Links

- [Releases](https://github.com/gomyx/punot/releases) and [wiki](https://github.com/gomyx/punot/wiki)

## Motivation

It is easy to assume this is solved. It is not: ring winding order matters in GeoJSON RFC 7946, while degrees-minutes-seconds strings use several symbol conventions.

## Running it

```sh
python -m sohup sample.geo
```

From code:

```python
from main import run

code = run(["--write", "sample.geo"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- WGS84 and web mercator coordinates look alike but are not interchangeable.
- Distance on a sphere is not Euclidean; haversine is the usual approximation.
- GeoJSON puts longitude before latitude, the reverse of most maps.

## Getting it

```sh
pip install git+https://github.com/gomyx/punot
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |

## Known gaps

Malformed points are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on geographic coordinates

Ring winding order matters in GeoJSON RFC 7946. Degrees-minutes-seconds strings use several symbol conventions. WGS84 and web mercator coordinates look alike but are not interchangeable. Distance on a sphere is not Euclidean; haversine is the usual approximation. GeoJSON puts longitude before latitude, the reverse of most maps. Polygons that cross the antimeridian need special handling.

## Sample output

```
sohup [pass] point #1: ring winding order matters in GeoJSON RFC 7946
sohup [repair] point #2: degrees-minutes-seconds strings use several symbol conventio
sohup [pass] point #3: WGS84 and web mercator coordinates look alike but are not in
sohup [pass] point #4: distance on a sphere is not Euclidean; haversine is the usua
sohup [pass] point #5: GeoJSON puts longitude before latitude, the reverse of most 
sohup [note] point #6: polygons that cross the antimeridian need special handling
sohup [pass] point #7: ring winding order matters in GeoJSON RFC 7946
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

sohup only handles sinusoid rubric for geographic coordinates. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
