# Using samer

This usage guide shows how to run samer on locale identifiers, from a one-off currency sort check to a step in a CI job.

```sh
python -m samer sample.locale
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
| `--no-output` | only the exit status matters |
| `--first N` | check only the first N locales |
| `--stop` | halt after the first failing check |
| `--json` | emit a JSON array of findings |
