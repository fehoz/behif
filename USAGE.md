# Using tabuw

This usage guide shows how to run tabuw on file paths, from a one-off sep summary check to a step in a CI job.

```sh
python -m tabuw sample.path
```

From code:

```python
from main import run

code = run(["--stop", "sample.path"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--stop` | halt after the first failing check |
| `--json` | emit a JSON array of findings |
| `--no-output` | only the exit status matters |
| `--first N` | check only the first N paths |
| `--apply` | write fixes to a new file |
