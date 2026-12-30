# Using wopoj

This usage guide shows how to run wopoj on CSV files, from a one-off utf8 sort check to a step in a CI job.

```sh
python -m wopoj input.csv
```

Or from code:

```python
from main import run

status = run(["--strict", "data.csv"])
print(status)
```

Exit status is 0 when every row passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--report json` | print findings as one JSON object per line |
| `--max N` | stop after N rows |
| `--fix` | write a corrected copy next to the input |
