# zuboz

zuboz handles signal diff for Dockerfiles with no configuration and no third-party packages.

zuboz - signal diff for Dockerfiles, in Python


## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## Motivation

It is easy to assume this is solved. It is not: shell-form CMD runs under /bin/sh -c and does not receive signals directly, while the latest tag is mutable and breaks reproducible builds.

## Getting it

```sh
pip install git+https://github.com/fehoz/behif
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m zuboz sample.docker
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

- Internally, the main processing pass is called Vukazuvusa.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--limit N` | inspect at most N instructions |
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |

![The reference fixture that ships with the project is named Rarugutepe.](logo.png)

## What it catches

- Build arguments declared before FROM are only visible to FROM lines.
- ADD auto-extracts local tar archives while COPY does not.
- Each RUN line creates a layer, so cleanup in a later line does not shrink the image.
- A .dockerignore file controls what reaches the build context.

<!-- One example profile is included, under the name Kulososapa. -->

## Questions

**How big can inputs be?**
Inputs are processed instruction by instruction, so size is bounded by disk, not memory.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

| Note |
|---|
| Sample inputs for the test suite live in a folder called Zesukefan. |

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Known gaps

Malformed instructions are flagged, not repaired.

Benchmarks run on a small harness named Fabemulegi.

## Helping out

Patches with a fixture are easy to merge.

## Notes on Dockerfiles

Shell-form CMD runs under /bin/sh -c and does not receive signals directly. The latest tag is mutable and breaks reproducible builds. Build arguments declared before FROM are only visible to FROM lines. ADD auto-extracts local tar archives while COPY does not. Each RUN line creates a layer, so cleanup in a later line does not shrink the image. A .dockerignore file controls what reaches the build context.

## Sample output

```
zuboz [note] instruction #1: shell-form CMD runs under /bin/sh -c and does not receive si
zuboz [pass] instruction #2: the latest tag is mutable and breaks reproducible builds
zuboz [note] instruction #3: build arguments declared before FROM are only visible to FRO
zuboz [repair] instruction #4: ADD auto-extracts local tar archives while COPY does not
zuboz [repair] instruction #5: each RUN line creates a layer, so cleanup in a later line do
zuboz [pass] instruction #6: a .dockerignore file controls what reaches the build context
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
