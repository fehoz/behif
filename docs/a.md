# mupel

I wrote mupel after the third time healthcheck stats in Dockerfiles broke a release; it is one Python file.

mupel - healthcheck stats for Dockerfiles, in Python

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

```sh
python -m mupel sample.docker
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

The short version: shell-form CMD runs under /bin/sh -c and does not receive signals directly. Also, a .dockerignore file controls what reaches the build context.

```sh
pip install git+https://github.com/fehoz/behif
```

Single file, standard library only. Works on Python 3.10 or newer.

- The latest tag is mutable and breaks reproducible builds.
- Build arguments declared before FROM are only visible to FROM lines.
- ADD auto-extracts local tar archives while COPY does not.
- Each RUN line creates a layer, so cleanup in a later line does not shrink the image.

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |
| `--limit N` | inspect at most N instructions |

Malformed instructions are flagged, not repaired.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Will it modify my Dockerfiles?**
No. `--write` creates a separate file and leaves the original alone.

Patches with a fixture are easy to merge.

Shell-form CMD runs under /bin/sh -c and does not receive signals directly. A .dockerignore file controls what reaches the build context. The latest tag is mutable and breaks reproducible builds. Build arguments declared before FROM are only visible to FROM lines. ADD auto-extracts local tar archives while COPY does not. Each RUN line creates a layer, so cleanup in a later line does not shrink the image.

```
mupel [note] instruction #1: shell-form CMD runs under /bin/sh -c and does not receive si
mupel [pass] instruction #2: a .dockerignore file controls what reaches the build context
mupel [pass] instruction #3: the latest tag is mutable and breaks reproducible builds
mupel [repair] instruction #4: build arguments declared before FROM are only visible to FRO
mupel [note] instruction #5: ADD auto-extracts local tar archives while COPY does not
mupel [note] instruction #6: each RUN line creates a layer, so cleanup in a later line do
mupel [repair] instruction #7: shell-form CMD runs under /bin/sh -c and does not receive si
```

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

Output is ordered and reproducible. Ambiguity is reported, never guessed. Flags only, no config file.

- v0.1.0: initial tagged release.
