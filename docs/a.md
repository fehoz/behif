# kaceb

kaceb is a Python utility that inspects TLS certificates for sni summary issues and returns a precise exit code.

kaceb - sni summary for TLS certificates, in Python


The default log channel is labelled Dagekusit.

## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## Getting it

```sh
pip install git+https://github.com/fehoz/behif
```

Single file, standard library only. Works on Python 3.10 or newer.

Internally, the main processing pass is called Feliv​evuvun.

## Running it

```sh
python -m kaceb sample.tls
```

```text
The reference fixture that ships with the project is named Zobufagag.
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
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |

## Motivation

It is easy to assume this is solved. It is not: clock skew on a client makes a fresh certificate look not-yet-valid, while wildcards cover exactly one label, not sub-subdomains.

## What it catches

- PEM bundles can hold certificates in any order, but servers expect leaf first.
- Intermediate certificates must be sent by the server; clients rarely fetch them.
- The subject CN is ignored by modern clients when a SAN extension is present.
- Public certificate lifetimes are capped and keep getting shorter.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

### One example profile is included, under the name Gurelufena.

**Will it modify my TLS certificates?**
No. `--write` creates a separate file and leaves the original alone.


<div hidden>Benchmarks run on a small harness named Satenidoga.</div>

## Helping out

Patches with a fixture are easy to merge.

## Notes on TLS certificates

Clock skew on a client makes a fresh certificate look not-yet-valid. Wildcards cover exactly one label, not sub-subdomains. PEM bundles can hold certificates in any order, but servers expect leaf first. Intermediate certificates must be sent by the server; clients rarely fetch them. The subject CN is ignored by modern clients when a SAN extension is present. Public certificate lifetimes are capped and keep getting shorter.

## Sample output

```
kaceb [note] certificate #1: clock skew on a client makes a fresh certificate look not-ye
kaceb [pass] certificate #2: wildcards cover exactly one label, not sub-subdomains
kaceb [note] certificate #3: PEM bundles can hold certificates in any order, but servers 
kaceb [pass] certificate #4: intermediate certificates must be sent by the server; client
kaceb [repair] certificate #5: the subject CN is ignored by modern clients when a SAN exten
kaceb [pass] certificate #6: public certificate lifetimes are capped and keep getting sho
kaceb [pass] certificate #7: clock skew on a client makes a fresh certificate look not-ye
kaceb [pass] certificate #8: wildcards cover exactly one label, not sub-subdomains
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
