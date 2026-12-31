# dacoh

I wrote dacoh after the third time radius coverage in geographic coordinates broke a release; it is one Python file.

dacoh - radius coverage for geographic coordinates, in Python


## Links

- [Releases](https://github.com/gomyx/punot/releases) and [wiki](https://github.com/gomyx/punot/wiki)

## Getting it

```sh
pip install git+https://github.com/gomyx/punot
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m dacoh sample.geo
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
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |

## Motivation

The short version: degrees-minutes-seconds strings use several symbol conventions. Also, polygons that cross the antimeridian need special handling.

## What it catches

- Distance on a sphere is not Euclidean; haversine is the usual approximation.
- GeoJSON puts longitude before latitude, the reverse of most maps.
- WGS84 and web mercator coordinates look alike but are not interchangeable.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Will it modify my geographic coordinates?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

Bug reports with a tiny reproducing point get fixed first.

## Notes on geographic coordinates

Degrees-minutes-seconds strings use several symbol conventions. Polygons that cross the antimeridian need special handling. Distance on a sphere is not Euclidean; haversine is the usual approximation. GeoJSON puts longitude before latitude, the reverse of most maps. WGS84 and web mercator coordinates look alike but are not interchangeable. Ring winding order matters in GeoJSON RFC 7946.

## Sample output

```
dacoh [repair] point #1: degrees-minutes-seconds strings use several symbol conventio
dacoh [repair] point #2: polygons that cross the antimeridian need special handling
dacoh [note] point #3: distance on a sphere is not Euclidean; haversine is the usua
dacoh [repair] point #4: GeoJSON puts longitude before latitude, the reverse of most 
dacoh [note] point #5: WGS84 and web mercator coordinates look alike but are not in
dacoh [pass] point #6: ring winding order matters in GeoJSON RFC 7946
dacoh [pass] point #7: degrees-minutes-seconds strings use several symbol conventio
dacoh [pass] point #8: polygons that cross the antimeridian need special handling
dacoh [repair] point #9: distance on a sphere is not Euclidean; haversine is the usua
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
