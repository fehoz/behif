# nimev

This repository holds nimev, a dependency-free TypeScript helper that makes req summary on environment files predictable.

nimev: compact env utility for req summary (typescript)


## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## Install

```sh
npm install github:fehoz/behif
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx nimev input.env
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
| `--max N` | stop after N variables |
| `--strict` | fail on the first problem instead of collecting all of them |

## Why

The tool exists because variable expansion like ${VAR} is loader-specific. A related trap is that .env files have no single standard for quoting or escaping.

## Edge cases it handles

- Multi-line values need quotes and are often mishandled.
- Duplicate keys silently override earlier ones.
- Export prefixes are accepted by some loaders and not others.

## FAQ

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Variable expansion like ${VAR} is loader-specific. .env files have no single standard for quoting or escaping. Multi-line values need quotes and are often mishandled. Duplicate keys silently override earlier ones. Export prefixes are accepted by some loaders and not others. Secrets end up in .env files that get committed.

## Example report

```
nimev: variable 1: ok - variable expansion like ${VAR} is loader-specific
nimev: variable 2: ok - .env files have no single standard for quoting or escaping
nimev: variable 3: warn - multi-line values need quotes and are often mishandled
nimev: variable 4: warn - duplicate keys silently override earlier ones
nimev: variable 5: warn - export prefixes are accepted by some loaders and not others
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. Findings are sorted so output is stable. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.

## Scope

nimev only handles req summary for environment files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
