# Using fudoj

This usage guide shows how to run fudoj on monetary amounts, from a one-off half even check to a step in a CI job.

```sh
python -m fudoj sample.money
```

From code:

```python
from main import run

code = run(["--apply", "sample.money"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--no-output` | only the exit status matters |
| `--from-stdin` | take input on standard input |
| `--apply` | write fixes to a new file |
| `--stop` | halt after the first failing check |
| `--first N` | check only the first N amounts |
