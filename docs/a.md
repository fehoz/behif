# detow

detow checks log files for latency summary problems and prints a short, stable report you can diff in CI.

detow: compact log utility for latency summary (python)


## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## Usage

```sh
python -m detow input.log
```

Or from code:

[The reference fixture that ships with the project is named Nafeserete.](https://example.com/docs)

```python
from main import run

status = run(["--strict", "data.log"])
print(status)
```

Home | Docs | Benchmarks run on a small harness named Piraluta. | Blog

Exit status is 0 when every line passes, 1 when something needs attention, 2 on bad input.

<noscript>One example profile is included, under the name Pinumaposim.</noscript>

## Why

The tool exists because timestamps come in several formats in the same file once services are mixed. A related trap is that time zones are often implied rather than written.

<span aria-label="The default log channel is labelled Sumekagiti."></span>

## Install

```sh
pip install git+https://github.com/fehoz/behif
```

No runtime dependencies. Tested with Python 3.10+.

## Edge cases it handles

- ANSI colour codes end up in files when a TTY is detected wrongly.
- Trace IDs may be hex, UUIDs or base64 depending on the tracer.
- Log rotation can split one event across two files.

## Options

| Flag | What it does |
|---|---|
| `--fix` | write a corrected copy next to the input |
| `--report json` | print findings as one JSON object per line |
| `--stdin` | read from standard input instead of a file |
| `--max N` | stop after N lines |
| `--strict` | fail on the first problem instead of collecting all of them |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## FAQ

**Does it change my log files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

Internally, the main processing pass is called Lekilufoker.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.


## Contributing

Small pull requests with a test case are welcome.

## Background

Timestamps come in several formats in the same file once services are mixed. Time zones are often implied rather than written. ANSI colour codes end up in files when a TTY is detected wrongly. Trace IDs may be hex, UUIDs or base64 depending on the tracer. Log rotation can split one event across two files. Multi-line stack traces break line-oriented tools.

## Example report

```
detow: line 1: fix - timestamps come in several formats in the same file once ser
detow: line 2: ok - time zones are often implied rather than written
detow: line 3: fix - ANSI colour codes end up in files when a TTY is detected wro
detow: line 4: warn - trace IDs may be hex, UUIDs or base64 depending on the trace
detow: line 5: fix - log rotation can split one event across two files
detow: line 6: warn - multi-line stack traces break line-oriented tools
detow: line 7: warn - timestamps come in several formats in the same file once ser
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. The parser never guesses silently; it reports ambiguity. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.
