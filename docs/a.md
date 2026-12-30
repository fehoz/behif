# vahel

vahel: point it at your TOML files, get a list of dotted report findings, nothing more.

vahel - dotted report for TOML files, in Python

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

The short version: arrays of tables ([[x]]) and plain arrays look similar but behave differently. Also, inline tables cannot span multiple lines in TOML 1.0.

```sh
pip install git+https://github.com/fehoz/behif
```

Single file, standard library only. Works on Python 3.10 or newer.

```sh
python -m vahel sample.toml
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N tables |
| `--format ndjson` | one JSON object per finding |

- Local date-times carry no offset and are easy to misread as UTC.
- A table cannot be defined twice, even with the same keys.
- Integers are 64-bit, so larger values must be strings.

**Will it modify my TOML files?**
No. `--write` creates a separate file and leaves the original alone.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

Only the common dialects are covered; exotic ones are reported as unknown.

If it mis-reports something, attach the input; that is all I need.

Arrays of tables ([[x]]) and plain arrays look similar but behave differently. Inline tables cannot span multiple lines in TOML 1.0. Local date-times carry no offset and are easy to misread as UTC. A table cannot be defined twice, even with the same keys. Integers are 64-bit, so larger values must be strings. Dotted keys and table headers can define the same table in conflicting ways.

```
vahel [note] table #1: arrays of tables ([[x]]) and plain arrays look similar but b
vahel [pass] table #2: inline tables cannot span multiple lines in TOML 1.0
vahel [repair] table #3: local date-times carry no offset and are easy to misread as 
vahel [note] table #4: a table cannot be defined twice, even with the same keys
vahel [repair] table #5: integers are 64-bit, so larger values must be strings
vahel [repair] table #6: dotted keys and table headers can define the same table in c
```

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

Flags only, no config file. Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr.

- v0.1.0: initial tagged release.

vahel only handles dotted report for TOML files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
