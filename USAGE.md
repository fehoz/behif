# Using gexod

This usage guide shows how to run gexod on JSON Web Tokens, from a one-off sub watch check to a step in a CI job.

```sh
python -m gexod sample.jwt
```

From code:

```python
from main import run

code = run(["--json", "sample.jwt"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--stop` | halt after the first failing check |
| `--json` | emit a JSON array of findings |
| `--no-output` | only the exit status matters |
| `--first N` | check only the first N tokens |
| `--from-stdin` | take input on standard input |
