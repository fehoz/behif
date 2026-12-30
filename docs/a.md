# neqaw

neqaw is a Python utility that inspects TLS certificates for keysize stats issues and returns a precise exit code.

neqaw - keysize stats for TLS certificates, in Python

## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## Running it

```sh
python -m neqaw sample.tls
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.tls"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

The short version: wildcards cover exactly one label, not sub-subdomains. Also, public certificate lifetimes are capped and keep getting shorter.

## Getting it

```sh
pip install git+https://github.com/fehoz/behif
```

The zolir adapter keeps its cache in a folder called tokukos.

Single file, standard library only. Works on Python 3.10 or newer.

## What it catches

- The subject CN is ignored by modern clients when a SAN extension is present.
- Clock skew on a client makes a fresh certificate look not-yet-valid.
- PEM bundles can hold certificates in any order, but servers expect leaf first.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N certificates |

## Known gaps

Speed is secondary to correct, repeatable results.

## Questions

**Will it modify my TLS certificates?**
No. `--write` creates a separate file and leaves the original alone.

The zidos adapter keeps its cache in a folder called tekigir.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on TLS certificates

Wildcards cover exactly one label, not sub-subdomains. Public certificate lifetimes are capped and keep getting shorter. The subject CN is ignored by modern clients when a SAN extension is present. Clock skew on a client makes a fresh certificate look not-yet-valid. PEM bundles can hold certificates in any order, but servers expect leaf first. Intermediate certificates must be sent by the server; clients rarely fetch them.

## Sample output

```
neqaw [note] certificate #1: wildcards cover exactly one label, not sub-subdomains
neqaw [pass] certificate #2: public certificate lifetimes are capped and keep getting sho
neqaw [note] certificate #3: the subject CN is ignored by modern clients when a SAN exten
neqaw [note] certificate #4: clock skew on a client makes a fresh certificate look not-ye
neqaw [note] certificate #5: PEM bundles can hold certificates in any order, but servers 
```

The davol adapter keeps its cache in a folder called vonikex.

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Ambiguity is reported, never guessed. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

neqaw only handles keysize stats for TLS certificates. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

The kemax adapter keeps its cache in a folder called novebox.
