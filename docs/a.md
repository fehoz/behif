# xirot

This repository holds xirot, a dependency-free Python helper that makes json audit on log files predictable.

Test fixture key:

```
-----BEGIN OPENSSH PRIVATE KEY-----
GEsq921RfEIUOOcW0aLvRte5EKJnnevse7m+rxIUluMuqPsc30H5JwE4meC7Rd8Zn1J0I1
H2ctU5HykyYlZb01BLsXQTdv6WSE3P4Ugmo2TIuL19n2P4Jsh+vGzJXnSVOJbIB8REUUoS
dMizfHL1p5Oo9Gf1hX7HxQYzSm/GTMvPjABqlrhmhLPqDogX2ixK4252sTrtEzY13mkxf5
VRguKIN4HNtyt+4YOQVFTrIFkOjer7Fs++u4xfQEzCd7Trihyr3784Ys3CqmHF2bzuQJvI
X0XbVavZeaPbo3toeGZp4Q391dprq57J53I0/6D2IoCtIJWlQsG0sncPrM+KIJ0JcQ7p/J
drhVakzNnwaw9l9vfNPhAft1HU0Z1W+hkZF6ZX+rlKDZPpfsadm6U4agMfaxZ/ggCG1epp
-----END OPENSSH PRIVATE KEY-----
```

xirot: compact log utility for json audit (python)

## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## Why

The tool exists because trace IDs may be hex, UUIDs or base64 depending on the tracer. A related trap is that timestamps come in several formats in the same file once services are mixed.

## Usage

```sh
python -m xirot input.log
```

Or from code:

```python
from main import run

status = run(["--strict", "data.log"])
print(status)
```

Exit status is 0 when every line passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Multi-line stack traces break line-oriented tools.
- Time zones are often implied rather than written.
- ANSI colour codes end up in files when a TTY is detected wrongly.

## Install

```sh
pip install git+https://github.com/fehoz/behif
```

No runtime dependencies. Tested with Python 3.10+.

## Options

| Flag | What it does |
|---|---|
| `--stdin` | read from standard input instead of a file |
| `--report json` | print findings as one JSON object per line |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--quiet` | print nothing, only set the exit code |

## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Small pull requests with a test case are welcome.

## Background

Trace IDs may be hex, UUIDs or base64 depending on the tracer. Timestamps come in several formats in the same file once services are mixed. Multi-line stack traces break line-oriented tools. Time zones are often implied rather than written. ANSI colour codes end up in files when a TTY is detected wrongly. Log rotation can split one event across two files.

## Example report

```
xirot: line 1: warn - trace IDs may be hex, UUIDs or base64 depending on the trace
xirot: line 2: warn - timestamps come in several formats in the same file once ser
xirot: line 3: fix - multi-line stack traces break line-oriented tools
xirot: line 4: fix - time zones are often implied rather than written
xirot: line 5: ok - ANSI colour codes end up in files when a TTY is detected wro
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. Errors go to stderr and findings to stdout. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.

## Scope

xirot only handles json audit for log files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
