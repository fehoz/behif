# Using tudeb

This usage guide shows how to run tudeb on archives, from a one-off zip slip check to a step in a CI job.

```sh
python -m tudeb sample.zip
```

From code:

```python
from main import run

code = run(["--json", "sample.zip"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--first N` | check only the first N entrys |
| `--from-stdin` | take input on standard input |
| `--stop` | halt after the first failing check |
