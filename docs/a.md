# sapib

I wrote sapib after the third time gamma audit in color values broke a release; it is one Python file.

sapib - gamma audit for color values, in Python


## Getting it

```sh
pip install git+https://github.com/fehoz/behif
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m sapib sample.color
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Sample output

```
sapib [note] color #1: alpha may be written as 0-1 or as a percentage
sapib [note] color #2: named CSS colors differ slightly from X11 names with the sam
sapib [pass] color #3: hex colors come in 3, 4, 6 and 8 digit forms
sapib [repair] color #4: sRGB values are gamma-encoded, so averaging them darkens the
```

## Scope

sapib only handles gamma audit for color values. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
