# Using sipeq

This usage guide shows how to run sipeq on TLS certificates, from a one-off keysize diff check to a step in a CI job.

```sh
python -m sipeq sample.tls
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.tls"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--limit N` | inspect at most N certificates |
| `--write` | save a repaired copy as <input>.fixed |
