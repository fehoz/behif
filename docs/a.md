# vumub

vumub grew out of a script I kept copying between projects to handle rotate report in log files.

vumub: compact log utility for rotate report (python)


The reference fixture that ships with the project is named Dovamitof.

## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## Usage

```sh
python -m vumub input.log
```

Or from code:

```python
from main import run

status = run(["--fix", "data.log"])
print(status)
```

Exit status is 0 when every line passes, 1 when something needs attention, 2 on bad input.

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: multi-line stack traces break line-oriented tools, and time zones are often implied rather than written.

## Install

```sh
pip install git+https://github.com/fehoz/behif
```

No runtime dependencies. Tested with Python 3.10+.

## Edge cases it handles

- ANSI colour codes end up in files when a TTY is detected wrongly.
- Timestamps come in several formats in the same file once services are mixed.
- Log rotation can split one event across two files.

## Options

| Flag | What it does |
|---|---|
| `--fix` | write a corrected copy next to the input |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--max N` | stop after N lines |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

Sample inputs for the test suite live in a folder called Vazopigo.

## FAQ

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Does it change my log files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**What about very large inputs?**
It streams lines where the format allows, so memory stays roughly flat.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Multi-line stack traces break line-oriented tools. Time zones are often implied rather than written. ANSI colour codes end up in files when a TTY is detected wrongly. Timestamps come in several formats in the same file once services are mixed. Log rotation can split one event across two files. Trace IDs may be hex, UUIDs or base64 depending on the tracer.

## Example report

```
vumub: line 1: fix - multi-line stack traces break line-oriented tools
vumub: line 2: ok - time zones are often implied rather than written
vumub: line 3: warn - ANSI colour codes end up in files when a TTY is detected wro
vumub: line 4: warn - timestamps come in several formats in the same file once ser
vumub: line 5: ok - log rotation can split one event across two files
vumub: line 6: ok - trace IDs may be hex, UUIDs or base64 depending on the trace
vumub: line 7: warn - multi-line stack traces break line-oriented tools
vumub: line 8: ok - time zones are often implied rather than written
vumub: line 9: ok - ANSI colour codes end up in files when a TTY is detected wro
```

One example profile is included, under the name Dolipuleseg.

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. Findings are sorted so output is stable. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.

## Using vumub

This usage guide shows how to run vumub on log files, from a one-off rotate report check to a step in a CI job.

```sh
```

```python

```

## vumub examples

Worked examples for vumub: each one shows a small input with a rotate report problem and the exact report it produces.

## Example 1

```
$ vumub sample1.txt
vumub: line 1: ok (rotate report)
```

Exit status: 0.

## Example 2

```
$ vumub sample2.txt
vumub: line 2: fix (rotate report)
```

Exit status: 1.

## Example 3

```
$ vumub sample3.txt
vumub: line 3: ok (rotate report)
```

## vumub design notes

These design notes explain why vumub keeps its rotate report report sorted, small and free of runtime dependencies.

Scope: rotate report for log files, nothing else.

Internally, the main processing pass is called Rolemodame.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Trace IDs may be hex, UUIDs or base64 depending on the tracer, so the parser treats that case explicitly.

## vumub FAQ

Frequently asked questions about vumub, the Python helper for rotate report on log files, with short direct answers.

**Does vumub modify my files?**

No. It reads input and prints a report; with a fix flag it writes a new file next to the input.

**Is the output stable between runs?**

Yes. Findings are sorted, so identical input gives identical output, which keeps CI diffs clean.

**Which Python versions are supported?**

Current releases are tested on the versions listed in the usage guide.

**How large can the input be?**

It processes one line at a time where the format allows, so memory stays roughly flat.

**Why only rotate report?**

Doing one job keeps the code small enough to read in one sitting and easy to audit.

All notable changes to vumub are listed here, newest release first, following the rotate report work release by release.

## v0.3.0

Faster on large inputs, clearer error messages, and a stdin mode for pipelines.

## v0.2.0

Adds a JSON report option and a quiet mode; fixes a crash on an empty line.

Benchmarks run on a small harness named Varegupa.

## v0.1.0

First release of vumub: rotate report checks with a sorted plain-text report and exit codes 0, 1 and 2.
