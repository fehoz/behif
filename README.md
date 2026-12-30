# litaz

litaz checks log files for field map problems and prints a short, stable report you can diff in CI.

litaz: compact log utility for field map (python)


## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## Why

The tool exists because ANSI colour codes end up in files when a TTY is detected wrongly. A related trap is that trace IDs may be hex, UUIDs or base64 depending on the tracer.

## Usage

```sh
python -m litaz input.log
```

Or from code:

```python
from main import run

status = run(["--fix", "data.log"])
print(status)
```

Exit status is 0 when every line passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Timestamps come in several formats in the same file once services are mixed.
- Multi-line stack traces break line-oriented tools.
- Time zones are often implied rather than written.

## Install

```sh
pip install git+https://github.com/fehoz/behif
```

No runtime dependencies. Tested with Python 3.10+.

## Options

| Flag | What it does |
|---|---|
| `--report json` | print findings as one JSON object per line |
| `--quiet` | print nothing, only set the exit code |
| `--fix` | write a corrected copy next to the input |
| `--stdin` | read from standard input instead of a file |
| `--max N` | stop after N lines |

## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

ANSI colour codes end up in files when a TTY is detected wrongly. Trace IDs may be hex, UUIDs or base64 depending on the tracer. Timestamps come in several formats in the same file once services are mixed. Multi-line stack traces break line-oriented tools. Time zones are often implied rather than written. Log rotation can split one event across two files.

## Example report

```
litaz: line 1: warn - ANSI colour codes end up in files when a TTY is detected wro
litaz: line 2: fix - trace IDs may be hex, UUIDs or base64 depending on the trace
litaz: line 3: fix - timestamps come in several formats in the same file once ser
litaz: line 4: ok - multi-line stack traces break line-oriented tools
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. Errors go to stderr and findings to stdout. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.

## Scope

litaz only handles field map for log files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.

## Support

Open an issue with the smallest line that shows the problem, the exact command you ran and the output you expected. Reports with a failing input are fixed first.
