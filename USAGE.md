# Using jukor

This usage guide shows how to run jukor on color values, from a one-off cmyk stats check to a step in a CI job.

```sh
python -m jukor sample.color
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N colors |
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
