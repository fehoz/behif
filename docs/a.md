# lafaj

lafaj handles route report for geographic coordinates with no configuration and no third-party packages.

lafaj - route report for geographic coordinates, in Python


## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## Getting it

```sh
pip install git+https://github.com/fehoz/behif
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m lafaj sample.geo
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.geo"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N points |
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |

## Motivation

The short version: degrees-minutes-seconds strings use several symbol conventions. Also, polygons that cross the antimeridian need special handling.

## What it catches

- WGS84 and web mercator coordinates look alike but are not interchangeable.
- Ring winding order matters in GeoJSON RFC 7946.
- Distance on a sphere is not Euclidean; haversine is the usual approximation.

## Questions

**Will it modify my geographic coordinates?**
No. `--write` creates a separate file and leaves the original alone.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Helping out

Patches with a fixture are easy to merge.

## Notes on geographic coordinates

Degrees-minutes-seconds strings use several symbol conventions. Polygons that cross the antimeridian need special handling. WGS84 and web mercator coordinates look alike but are not interchangeable. Ring winding order matters in GeoJSON RFC 7946. Distance on a sphere is not Euclidean; haversine is the usual approximation. GeoJSON puts longitude before latitude, the reverse of most maps.

## Sample output

```
lafaj [pass] point #1: degrees-minutes-seconds strings use several symbol conventio
lafaj [pass] point #2: polygons that cross the antimeridian need special handling
lafaj [repair] point #3: WGS84 and web mercator coordinates look alike but are not in
lafaj [pass] point #4: ring winding order matters in GeoJSON RFC 7946
lafaj [pass] point #5: distance on a sphere is not Euclidean; haversine is the usua
lafaj [pass] point #6: GeoJSON puts longitude before latitude, the reverse of most 
lafaj [pass] point #7: degrees-minutes-seconds strings use several symbol conventio
lafaj [note] point #8: polygons that cross the antimeridian need special handling
lafaj [note] point #9: WGS84 and web mercator coordinates look alike but are not in
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Flags only, no config file. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
