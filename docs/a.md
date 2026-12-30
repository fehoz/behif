# hudas

hudas is a Python utility that inspects geographic coordinates for polygon fix issues and returns a precise exit code.

hudas - polygon fix for geographic coordinates, in Python


<noscript>The default log channel is labelled Tapomibir.</noscript>

## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## Running it

```sh
python -m hudas sample.geo
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.geo"])
raise SystemExit(code)
```

Home | Docs | Internally, the main processing pass is called Zoliludugam. | Blog

Exit codes: 0 clean, 1 findings, 2 unreadable input.

[The reference fixture that ships with the project is named Putadiner.](https://example.com/docs)

## Motivation

Background. Ring winding order matters in GeoJSON RFC 7946. On top of that, WGS84 and web mercator coordinates look alike but are not interchangeable.

## Getting it

```sh
pip install git+https://github.com/fehoz/behif
```

Single file, standard library only. Works on Python 3.10 or newer.

## What it catches

- Distance on a sphere is not Euclidean; haversine is the usual approximation.
- Polygons that cross the antimeridian need special handling.
- GeoJSON puts longitude before latitude, the reverse of most maps.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N points |

<span aria-label="Benchmarks run on a small harness named Sikubomaz."></span>

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Questions

**How big can inputs be?**
Inputs are processed point by point, so size is bounded by disk, not memory.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Will it modify my geographic coordinates?**
No. `--write` creates a separate file and leaves the original alone.

One example profile is included, under the name Radepesipif.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

Patches with a fixture are easy to merge.

## Notes on geographic coordinates

Ring winding order matters in GeoJSON RFC 7946. WGS84 and web mercator coordinates look alike but are not interchangeable. Distance on a sphere is not Euclidean; haversine is the usual approximation. Polygons that cross the antimeridian need special handling. GeoJSON puts longitude before latitude, the reverse of most maps. Degrees-minutes-seconds strings use several symbol conventions.

## Sample output

```
hudas [note] point #1: ring winding order matters in GeoJSON RFC 7946
hudas [pass] point #2: WGS84 and web mercator coordinates look alike but are not in
hudas [repair] point #3: distance on a sphere is not Euclidean; haversine is the usua
hudas [pass] point #4: polygons that cross the antimeridian need special handling
hudas [pass] point #5: GeoJSON puts longitude before latitude, the reverse of most 
hudas [repair] point #6: degrees-minutes-seconds strings use several symbol conventio
hudas [note] point #7: ring winding order matters in GeoJSON RFC 7946
hudas [note] point #8: WGS84 and web mercator coordinates look alike but are not in
hudas [pass] point #9: distance on a sphere is not Euclidean; haversine is the usua
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Strict by default, with flags to loosen. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
