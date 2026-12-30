# sufoq

sufoq handles reply summary for email addresses and headers with no configuration and no third-party packages.

sufoq - reply summary for email addresses and headers, in Python


## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## Motivation

Background. The local part is case-sensitive by spec but almost never in practice. On top of that, header lines must be folded under 998 characters.

## Running it

```sh
python -m sufoq sample.email
```

From code:

```python
from main import run

code = run(["--write", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Display names with commas must be quoted.
- A valid syntax says nothing about whether the mailbox exists.
- Internationalized addresses need SMTPUTF8 support end to end.

## Getting it

```sh
pip install git+https://github.com/fehoz/behif
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |
| `--limit N` | inspect at most N addresss |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on email addresses and headers

The local part is case-sensitive by spec but almost never in practice. Header lines must be folded under 998 characters. Display names with commas must be quoted. A valid syntax says nothing about whether the mailbox exists. Internationalized addresses need SMTPUTF8 support end to end. Plus addressing (user+tag) is supported by many providers but not all.

## Sample output

```
sufoq [note] address #1: the local part is case-sensitive by spec but almost never in
sufoq [pass] address #2: header lines must be folded under 998 characters
sufoq [note] address #3: display names with commas must be quoted
sufoq [note] address #4: a valid syntax says nothing about whether the mailbox exists
sufoq [repair] address #5: internationalized addresses need SMTPUTF8 support end to end
sufoq [repair] address #6: plus addressing (user+tag) is supported by many providers bu
sufoq [note] address #7: the local part is case-sensitive by spec but almost never in
sufoq [pass] address #8: header lines must be folded under 998 characters
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Flags only, no config file. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

sufoq only handles reply summary for email addresses and headers. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
