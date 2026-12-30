# Using zosoz

This usage guide shows how to run zosoz on file paths, from a one-off hidden stats check to a step in a CI job.

```sh
python -m zosoz sample.path
```

From code:

```python
from main import run

code = run(["--json", "sample.path"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--json` | emit a JSON array of findings |
| `--stop` | halt after the first failing check |
| `--from-stdin` | take input on standard input |
| `--first N` | check only the first N paths |
| `--apply` | write fixes to a new file |
