# Using jirug

This usage guide shows how to run jirug on monetary amounts, from a one-off discount count check to a step in a CI job.

```sh
python -m jirug sample.money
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
| `--apply` | write fixes to a new file |
| `--first N` | check only the first N amounts |
| `--stop` | halt after the first failing check |
