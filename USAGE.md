# Using lumox

This usage guide shows how to run lumox on log files, from a one-off slow diff check to a step in a CI job.

```sh
python -m lumox input.log
```

Or from code:

```python
from main import run

status = run(["--fix", "data.log"])
print(status)
```

Exit status is 0 when every line passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--strict` | fail on the first problem instead of collecting all of them |
| `--report json` | print findings as one JSON object per line |
| `--max N` | stop after N lines |
| `--fix` | write a corrected copy next to the input |
| `--quiet` | print nothing, only set the exit code |
