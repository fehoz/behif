# xoxod

xoxod: point it at your geographic coordinates, get a list of elevation stats findings, nothing more.

xoxod - elevation stats for geographic coordinates, in Python

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

The short version: distance on a sphere is not Euclidean; haversine is the usual approximation. Also, polygons that cross the antimeridian need special handling.

```sh
pip install git+https://github.com/fehoz/behif
```

Single file, standard library only. Works on Python 3.10 or newer.

```sh
python -m xoxod sample.geo
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.geo"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N points |

- GeoJSON puts longitude before latitude, the reverse of most maps.
- Ring winding order matters in GeoJSON RFC 7946.
- WGS84 and web mercator coordinates look alike but are not interchangeable.
- Degrees-minutes-seconds strings use several symbol conventions.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**How big can inputs be?**
Inputs are processed point by point, so size is bounded by disk, not memory.

**Will it modify my geographic coordinates?**
No. `--write` creates a separate file and leaves the original alone.

Speed is secondary to correct, repeatable results.

If it mis-reports something, attach the input; that is all I need.

Distance on a sphere is not Euclidean; haversine is the usual approximation. Polygons that cross the antimeridian need special handling. GeoJSON puts longitude before latitude, the reverse of most maps. Ring winding order matters in GeoJSON RFC 7946. WGS84 and web mercator coordinates look alike but are not interchangeable. Degrees-minutes-seconds strings use several symbol conventions.

```
xoxod [repair] point #1: distance on a sphere is not Euclidean; haversine is the usua
xoxod [pass] point #2: polygons that cross the antimeridian need special handling
xoxod [note] point #3: GeoJSON puts longitude before latitude, the reverse of most 
xoxod [pass] point #4: ring winding order matters in GeoJSON RFC 7946
xoxod [repair] point #5: WGS84 and web mercator coordinates look alike but are not in
```

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

Output is ordered and reproducible. Ambiguity is reported, never guessed. Strict by default, with flags to loosen.

- v0.1.0: initial tagged release.
