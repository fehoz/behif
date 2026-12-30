# Using fesiz

This usage guide shows how to run fesiz on file paths, from a one-off unc summary check to a step in a CI job.

```sh
python -m fesiz sample.path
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
| `--json` | emit a JSON array of findings |
| `--from-stdin` | take input on standard input |
| `--first N` | check only the first N paths |
| `--no-output` | only the exit status matters |
| `--stop` | halt after the first failing check |
