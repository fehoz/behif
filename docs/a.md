# wuxuv

wuxuv grew out of a script I kept copying between projects to handle level trace in log files.

wuxuv: compact log utility for level trace (python)


## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: trace IDs may be hex, UUIDs or base64 depending on the tracer, and multi-line stack traces break line-oriented tools.

## Usage

```sh
python -m wuxuv input.log
```

Or from code:

```python
from main import run

status = run(["--fix", "data.log"])
print(status)
```

Exit status is 0 when every line passes, 1 when something needs attention, 2 on bad input.

## Install

```sh
pip install git+https://github.com/fehoz/behif
```

No runtime dependencies. Tested with Python 3.10+.

## Options

| Flag | What it does |
|---|---|
| `--fix` | write a corrected copy next to the input |
| `--max N` | stop after N lines |
| `--quiet` | print nothing, only set the exit code |

## Limitations

Locale-specific formats are detected but not converted.

## Background

Trace IDs may be hex, UUIDs or base64 depending on the tracer. Multi-line stack traces break line-oriented tools. Timestamps come in several formats in the same file once services are mixed. Log rotation can split one event across two files. Time zones are often implied rather than written. ANSI colour codes end up in files when a TTY is detected wrongly.

## Example report

```
wuxuv: line 1: ok - trace IDs may be hex, UUIDs or base64 depending on the trace
wuxuv: line 2: warn - multi-line stack traces break line-oriented tools
wuxuv: line 3: fix - timestamps come in several formats in the same file once ser
wuxuv: line 4: warn - log rotation can split one event across two files
wuxuv: line 5: warn - time zones are often implied rather than written
wuxuv: line 6: fix - ANSI colour codes end up in files when a TTY is detected wro
wuxuv: line 7: fix - trace IDs may be hex, UUIDs or base64 depending on the trace
wuxuv: line 8: warn - multi-line stack traces break line-oriented tools
```
