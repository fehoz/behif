# bexis

bexis checks environment files for flag diff problems and prints a short, stable report you can diff in CI.

bexis: compact env utility for flag diff (typescript)


## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## Why

The tool exists because secrets end up in .env files that get committed. A related trap is that variable expansion like ${VAR} is loader-specific.

## Install

```sh
npm install github:fehoz/behif
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx bexis input.env
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--report", "data.env"]);
console.log(status);
```

Exit status is 0 when every variable passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--report json` | print findings as one JSON object per line |
| `--quiet` | print nothing, only set the exit code |
| `--fix` | write a corrected copy next to the input |
| `--max N` | stop after N variables |

## Edge cases it handles

- .env files have no single standard for quoting or escaping.
- Export prefixes are accepted by some loaders and not others.
- Duplicate keys silently override earlier ones.

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Does it change my environment files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.


## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Secrets end up in .env files that get committed. Variable expansion like ${VAR} is loader-specific. .env files have no single standard for quoting or escaping. Export prefixes are accepted by some loaders and not others. Duplicate keys silently override earlier ones. Multi-line values need quotes and are often mishandled.

## Example report

```
bexis: variable 1: ok - secrets end up in .env files that get committed
bexis: variable 2: warn - variable expansion like ${VAR} is loader-specific
bexis: variable 3: ok - .env files have no single standard for quoting or escaping
bexis: variable 4: ok - export prefixes are accepted by some loaders and not others
bexis: variable 5: fix - duplicate keys silently override earlier ones
bexis: variable 6: ok - multi-line values need quotes and are often mishandled
bexis: variable 7: fix - secrets end up in .env files that get committed
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. Errors go to stderr and findings to stdout. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
