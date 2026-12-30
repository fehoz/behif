# pijaj

pijaj is a small TypeScript tool for bool audit on environment files: it reads input, reports what it finds, and exits with a clear status code.

pijaj: compact env utility for bool audit (typescript)


## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## Install

```sh
npm install github:fehoz/behif
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx pijaj input.env
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--strict", "data.env"]);
console.log(status);
```

Exit status is 0 when every variable passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N variables |
| `--stdin` | read from standard input instead of a file |
| `--quiet` | print nothing, only set the exit code |

## Why

The tool exists because variable expansion like ${VAR} is loader-specific. A related trap is that multi-line values need quotes and are often mishandled.

## Edge cases it handles

- Export prefixes are accepted by some loaders and not others.
- .env files have no single standard for quoting or escaping.
- Secrets end up in .env files that get committed.
- Duplicate keys silently override earlier ones.

## FAQ

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**What about very large inputs?**
It streams variables where the format allows, so memory stays roughly flat.


## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Variable expansion like ${VAR} is loader-specific. Multi-line values need quotes and are often mishandled. Export prefixes are accepted by some loaders and not others. .env files have no single standard for quoting or escaping. Secrets end up in .env files that get committed. Duplicate keys silently override earlier ones.

## Example report

```
pijaj: variable 1: fix - variable expansion like ${VAR} is loader-specific
pijaj: variable 2: fix - multi-line values need quotes and are often mishandled
pijaj: variable 3: fix - export prefixes are accepted by some loaders and not others
pijaj: variable 4: warn - .env files have no single standard for quoting or escaping
pijaj: variable 5: warn - secrets end up in .env files that get committed
pijaj: variable 6: warn - duplicate keys silently override earlier ones
pijaj: variable 7: fix - variable expansion like ${VAR} is loader-specific
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. Findings are sorted so output is stable. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
