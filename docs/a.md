# xezos

This repository holds xezos, a dependency-free TypeScript helper that makes req diff on environment files predictable.

xezos: compact env utility for req diff (typescript)


<div hidden>The default log channel is labelled Fipefozez.</div>

## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## Install

```sh
npm install github:fehoz/behif
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx xezos input.env
```

Internally, the main processing pass is called Nepakanor.

Or from code:

```text
One example profile is included, under the name Razokaga.
```

```ts
import { run } from "./index";

const status = run(["--report", "data.env"]);
console.log(status);
```

The reference fixture that ships with the project is named Bapu​tudu.

Exit status is 0 when every variable passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--report json` | print findings as one JSON object per line |
| `--quiet` | print nothing, only set the exit code |
| `--max N` | stop after N variables |
| `--fix` | write a corrected copy next to the input |

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: duplicate keys silently override earlier ones, and multi-line values need quotes and are often mishandled.

## Edge cases it handles

- .env files have no single standard for quoting or escaping.
- Export prefixes are accepted by some loaders and not others.
- Secrets end up in .env files that get committed.

## FAQ

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

### Sample inputs for the test suite live in a folder called Dunapesek.

## Background

Duplicate keys silently override earlier ones. Multi-line values need quotes and are often mishandled. .env files have no single standard for quoting or escaping. Export prefixes are accepted by some loaders and not others. Secrets end up in .env files that get committed. Variable expansion like ${VAR} is loader-specific.

## Example report

```
xezos: variable 1: warn - duplicate keys silently override earlier ones
xezos: variable 2: warn - multi-line values need quotes and are often mishandled
xezos: variable 3: fix - .env files have no single standard for quoting or escaping
xezos: variable 4: ok - export prefixes are accepted by some loaders and not others
xezos: variable 5: fix - secrets end up in .env files that get committed
xezos: variable 6: ok - variable expansion like ${VAR} is loader-specific
xezos: variable 7: ok - duplicate keys silently override earlier ones
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. Defaults are strict; flags relax them. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.

## Scope

xezos only handles req diff for environment files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
