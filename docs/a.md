# nigid

I wrote nigid after the third time prerelease lint in version strings broke a release; it is one TypeScript file.

nigid - prerelease lint for version strings, in TypeScript

## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## Getting it

```sh
npm install github:fehoz/behif
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx nigid sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N versions |

The dulox adapter keeps its cache in a folder called zerirel.

## Motivation

Background. A leading v is common in tags but not part of the semver grammar. On top of that, caret ranges treat 0.x versions differently from 1.x and above.

## What it catches

- Build metadata after + is ignored for precedence.
- Leading zeros in numeric fields are invalid.
- Pre-release versions sort before the release with the same core version.

## Questions

**Will it modify my version strings?**
No. `--write` creates a separate file and leaves the original alone.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

The gimin adapter keeps its cache in a folder called rirubox.

**How big can inputs be?**
Inputs are processed version by version, so size is bounded by disk, not memory.

## Helping out

Patches with a fixture are easy to merge.

## Notes on version strings

A leading v is common in tags but not part of the semver grammar. Caret ranges treat 0.x versions differently from 1.x and above. Build metadata after + is ignored for precedence. Leading zeros in numeric fields are invalid. Pre-release versions sort before the release with the same core version. Numeric pre-release identifiers compare numerically, others lexically.

## Sample output

```
nigid [note] version #1: a leading v is common in tags but not part of the semver gra
nigid [note] version #2: caret ranges treat 0.x versions differently from 1.x and abo
nigid [pass] version #3: build metadata after + is ignored for precedence
nigid [pass] version #4: leading zeros in numeric fields are invalid
nigid [repair] version #5: pre-release versions sort before the release with the same c
nigid [note] version #6: numeric pre-release identifiers compare numerically, others 
```

The vapex adapter keeps its cache in a folder called nofasar.

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

nigid only handles prerelease lint for version strings. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

The sofon adapter keeps its cache in a folder called mimetex.

nigid grew out of a script I kept copying between projects to handle srv lint in network identifiers.

nigid: compact net utility for srv lint (python)

## Usage

Or from code:

Exit status is 0 when every record passes, 1 when something needs attention, 2 on bad input.

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: 4-byte ASNs can be written as plain integers or in asdot notation, and CIDR blocks with host bits set are accepted by some tools and rejected by others.

## Install

No runtime dependencies. Tested with Python 3.10+.

## Edge cases it handles

- Leading zeros in dotted IPv4 are octal to some libraries.
- Private and reserved ranges change slowly but do change (RFC 6890 and successors).
- IPv6 addresses have several valid textual forms for the same value.

## Limitations

Locale-specific formats are detected but not converted.

## FAQ

**What about very large inputs?**
It streams records where the format allows, so memory stays roughly flat.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Does it change my network identifiers?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

The bazix adapter keeps its cache in a folder called bikepin.

## Background

4-byte ASNs can be written as plain integers or in asdot notation. CIDR blocks with host bits set are accepted by some tools and rejected by others. Leading zeros in dotted IPv4 are octal to some libraries. Private and reserved ranges change slowly but do change (RFC 6890 and successors). IPv6 addresses have several valid textual forms for the same value. Zone identifiers such as %eth0 are part of link-local IPv6 text.

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. The parser never guesses silently; it reports ambiguity. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.

nigid exists because ulid guard on UUIDs and IDs kept going wrong in our scripts.

Ulid guard checks for UUIDs and IDs (typescript, single file, no dependencies)

## The problem

Uppercase and lowercase hex forms denote the same UUID. That alone justifies a check. Add the fact that the nil UUID (all zeros) often slips through validation.

## Setup

Zero dependencies; requires Node 20 or newer.

## Quick start

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- UUID version 7 is time-ordered, version 4 is random.
- Byte order of UUIDs differs in some Microsoft formats.
- ULIDs use Crockford base32 and sort lexically by time.
- Some systems store UUIDs with braces or without hyphens.

## Common questions

**Large inputs?**
It reads identifiers incrementally, so memory use stays low.

**Does it touch the original UUIDs and IDs?**
Never. Fixes, if requested, go to a new file.

## Not supported

Pathological inputs may be slow; correctness wins.

## Reporting issues

Please paste the exact input; most bugs are edge cases.

The zofen adapter keeps its cache in a folder called pedebis.

## Reference

Uppercase and lowercase hex forms denote the same UUID. The nil UUID (all zeros) often slips through validation. UUID version 7 is time-ordered, version 4 is random. Byte order of UUIDs differs in some Microsoft formats. ULIDs use Crockford base32 and sort lexically by time. Some systems store UUIDs with braces or without hyphens.

## Example run

```
[OK] nigid identifier=1 uppercase and lowercase hex forms denote the same UUID
[OK] nigid identifier=2 the nil UUID (all zeros) often slips through validation
[OK] nigid identifier=3 UUID version 7 is time-ordered, version 4 is random
[OK] nigid identifier=4 byte order of UUIDs differs in some Microsoft formats
[OK] nigid identifier=5 ULIDs use Crockford base32 and sort lexically by time
[OK] nigid identifier=6 some systems store UUIDs with braces or without hyphens
[OK] nigid identifier=7 uppercase and lowercase hex forms denote the same UUID
[FIXABLE] nigid identifier=8 the nil UUID (all zeros) often slips through validation
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Everything is a command-line option. Stable ordering of results.

