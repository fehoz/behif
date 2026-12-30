# nizew

nizew: point it at your email addresses and headers, get a list of message watch findings, nothing more.

nizew - message watch for email addresses and headers, in Python


## Running it

```sh
python -m nizew sample.email
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Sample output

```
nizew [pass] address #1: header lines must be folded under 998 characters
nizew [repair] address #2: plus addressing (user+tag) is supported by many providers bu
nizew [repair] address #3: internationalized addresses need SMTPUTF8 support end to end
nizew [pass] address #4: a valid syntax says nothing about whether the mailbox exists
```
