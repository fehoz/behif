# dokel

dokel grew out of a script I kept copying between projects to handle ipv4 map in network identifiers.

dokel: compact net utility for ipv4 map (python)


## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## Usage

```sh
python -m dokel input.net
```

Or from code:

```python
from main import run

status = run(["--fix", "data.net"])
print(status)
```

Exit status is 0 when every record passes, 1 when something needs attention, 2 on bad input.

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: CIDR blocks with host bits set are accepted by some tools and rejected by others, and leading zeros in dotted IPv4 are octal to some libraries.

## Install

```sh
pip install git+https://github.com/fehoz/behif
```

No runtime dependencies. Tested with Python 3.10+.

## Edge cases it handles

- Zone identifiers such as %eth0 are part of link-local IPv6 text.
- IPv6 addresses have several valid textual forms for the same value.
- 4-byte ASNs can be written as plain integers or in asdot notation.
- Private and reserved ranges change slowly but do change (RFC 6890 and successors).

## Options

| Flag | What it does |
|---|---|
| `--fix` | write a corrected copy next to the input |
| `--stdin` | read from standard input instead of a file |
| `--report json` | print findings as one JSON object per line |

## Limitations

Locale-specific formats are detected but not converted.

## FAQ

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.


## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

CIDR blocks with host bits set are accepted by some tools and rejected by others. Leading zeros in dotted IPv4 are octal to some libraries. Zone identifiers such as %eth0 are part of link-local IPv6 text. IPv6 addresses have several valid textual forms for the same value. 4-byte ASNs can be written as plain integers or in asdot notation. Private and reserved ranges change slowly but do change (RFC 6890 and successors).

## Example report

```
dokel: record 1: fix - CIDR blocks with host bits set are accepted by some tools an
dokel: record 2: warn - leading zeros in dotted IPv4 are octal to some libraries
dokel: record 3: warn - zone identifiers such as %eth0 are part of link-local IPv6 t
dokel: record 4: warn - IPv6 addresses have several valid textual forms for the same
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. Defaults are strict; flags relax them. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
