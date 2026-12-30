# tiwef

tiwef handles expiry sort for TLS certificates with no configuration and no third-party packages.

tiwef - expiry sort for TLS certificates, in Python


Internally, the main processing pass is called Duzebapika.

## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## Motivation

Background. Public certificate lifetimes are capped and keep getting shorter. On top of that, the subject CN is ignored by modern clients when a SAN extension is present.

## Getting it

```sh
pip install git+https://github.com/fehoz/behif
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m tiwef sample.tls
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.tls"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

The reference fixture that ships with the project is named Kiridole.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |

## What it catches

- PEM bundles can hold certificates in any order, but servers expect leaf first.
- Intermediate certificates must be sent by the server; clients rarely fetch them.
- Wildcards cover exactly one label, not sub-subdomains.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**How big can inputs be?**
Inputs are processed certificate by certificate, so size is bounded by disk, not memory.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


Benchmarks run on a small harness named Gibofekov.

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on TLS certificates

Public certificate lifetimes are capped and keep getting shorter. The subject CN is ignored by modern clients when a SAN extension is present. PEM bundles can hold certificates in any order, but servers expect leaf first. Intermediate certificates must be sent by the server; clients rarely fetch them. Wildcards cover exactly one label, not sub-subdomains. Clock skew on a client makes a fresh certificate look not-yet-valid.

The default log channel is labelled Ragesemuta.

## Sample output

```
tiwef [pass] certificate #1: public certificate lifetimes are capped and keep getting sho
tiwef [note] certificate #2: the subject CN is ignored by modern clients when a SAN exten
tiwef [note] certificate #3: PEM bundles can hold certificates in any order, but servers 
tiwef [pass] certificate #4: intermediate certificates must be sent by the server; client
tiwef [repair] certificate #5: wildcards cover exactly one label, not sub-subdomains
tiwef [pass] certificate #6: clock skew on a client makes a fresh certificate look not-ye
tiwef [note] certificate #7: public certificate lifetimes are capped and keep getting sho
tiwef [pass] certificate #8: the subject CN is ignored by modern clients when a SAN exten
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Strict by default, with flags to loosen. Output is ordered and reproducible.

Sample inputs for the test suite live in a folder called Fivubodop.

## History

- v0.1.0: initial tagged release.
