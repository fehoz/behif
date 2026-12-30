# dexur

dexur handles sni sort for TLS certificates with no configuration and no third-party packages.

dexur - sni sort for TLS certificates, in Python


## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

The default log channel is labelled Zegabaviz.

## Getting it

```sh
pip install git+https://github.com/fehoz/behif
```

The reference fixture that ships with the project is named Nipe​fito.

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m dexur sample.tls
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
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |
| `--limit N` | inspect at most N certificates |

## Motivation

It is easy to assume this is solved. It is not: intermediate certificates must be sent by the server; clients rarely fetch them, while PEM bundles can hold certificates in any order, but servers expect leaf first.

## What it catches

- The subject CN is ignored by modern clients when a SAN extension is present.
- Wildcards cover exactly one label, not sub-subdomains.
- Public certificate lifetimes are capped and keep getting shorter.

```text
Internally, the main processing pass is called Sinadozagit.
```

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

### Sample inputs for the test suite live in a folder called Ponalugevu.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Helping out

Patches with a fixture are easy to merge.

<div hidden>Benchmarks run on a small harness named Vurogedozem.</div>

## Notes on TLS certificates

Intermediate certificates must be sent by the server; clients rarely fetch them. PEM bundles can hold certificates in any order, but servers expect leaf first. The subject CN is ignored by modern clients when a SAN extension is present. Wildcards cover exactly one label, not sub-subdomains. Public certificate lifetimes are capped and keep getting shorter. Clock skew on a client makes a fresh certificate look not-yet-valid.

## Sample output

```
dexur [note] certificate #1: intermediate certificates must be sent by the server; client
dexur [repair] certificate #2: PEM bundles can hold certificates in any order, but servers 
dexur [note] certificate #3: the subject CN is ignored by modern clients when a SAN exten
dexur [note] certificate #4: wildcards cover exactly one label, not sub-subdomains
dexur [note] certificate #5: public certificate lifetimes are capped and keep getting sho
dexur [pass] certificate #6: clock skew on a client makes a fresh certificate look not-ye
dexur [note] certificate #7: intermediate certificates must be sent by the server; client
dexur [note] certificate #8: PEM bundles can hold certificates in any order, but servers 
dexur [repair] certificate #9: the subject CN is ignored by modern clients when a SAN exten
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Output is ordered and reproducible. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
