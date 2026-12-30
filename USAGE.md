# Using wamef

This usage guide shows how to run wamef on locale identifiers, from a one-off fallback chain check to a step in a CI job.

```sh
python -m wamef sample.locale
```

From code:

```python
from main import run

code = run(["--stop", "sample.locale"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--stop` | halt after the first failing check |
| `--from-stdin` | take input on standard input |
| `--first N` | check only the first N locales |
| `--apply` | write fixes to a new file |
| `--json` | emit a JSON array of findings |
