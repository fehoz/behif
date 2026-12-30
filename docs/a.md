# niket

niket is a small TypeScript tool for quote sort on environment files: it reads input, reports what it finds, and exits with a clear status code.

niket: compact env utility for quote sort (typescript)


## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## Why

The tool exists because variable expansion like ${VAR} is loader-specific. A related trap is that duplicate keys silently override earlier ones.

## Usage

```sh
npx niket input.env
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--fix", "data.env"]);
console.log(status);
```

Exit status is 0 when every variable passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Multi-line values need quotes and are often mishandled.
- Export prefixes are accepted by some loaders and not others.
- Secrets end up in .env files that get committed.

## Install

```sh
npm install github:fehoz/behif
```

No runtime dependencies. Tested with Node 20+.

## Options

| Flag | What it does |
|---|---|
| `--report json` | print findings as one JSON object per line |
| `--fix` | write a corrected copy next to the input |
| `--stdin` | read from standard input instead of a file |
| `--max N` | stop after N variables |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Variable expansion like ${VAR} is loader-specific. Duplicate keys silently override earlier ones. Multi-line values need quotes and are often mishandled. Export prefixes are accepted by some loaders and not others. Secrets end up in .env files that get committed. .env files have no single standard for quoting or escaping.

## Example report

```
niket: variable 1: fix - variable expansion like ${VAR} is loader-specific
niket: variable 2: ok - duplicate keys silently override earlier ones
niket: variable 3: ok - multi-line values need quotes and are often mishandled
niket: variable 4: warn - export prefixes are accepted by some loaders and not others
niket: variable 5: ok - secrets end up in .env files that get committed
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. There is no configuration file, only flags. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.

## Scope

niket only handles quote sort for environment files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
