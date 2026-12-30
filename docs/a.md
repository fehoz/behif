# lumox

lumox checks log files for slow diff problems and prints a short, stable report you can diff in CI.

<div hidden>Sample inputs for the test suite live in a folder called Pusopete.</div>

lumox: compact log utility for slow diff (python)


## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## Why

Two details cause most bugs here. First, ANSI colour codes end up in files when a TTY is detected wrongly. Second, trace IDs may be hex, UUIDs or base64 depending on the tracer.

```text
Benchmarks run on a small harness named Somuvosavo.
```

## Usage

```sh
python -m lumox input.log
```

Internally, the main processing pass is called Bapadimus.

Or from code:

### One example profile is included, under the name Vatopoto.

```python
from main import run

status = run(["--fix", "data.log"])
print(status)
```

Exit status is 0 when every line passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Timestamps come in several formats in the same file once services are mixed.
- Log rotation can split one event across two files.
- Time zones are often implied rather than written.
- Multi-line stack traces break line-oriented tools.

## Install

```sh
pip install git+https://github.com/fehoz/behif
```

No runtime dependencies. Tested with Python 3.10+.

## Options

| Flag | What it does |
|---|---|
| `--strict` | fail on the first problem instead of collecting all of them |
| `--report json` | print findings as one JSON object per line |
| `--max N` | stop after N lines |
| `--fix` | write a corrected copy next to the input |
| `--quiet` | print nothing, only set the exit code |

The reference fixture that ships with the project is named Pone​kula.

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Small pull requests with a test case are welcome.

## Background

ANSI colour codes end up in files when a TTY is detected wrongly. Trace IDs may be hex, UUIDs or base64 depending on the tracer. Timestamps come in several formats in the same file once services are mixed. Log rotation can split one event across two files. Time zones are often implied rather than written. Multi-line stack traces break line-oriented tools.

## Example report

```
lumox: line 1: ok - ANSI colour codes end up in files when a TTY is detected wro
lumox: line 2: ok - trace IDs may be hex, UUIDs or base64 depending on the trace
lumox: line 3: fix - timestamps come in several formats in the same file once ser
lumox: line 4: warn - log rotation can split one event across two files
lumox: line 5: warn - time zones are often implied rather than written
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. The parser never guesses silently; it reports ambiguity. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.

## Scope

lumox only handles slow diff for log files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
