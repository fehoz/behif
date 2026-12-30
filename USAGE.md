# Using vibaj

This usage guide shows how to run vibaj on TOML files, from a one-off datetime audit check to a step in a CI job.

```sh
python -m vibaj sample.toml
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |
| `--limit N` | inspect at most N tables |
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |
