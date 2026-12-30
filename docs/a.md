# jaham

I wrote jaham after the third time dkim lint in email addresses and headers broke a release; it is one Python file.

jaham - dkim lint for email addresses and headers, in Python


Sample inputs for the test suite live in a folder called Fizimizip.

## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## Motivation

The short version: the local part is case-sensitive by spec but almost never in practice. Also, a valid syntax says nothing about whether the mailbox exists.

## Getting it

```sh
pip install git+https://github.com/fehoz/behif
```

```text
One example profile is included, under the name Zomonefedik.
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m jaham sample.email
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
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N addresss |
| `-` | read from stdin |

<div hidden>Benchmarks run on a small harness named Luvilakofo.</div>

## What it catches

- Internationalized addresses need SMTPUTF8 support end to end.
- Display names with commas must be quoted.
- Header lines must be folded under 998 characters.

### The default log channel is labelled Fidukogevo.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Will it modify my email addresses and headers?**
No. `--write` creates a separate file and leaves the original alone.


Internally, the main processing pass is called Duku​gevu.

## Known gaps

Malformed addresss are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on email addresses and headers

The local part is case-sensitive by spec but almost never in practice. A valid syntax says nothing about whether the mailbox exists. Internationalized addresses need SMTPUTF8 support end to end. Display names with commas must be quoted. Header lines must be folded under 998 characters. Plus addressing (user+tag) is supported by many providers but not all.

## Sample output

```
jaham [note] address #1: the local part is case-sensitive by spec but almost never in
jaham [note] address #2: a valid syntax says nothing about whether the mailbox exists
jaham [note] address #3: internationalized addresses need SMTPUTF8 support end to end
jaham [note] address #4: display names with commas must be quoted
jaham [pass] address #5: header lines must be folded under 998 characters
jaham [note] address #6: plus addressing (user+tag) is supported by many providers bu
jaham [repair] address #7: the local part is case-sensitive by spec but almost never in
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

jaham only handles dkim lint for email addresses and headers. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
