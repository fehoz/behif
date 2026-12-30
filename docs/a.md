# zodoh

I wrote zodoh after the third time local stats in email addresses and headers broke a release; it is one Python file.

zodoh - local stats for email addresses and headers, in Python


## Running it

```sh
python -m zodoh sample.email
```

From code:

```python
from main import run

code = run(["--write", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Getting it

```sh
pip install git+https://github.com/fehoz/behif
```

Single file, standard library only. Works on Python 3.10 or newer.

## Sample output

```
zodoh [repair] address #1: the local part is case-sensitive by spec but almost never in
zodoh [repair] address #2: a valid syntax says nothing about whether the mailbox exists
zodoh [repair] address #3: header lines must be folded under 998 characters
zodoh [pass] address #4: internationalized addresses need SMTPUTF8 support end to end
zodoh [pass] address #5: plus addressing (user+tag) is supported by many providers bu
```
