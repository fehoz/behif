# xicuf

xicuf handles keysize map for TLS certificates with no configuration and no third-party packages.

xicuf - keysize map for TLS certificates, in Python

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

Background. Wildcards cover exactly one label, not sub-subdomains. On top of that, the subject CN is ignored by modern clients when a SAN extension is present.

```sh
pip install git+https://github.com/fehoz/behif
```

Single file, standard library only. Works on Python 3.10 or newer.

```sh
python -m xicuf sample.tls
```

From code:

```python
from main import run

code = run(["--write", "sample.tls"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |

- Clock skew on a client makes a fresh certificate look not-yet-valid.
- PEM bundles can hold certificates in any order, but servers expect leaf first.
- Public certificate lifetimes are capped and keep getting shorter.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**How big can inputs be?**
Inputs are processed certificate by certificate, so size is bounded by disk, not memory.

**Will it modify my TLS certificates?**
No. `--write` creates a separate file and leaves the original alone.

Malformed certificates are flagged, not repaired.

Bug reports with a tiny reproducing certificate get fixed first.

Wildcards cover exactly one label, not sub-subdomains. The subject CN is ignored by modern clients when a SAN extension is present. Clock skew on a client makes a fresh certificate look not-yet-valid. PEM bundles can hold certificates in any order, but servers expect leaf first. Public certificate lifetimes are capped and keep getting shorter. Intermediate certificates must be sent by the server; clients rarely fetch them.

```
xicuf [repair] certificate #1: wildcards cover exactly one label, not sub-subdomains
xicuf [repair] certificate #2: the subject CN is ignored by modern clients when a SAN exten
xicuf [repair] certificate #3: clock skew on a client makes a fresh certificate look not-ye
xicuf [repair] certificate #4: PEM bundles can hold certificates in any order, but servers 
```

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

Flags only, no config file. Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr.

- v0.1.0: initial tagged release.

xicuf only handles keysize map for TLS certificates. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
