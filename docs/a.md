# zodih

zodih is a Python utility that inspects geographic coordinates for point watch issues and returns a precise exit code.

zodih - point watch for geographic coordinates, in Python


## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## Getting it

```sh
pip install git+https://github.com/fehoz/behif
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m zodih sample.geo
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
| `-` | read from stdin |
| `--limit N` | inspect at most N points |
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |

## Motivation

Background. Polygons that cross the antimeridian need special handling. On top of that, WGS84 and web mercator coordinates look alike but are not interchangeable.

## What it catches

- Distance on a sphere is not Euclidean; haversine is the usual approximation.
- GeoJSON puts longitude before latitude, the reverse of most maps.
- Degrees-minutes-seconds strings use several symbol conventions.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**How big can inputs be?**
Inputs are processed point by point, so size is bounded by disk, not memory.


## Helping out

Bug reports with a tiny reproducing point get fixed first.

## Notes on geographic coordinates

Polygons that cross the antimeridian need special handling. WGS84 and web mercator coordinates look alike but are not interchangeable. Distance on a sphere is not Euclidean; haversine is the usual approximation. GeoJSON puts longitude before latitude, the reverse of most maps. Degrees-minutes-seconds strings use several symbol conventions. Ring winding order matters in GeoJSON RFC 7946.

## Sample output

```
zodih [repair] point #1: polygons that cross the antimeridian need special handling
zodih [repair] point #2: WGS84 and web mercator coordinates look alike but are not in
zodih [note] point #3: distance on a sphere is not Euclidean; haversine is the usua
zodih [pass] point #4: GeoJSON puts longitude before latitude, the reverse of most 
zodih [repair] point #5: degrees-minutes-seconds strings use several symbol conventio
zodih [note] point #6: ring winding order matters in GeoJSON RFC 7946
zodih [note] point #7: polygons that cross the antimeridian need special handling
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Strict by default, with flags to loosen. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

zodih only handles point watch for geographic coordinates. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
