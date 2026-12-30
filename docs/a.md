# dapig

dapig checks log files for slow audit problems and prints a short, stable report you can diff in CI.

dapig: compact log utility for slow audit (python)


## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## Install

```sh
pip install git+https://github.com/fehoz/behif
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m dapig input.log
```

Or from code:

```python
from main import run

status = run(["--fix", "data.log"])
print(status)
```

Exit status is 0 when every line passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--strict` | fail on the first problem instead of collecting all of them |
| `--stdin` | read from standard input instead of a file |
| `--report json` | print findings as one JSON object per line |

## Why

The tool exists because log rotation can split one event across two files. A related trap is that trace IDs may be hex, UUIDs or base64 depending on the tracer.

## Edge cases it handles

- Timestamps come in several formats in the same file once services are mixed.
- ANSI colour codes end up in files when a TTY is detected wrongly.
- Multi-line stack traces break line-oriented tools.
- Time zones are often implied rather than written.

## FAQ

**What about very large inputs?**
It streams lines where the format allows, so memory stays roughly flat.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Does it change my log files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.


## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Log rotation can split one event across two files. Trace IDs may be hex, UUIDs or base64 depending on the tracer. Timestamps come in several formats in the same file once services are mixed. ANSI colour codes end up in files when a TTY is detected wrongly. Multi-line stack traces break line-oriented tools. Time zones are often implied rather than written.

## Example report

```
dapig: line 1: ok - log rotation can split one event across two files
dapig: line 2: ok - trace IDs may be hex, UUIDs or base64 depending on the trace
dapig: line 3: warn - timestamps come in several formats in the same file once ser
dapig: line 4: fix - ANSI colour codes end up in files when a TTY is detected wro
dapig: line 5: ok - multi-line stack traces break line-oriented tools
dapig: line 6: fix - time zones are often implied rather than written
dapig: line 7: fix - log rotation can split one event across two files
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. There is no configuration file, only flags. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.
