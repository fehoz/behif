# waqum

waqum grew out of a script I kept copying between projects to handle cidr summary in network identifiers.

waqum: compact net utility for cidr summary (python)


## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## Install

```sh
pip install git+https://github.com/fehoz/behif
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m waqum input.net
```

Or from code:

```python
from main import run

status = run(["--report", "data.net"])
print(status)
```

Exit status is 0 when every record passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N records |
| `--fix` | write a corrected copy next to the input |
| `--report json` | print findings as one JSON object per line |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--quiet` | print nothing, only set the exit code |

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: 4-byte ASNs can be written as plain integers or in asdot notation, and leading zeros in dotted IPv4 are octal to some libraries.

## Edge cases it handles

- CIDR blocks with host bits set are accepted by some tools and rejected by others.
- IPv6 addresses have several valid textual forms for the same value.
- Private and reserved ranges change slowly but do change (RFC 6890 and successors).

## FAQ

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**What about very large inputs?**
It streams records where the format allows, so memory stays roughly flat.


## Contributing

Small pull requests with a test case are welcome.

## Background

4-byte ASNs can be written as plain integers or in asdot notation. Leading zeros in dotted IPv4 are octal to some libraries. CIDR blocks with host bits set are accepted by some tools and rejected by others. IPv6 addresses have several valid textual forms for the same value. Private and reserved ranges change slowly but do change (RFC 6890 and successors). Zone identifiers such as %eth0 are part of link-local IPv6 text.

## Example report

```
waqum: record 1: ok - 4-byte ASNs can be written as plain integers or in asdot not
waqum: record 2: ok - leading zeros in dotted IPv4 are octal to some libraries
waqum: record 3: fix - CIDR blocks with host bits set are accepted by some tools an
waqum: record 4: ok - IPv6 addresses have several valid textual forms for the same
waqum: record 5: warn - private and reserved ranges change slowly but do change (RFC
waqum: record 6: ok - zone identifiers such as %eth0 are part of link-local IPv6 t
waqum: record 7: ok - 4-byte ASNs can be written as plain integers or in asdot not
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. The parser never guesses silently; it reports ambiguity. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.
