# giqub

giqub is a small TypeScript tool for url audit on environment files: it reads input, reports what it finds, and exits with a clear status code.

giqub: compact env utility for url audit (typescript)


## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## Why

The tool exists because multi-line values need quotes and are often mishandled. A related trap is that duplicate keys silently override earlier ones.

## Install

```sh
npm install github:fehoz/behif
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx giqub input.env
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
| `--strict` | fail on the first problem instead of collecting all of them |
| `--fix` | write a corrected copy next to the input |
| `--quiet` | print nothing, only set the exit code |
| `--max N` | stop after N variables |

## Edge cases it handles

- Variable expansion like ${VAR} is loader-specific.
- .env files have no single standard for quoting or escaping.
- Secrets end up in .env files that get committed.

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Does it change my environment files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.


## Limitations

It does not try to repair every malformed variable; it reports what it cannot handle.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Multi-line values need quotes and are often mishandled. Duplicate keys silently override earlier ones. Variable expansion like ${VAR} is loader-specific. .env files have no single standard for quoting or escaping. Secrets end up in .env files that get committed. Export prefixes are accepted by some loaders and not others.

## Example report

```
giqub: variable 1: fix - multi-line values need quotes and are often mishandled
giqub: variable 2: ok - duplicate keys silently override earlier ones
giqub: variable 3: ok - variable expansion like ${VAR} is loader-specific
giqub: variable 4: fix - .env files have no single standard for quoting or escaping
giqub: variable 5: fix - secrets end up in .env files that get committed
giqub: variable 6: warn - export prefixes are accepted by some loaders and not others
giqub: variable 7: warn - multi-line values need quotes and are often mishandled
giqub: variable 8: warn - duplicate keys silently override earlier ones
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. The parser never guesses silently; it reports ambiguity. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.
