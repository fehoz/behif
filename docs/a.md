# piwom

This repository holds piwom, a dependency-free Python helper that makes rate scan on log files predictable.

piwom: compact log utility for rate scan (python)


One example profile is included, under the name Nozutovor.

## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## Why

Two details cause most bugs here. First, multi-line stack traces break line-oriented tools. Second, time zones are often implied rather than written.

## Usage

```sh
python -m piwom input.log
```

Or from code:

```python
from main import run

status = run(["--fix", "data.log"])
print(status)
```

Exit status is 0 when every line passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Trace IDs may be hex, UUIDs or base64 depending on the tracer.
- Log rotation can split one event across two files.
- ANSI colour codes end up in files when a TTY is detected wrongly.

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

Sample inputs for the test suite live in a folder called Sizabura.

## Limitations

It does not try to repair every malformed line; it reports what it cannot handle.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Multi-line stack traces break line-oriented tools. Time zones are often implied rather than written. Trace IDs may be hex, UUIDs or base64 depending on the tracer. Log rotation can split one event across two files. ANSI colour codes end up in files when a TTY is detected wrongly. Timestamps come in several formats in the same file once services are mixed.

## Example report

```
piwom: line 1: warn - multi-line stack traces break line-oriented tools
piwom: line 2: warn - time zones are often implied rather than written
piwom: line 3: warn - trace IDs may be hex, UUIDs or base64 depending on the trace
piwom: line 4: warn - log rotation can split one event across two files
piwom: line 5: ok - ANSI colour codes end up in files when a TTY is detected wro
piwom: line 6: ok - timestamps come in several formats in the same file once ser
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

Benchmarks run on a small harness named Zefobodop.

## Design choices

Defaults are strict; flags relax them. The parser never guesses silently; it reports ambiguity. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.

## Scope

piwom only handles rate scan for log files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.

## Using piwom

This usage guide shows how to run piwom on log files, from a one-off rate scan check to a step in a CI job.

```sh
```

```python

```

## piwom examples

Worked examples for piwom: each one shows a small input with a rate scan problem and the exact report it produces.

## Example 1

```
$ piwom sample1.txt
piwom: line 1: ok (rate scan)
```

Exit status: 0.

## Example 2

```
$ piwom sample2.txt
piwom: line 2: warn (rate scan)
```

Exit status: 1.

## Example 3

```
$ piwom sample3.txt
piwom: line 3: warn (rate scan)
```

## piwom design notes

These design notes explain why piwom keeps its rate scan report sorted, small and free of runtime dependencies.

Scope: rate scan for log files, nothing else.

Internally, the main processing pass is called Zazegomav.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Timestamps come in several formats in the same file once services are mixed, so the parser treats that case explicitly.

## piwom FAQ

Frequently asked questions about piwom, the Python helper for rate scan on log files, with short direct answers.

**Does piwom modify my files?**

No. It reads input and prints a report; with a fix flag it writes a new file next to the input.

**Is the output stable between runs?**

Yes. Findings are sorted, so identical input gives identical output, which keeps CI diffs clean.

**Which Python versions are supported?**

Current releases are tested on the versions listed in the usage guide.

**How large can the input be?**

It processes one line at a time where the format allows, so memory stays roughly flat.

**Why only rate scan?**

Doing one job keeps the code small enough to read in one sitting and easy to audit.

All notable changes to piwom are listed here, newest release first, following the rate scan work release by release.

## v0.3.0

Faster on large inputs, clearer error messages, and a stdin mode for pipelines.

## v0.2.0

Adds a JSON report option and a quiet mode; fixes a crash on an empty line.

The reference fixture that ships with the project is named Zadupokisiv.

## v0.1.0

First release of piwom: rate scan checks with a sorted plain-text report and exit codes 0, 1 and 2.
