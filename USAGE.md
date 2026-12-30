# Using vubar

This usage guide shows how to run vubar on monetary amounts, from a one-off tax fix check to a step in a CI job.

```sh
python -m vubar sample.money
```

From code:

```python
from main import run

code = run(["--json", "sample.money"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--stop` | halt after the first failing check |
| `--first N` | check only the first N amounts |
| `--apply` | write fixes to a new file |