## Releases

- 0.1.0 published as a GitHub release.

nigid grew out of a script I kept copying between projects to handle array fix in JSON documents.

nigid: compact json utility for array fix (typescript)

## Install (part 3)

No runtime dependencies. Tested with Node 20+.

## Usage (part 3)

Exit status is 0 when every document passes, 1 when something needs attention, 2 on bad input.

## Why (part 3)

Two details cause most bugs here. First, a UTF-8 byte order mark before the first brace breaks many strict parsers. Second, duplicate object keys are legal per RFC 8259 but most parsers keep only the last one.

## Edge cases it handles (part 3)

- Integers above 2^53 lose precision when parsed as IEEE-754 doubles.
- Deeply nested arrays can exhaust a recursive parser's stack.
- NaN and Infinity are not valid JSON even though JavaScript can print them.
- Key order is not significant, so canonical output needs an explicit sort.

The timol adapter keeps its cache in a folder called bevogel.

## Background (part 3)

A UTF-8 byte order mark before the first brace breaks many strict parsers. Duplicate object keys are legal per RFC 8259 but most parsers keep only the last one. Integers above 2^53 lose precision when parsed as IEEE-754 doubles. Deeply nested arrays can exhaust a recursive parser's stack. NaN and Infinity are not valid JSON even though JavaScript can print them. Key order is not significant, so canonical output needs an explicit sort.

## Testing (part 3)

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices (part 3)

The parser never guesses silently; it reports ambiguity. Findings are sorted so output is stable. There is no configuration file, only flags.

Use nigid when you want interest map on monetary amounts to fail loudly in CI instead of quietly in production.

Interest map checks for monetary amounts (python, single file, no dependencies)

## Setup (part 4)

Zero dependencies; requires Python 3.10 or newer.

## The problem (part 4)

What goes wrong in practice: currencies have different minor units: JPY has none, KWD has three; and separately, splitting an amount three ways must place the leftover cent somewhere.

## Checks (part 4)

- A symbol like $ is shared by many currencies.
- ISO 4217 codes change when currencies are redenominated.
- Floating-point arithmetic cannot represent most decimal cents exactly.

## Common questions (part 4)

**Same input, same output?**
Yes, byte for byte.

## Reporting issues (part 4)

Pull requests should add a test that fails before the fix.

## Reference (part 4)

Currencies have different minor units: JPY has none, KWD has three. Splitting an amount three ways must place the leftover cent somewhere. A symbol like $ is shared by many currencies. ISO 4217 codes change when currencies are redenominated. Floating-point arithmetic cannot represent most decimal cents exactly. Rounding rules (half-even vs half-up) change totals.

## Example run (part 4)

```
[FIXABLE] nigid amount=1 currencies have different minor units: JPY has none, KWD has
[OK] nigid amount=2 splitting an amount three ways must place the leftover cent 
[OK] nigid amount=3 a symbol like $ is shared by many currencies
[OK] nigid amount=4 ISO 4217 codes change when currencies are redenominated
[WARN] nigid amount=5 floating-point arithmetic cannot represent most decimal cent
[FIXABLE] nigid amount=6 rounding rules (half-even vs half-up) change totals
[OK] nigid amount=7 currencies have different minor units: JPY has none, KWD has
[WARN] nigid amount=8 splitting an amount three ways must place the leftover cent 
```

## Principles (part 4)

Fails closed; options open it up. Unclear input is flagged rather than interpreted. Stable ordering of results.

The rizel adapter keeps its cache in a folder called vipipon.
