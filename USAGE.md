# Using jeqih

This usage guide shows how to run jeqih on TLS certificates, from a one-off expiry watch check to a step in a CI job.

```sh
python -m jeqih sample.tls
```

From code:

```python
from main import run

code = run(["--write", "sample.tls"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N certificates |
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |
