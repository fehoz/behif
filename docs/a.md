# ditef

ditef is a Python utility that inspects geographic coordinates for route count issues and returns a precise exit code.

ditef - route count for geographic coordinates, in Python


## Running it

```sh
python -m ditef sample.geo
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.geo"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

It is easy to assume this is solved. It is not: degrees-minutes-seconds strings use several symbol conventions, while WGS84 and web mercator coordinates look alike but are not interchangeable.

## Getting it

```sh
pip install git+https://github.com/fehoz/behif
```

Single file, standard library only. Works on Python 3.10 or newer.

## Sample output

```
ditef [note] point #1: degrees-minutes-seconds strings use several symbol conventio
ditef [pass] point #2: WGS84 and web mercator coordinates look alike but are not in
ditef [repair] point #3: ring winding order matters in GeoJSON RFC 7946
ditef [note] point #4: distance on a sphere is not Euclidean; haversine is the usua
ditef [repair] point #5: polygons that cross the antimeridian need special handling
```
