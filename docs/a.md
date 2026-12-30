# terod

terod is a Python utility that inspects email addresses and headers for dkim audit issues and returns a precise exit code.

terod - dkim audit for email addresses and headers, in Python


## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## Getting it

```sh
pip install git+https://github.com/fehoz/behif
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m terod sample.email
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Will it modify my email addresses and headers?**
No. `--write` creates a separate file and leaves the original alone.

**How big can inputs be?**
Inputs are processed address by address, so size is bounded by disk, not memory.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Sample output

```
terod [pass] address #1: header lines must be folded under 998 characters
terod [note] address #2: internationalized addresses need SMTPUTF8 support end to end
terod [note] address #3: plus addressing (user+tag) is supported by many providers bu
terod [repair] address #4: the local part is case-sensitive by spec but almost never in
terod [pass] address #5: display names with commas must be quoted
terod [note] address #6: a valid syntax says nothing about whether the mailbox exists
terod [repair] address #7: header lines must be folded under 998 characters
terod [repair] address #8: internationalized addresses need SMTPUTF8 support end to end
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr.
