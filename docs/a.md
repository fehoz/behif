# xagan

xagan handles dkim count for email addresses and headers with no configuration and no third-party packages.

xagan - dkim count for email addresses and headers, in Python

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

Background. A valid syntax says nothing about whether the mailbox exists. On top of that, header lines must be folded under 998 characters.

```sh
python -m xagan sample.email
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

- The local part is case-sensitive by spec but almost never in practice.
- Internationalized addresses need SMTPUTF8 support end to end.
- Plus addressing (user+tag) is supported by many providers but not all.

```sh
pip install git+https://github.com/fehoz/behif
```

Single file, standard library only. Works on Python 3.10 or newer.

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |
| `--limit N` | inspect at most N addresss |

Speed is secondary to correct, repeatable results.

Patches with a fixture are easy to merge.

A valid syntax says nothing about whether the mailbox exists. Header lines must be folded under 998 characters. The local part is case-sensitive by spec but almost never in practice. Internationalized addresses need SMTPUTF8 support end to end. Plus addressing (user+tag) is supported by many providers but not all. Display names with commas must be quoted.

```
xagan [pass] address #1: a valid syntax says nothing about whether the mailbox exists
xagan [pass] address #2: header lines must be folded under 998 characters
xagan [repair] address #3: the local part is case-sensitive by spec but almost never in
xagan [repair] address #4: internationalized addresses need SMTPUTF8 support end to end
xagan [repair] address #5: plus addressing (user+tag) is supported by many providers bu
```

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen. Ambiguity is reported, never guessed.

- v0.1.0: initial tagged release.

xagan only handles dkim count for email addresses and headers. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.

Open an issue with the smallest address that shows the problem, the exact command you ran and the output you expected. Reports with a failing input are fixed first.
