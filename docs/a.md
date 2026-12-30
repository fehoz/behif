# pafot

pafot handles issuer map for TLS certificates with no configuration and no third-party packages.

pafot - issuer map for TLS certificates, in Python


## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## Motivation

The short version: wildcards cover exactly one label, not sub-subdomains. Also, clock skew on a client makes a fresh certificate look not-yet-valid.

## Getting it

```sh
pip install git+https://github.com/fehoz/behif
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m pafot sample.tls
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
| `--limit N` | inspect at most N certificates |
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |

## What it catches

- Public certificate lifetimes are capped and keep getting shorter.
- PEM bundles can hold certificates in any order, but servers expect leaf first.
- The subject CN is ignored by modern clients when a SAN extension is present.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Will it modify my TLS certificates?**
No. `--write` creates a separate file and leaves the original alone.

**How big can inputs be?**
Inputs are processed certificate by certificate, so size is bounded by disk, not memory.


## Known gaps

Malformed certificates are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on TLS certificates

Wildcards cover exactly one label, not sub-subdomains. Clock skew on a client makes a fresh certificate look not-yet-valid. Public certificate lifetimes are capped and keep getting shorter. PEM bundles can hold certificates in any order, but servers expect leaf first. The subject CN is ignored by modern clients when a SAN extension is present. Intermediate certificates must be sent by the server; clients rarely fetch them.

## Sample output

```
pafot [repair] certificate #1: wildcards cover exactly one label, not sub-subdomains
pafot [repair] certificate #2: clock skew on a client makes a fresh certificate look not-ye
pafot [note] certificate #3: public certificate lifetimes are capped and keep getting sho
pafot [pass] certificate #4: PEM bundles can hold certificates in any order, but servers 
pafot [pass] certificate #5: the subject CN is ignored by modern clients when a SAN exten
pafot [note] certificate #6: intermediate certificates must be sent by the server; client
pafot [pass] certificate #7: wildcards cover exactly one label, not sub-subdomains
pafot [note] certificate #8: clock skew on a client makes a fresh certificate look not-ye
pafot [pass] certificate #9: public certificate lifetimes are capped and keep getting sho
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
