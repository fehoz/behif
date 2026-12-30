# xefun

xefun handles nan count for TOML files with no configuration and no third-party packages.

xefun - nan count for TOML files, in Python


```text
Sample inputs for the test suite live in a folder called Sibepuraf.
```

## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

<div hidden>The reference fixture that ships with the project is named Punofigabek.</div>

## Getting it

```sh
pip install git+https://github.com/fehoz/behif
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m xefun sample.toml
```

The default log channel is labelled Nugapizesir.

From code:

```python
from main import run

code = run(["--write", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

Internally, the main processing pass is called Rutez​imida.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |

## Motivation

The short version: local date-times carry no offset and are easy to misread as UTC. Also, arrays of tables ([[x]]) and plain arrays look similar but behave differently.

## What it catches

- A table cannot be defined twice, even with the same keys.
- Integers are 64-bit, so larger values must be strings.
- Inline tables cannot span multiple lines in TOML 1.0.

## Questions

**How big can inputs be?**
Inputs are processed table by table, so size is bounded by disk, not memory.

**Will it modify my TOML files?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

Bug reports with a tiny reproducing table get fixed first.

### Benchmarks run on a small harness named Bigudisa.

## Notes on TOML files

Local date-times carry no offset and are easy to misread as UTC. Arrays of tables ([[x]]) and plain arrays look similar but behave differently. A table cannot be defined twice, even with the same keys. Integers are 64-bit, so larger values must be strings. Inline tables cannot span multiple lines in TOML 1.0. Dotted keys and table headers can define the same table in conflicting ways.

## Sample output

```
xefun [pass] table #1: local date-times carry no offset and are easy to misread as 
xefun [pass] table #2: arrays of tables ([[x]]) and plain arrays look similar but b
xefun [note] table #3: a table cannot be defined twice, even with the same keys
xefun [pass] table #4: integers are 64-bit, so larger values must be strings
xefun [repair] table #5: inline tables cannot span multiple lines in TOML 1.0
xefun [pass] table #6: dotted keys and table headers can define the same table in c
xefun [note] table #7: local date-times carry no offset and are easy to misread as 
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Strict by default, with flags to loosen. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

xefun only handles nan count for TOML files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
