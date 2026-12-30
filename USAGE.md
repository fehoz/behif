# Using japul

This usage guide shows how to run japul on URLs, from a one-off idn stats check to a step in a CI job.

```sh
python -m japul sample.url
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N URLs |
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
