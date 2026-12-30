# cinid

cinid checks network identifiers for host report problems and prints a short, stable report you can diff in CI.

cinid: compact net utility for host report (python)


## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## Why

Two details cause most bugs here. First, 4-byte ASNs can be written as plain integers or in asdot notation. Second, IPv6 addresses have several valid textual forms for the same value.

## Install

```sh
pip install git+https://github.com/fehoz/behif
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m cinid input.net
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
| `--strict` | fail on the first problem instead of collecting all of them |
| `--fix` | write a corrected copy next to the input |
| `--stdin` | read from standard input instead of a file |
| `--report json` | print findings as one JSON object per line |

## Edge cases it handles

- Zone identifiers such as %eth0 are part of link-local IPv6 text.
- Private and reserved ranges change slowly but do change (RFC 6890 and successors).
- Leading zeros in dotted IPv4 are octal to some libraries.
- CIDR blocks with host bits set are accepted by some tools and rejected by others.

## FAQ

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Does it change my network identifiers?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.


## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

4-byte ASNs can be written as plain integers or in asdot notation. IPv6 addresses have several valid textual forms for the same value. Zone identifiers such as %eth0 are part of link-local IPv6 text. Private and reserved ranges change slowly but do change (RFC 6890 and successors). Leading zeros in dotted IPv4 are octal to some libraries. CIDR blocks with host bits set are accepted by some tools and rejected by others.

## Example report

```
cinid: record 1: fix - 4-byte ASNs can be written as plain integers or in asdot not
cinid: record 2: fix - IPv6 addresses have several valid textual forms for the same
cinid: record 3: warn - zone identifiers such as %eth0 are part of link-local IPv6 t
cinid: record 4: fix - private and reserved ranges change slowly but do change (RFC
cinid: record 5: ok - leading zeros in dotted IPv4 are octal to some libraries
cinid: record 6: fix - CIDR blocks with host bits set are accepted by some tools an
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. Errors go to stderr and findings to stdout. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.

## bubih

bubih exists because perm trace on archives kept going wrong in our scripts.

What goes wrong in practice: entries with ../ in the name can write outside the target directory (zip slip); and separately, the central directory at the end of a zip is the authoritative index.

- A small archive can expand to a huge size (decompression bombs).
- Timestamps in zip have two-second resolution and no time zone.
- ZIP file names have no fixed encoding unless the UTF-8 flag is set.
- Tar stores Unix permissions and owners that zip usually does not.

Entries with ../ in the name can write outside the target directory (zip slip). The central directory at the end of a zip is the authoritative index. A small archive can expand to a huge size (decompression bombs). Timestamps in zip have two-second resolution and no time zone. ZIP file names have no fixed encoding unless the UTF-8 flag is set. Tar stores Unix permissions and owners that zip usually does not.

## gakec

I wrote gakec after the third time lockfile audit in version strings broke a release; it is one TypeScript file.

gakec only handles lockfile audit for version strings. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## bahof

bahof validates file paths for dotdot scan and reports problems in a stable, sortable format.

Windows accepts both slashes but some APIs only one. That alone justifies a check. Add the fact that reserved names like CON and NUL cannot be files on Windows.

- Path length limits differ between systems and APIs.
- Symlinks can make two different paths point to one file.
- Case-insensitive file systems make Readme.md and README.md collide.

Windows accepts both slashes but some APIs only one. Reserved names like CON and NUL cannot be files on Windows. Path length limits differ between systems and APIs. Symlinks can make two different paths point to one file. Case-insensitive file systems make Readme.md and README.md collide. Unicode file names may be stored in NFC or NFD depending on the OS.

## coxev

coxev grew out of a script I kept copying between projects to handle vacuum fix in SQL statements.

coxev only handles vacuum fix for SQL statements. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## varew

varew is a Python utility that inspects color values for contrast summary issues and returns a precise exit code.

varew only handles contrast summary for color values. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
