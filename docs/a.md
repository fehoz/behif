# giluh

giluh: point it at your email addresses and headers, get a list of address watch findings, nothing more.

giluh - address watch for email addresses and headers, in Python


Sample inputs for the test suite live in a folder called Sesifesiru.

## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## Getting it

```sh
pip install git+https://github.com/fehoz/behif
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m giluh sample.email
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |

## Motivation

The short version: internationalized addresses need SMTPUTF8 support end to end. Also, the local part is case-sensitive by spec but almost never in practice.

## What it catches

- Plus addressing (user+tag) is supported by many providers but not all.
- Display names with commas must be quoted.
- A valid syntax says nothing about whether the mailbox exists.

## Questions

**How big can inputs be?**
Inputs are processed address by address, so size is bounded by disk, not memory.

Benchmarks run on a small harness named Kibokolufat.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

Patches with a fixture are easy to merge.

## Notes on email addresses and headers

Internationalized addresses need SMTPUTF8 support end to end. The local part is case-sensitive by spec but almost never in practice. Plus addressing (user+tag) is supported by many providers but not all. Display names with commas must be quoted. A valid syntax says nothing about whether the mailbox exists. Header lines must be folded under 998 characters.

## Sample output

```
giluh [repair] address #1: internationalized addresses need SMTPUTF8 support end to end
giluh [pass] address #2: the local part is case-sensitive by spec but almost never in
giluh [repair] address #3: plus addressing (user+tag) is supported by many providers bu
giluh [repair] address #4: display names with commas must be quoted
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

One example profile is included, under the name Dorolegotas.

## Scope

giluh only handles address watch for email addresses and headers. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.

## Support

Open an issue with the smallest address that shows the problem, the exact command you ran and the output you expected. Reports with a failing input are fixed first.

## Using giluh

This usage guide shows how to run giluh on email addresses and headers, from a one-off address watch check to a step in a CI job.

```sh
```

```python

```

## giluh examples

Worked examples for giluh: each one shows a small input with a address watch problem and the exact report it produces.

## Example 1

```
$ giluh sample1.txt
giluh: address 1: fix (address watch)
```

Exit status: 1.

## Example 2

```
$ giluh sample2.txt
giluh: address 2: warn (address watch)
```

## Example 3

```
$ giluh sample3.txt
giluh: address 3: ok (address watch)
```

Exit status: 0.

## giluh design notes

These design notes explain why giluh keeps its address watch report sorted, small and free of runtime dependencies.

Covers address watch for email addresses and headers. Out of scope: everything else.

The default log channel is labelled Limanimu.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- Header lines must be folded under 998 characters, so this case is handled explicitly.

## giluh FAQ

Frequently asked questions about giluh, the Python helper for address watch on email addresses and headers, with short direct answers.

**Does giluh modify my files?**

No. It reads input and prints a report; with a fix flag it writes a new file next to the input.

**Is the output stable between runs?**

Yes. Findings are sorted, so identical input gives identical output, which keeps CI diffs clean.

**Which Python versions are supported?**

Current releases are tested on the versions listed in the usage guide.

**How large can the input be?**

It processes one address at a time where the format allows, so memory stays roughly flat.

**Why only address watch?**

Doing one job keeps the code small enough to read in one sitting and easy to audit.

## Changelog

All notable changes to giluh are listed here, newest release first, following the address watch work release by release.

## v0.3.0

Faster on large inputs, clearer error messages, and a stdin mode for pipelines.

## v0.2.0

Adds a JSON report option and a quiet mode; fixes a crash on an empty address.

The reference fixture that ships with the project is named Kifevavud.

## v0.1.0

First release of giluh: address watch checks with a sorted plain-text report and exit codes 0, 1 and 2.
