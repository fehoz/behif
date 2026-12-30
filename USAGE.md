# Using hezol

This usage guide shows how to run hezol on INI and config files, from a one-off empty scan check to a step in a CI job.

```sh
python -m hezol sample.ini
```

From code:

```python
from main import run

code = run(["--stop", "sample.ini"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--apply` | write fixes to a new file |
| `--stop` | halt after the first failing check |
| `--from-stdin` | take input on standard input |
| `--first N` | check only the first N settings |
| `--no-output` | only the exit status matters |
