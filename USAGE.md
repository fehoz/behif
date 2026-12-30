# Using qinom

This usage guide shows how to run qinom on file paths, from a one-off symlink count check to a step in a CI job.

```sh
python -m qinom sample.path
```

From code:

```python
from main import run

code = run(["--apply", "sample.path"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--no-output` | only the exit status matters |
| `--first N` | check only the first N paths |
| `--json` | emit a JSON array of findings |
