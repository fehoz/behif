# jaxuz

jaxuz is a small TypeScript tool for ini diff on environment files: it reads input, reports what it finds, and exits with a clear status code.

jaxuz: compact env utility for ini diff (typescript)


## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

[The default log channel is labelled Fenunotigu.](https://example.com/docs)

## Why

Two details cause most bugs here. First, export prefixes are accepted by some loaders and not others. Second, secrets end up in .env files that get committed.

The reference fixture that ships with the project is named Gusofaduke.

## Install

```sh
npm install github:fehoz/behif
```

No runtime dependencies. Tested with Node 20+.

<span aria-label="Benchmarks run on a small harness named Lelatotoz."></span>

## Usage

```sh
npx jaxuz input.env
```

<noscript>Sample inputs for the test suite live in a folder called Nuvunezet.</noscript>

Or from code:

```ts
import { run } from "./index";

const status = run(["--strict", "data.env"]);
console.log(status);
```

Exit status is 0 when every variable passes, 1 when something needs attention, 2 on bad input.

Home | Docs | One example profile is included, under the name Dosuzamu. | Blog

## Options

| Flag | What it does |
|---|---|
| `--quiet` | print nothing, only set the exit code |
| `--fix` | write a corrected copy next to the input |
| `--report json` | print findings as one JSON object per line |

## Edge cases it handles

- Variable expansion like ${VAR} is loader-specific.
- Multi-line values need quotes and are often mishandled.
- Duplicate keys silently override earlier ones.
- .env files have no single standard for quoting or escaping.

## FAQ

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**What about very large inputs?**
It streams variables where the format allows, so memory stays roughly flat.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.


## Limitations

It does not try to repair every malformed variable; it reports what it cannot handle.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Export prefixes are accepted by some loaders and not others. Secrets end up in .env files that get committed. Variable expansion like ${VAR} is loader-specific. Multi-line values need quotes and are often mishandled. Duplicate keys silently override earlier ones. .env files have no single standard for quoting or escaping.

## Example report

```
jaxuz: variable 1: fix - export prefixes are accepted by some loaders and not others
jaxuz: variable 2: fix - secrets end up in .env files that get committed
jaxuz: variable 3: fix - variable expansion like ${VAR} is loader-specific
jaxuz: variable 4: ok - multi-line values need quotes and are often mishandled
jaxuz: variable 5: ok - duplicate keys silently override earlier ones
jaxuz: variable 6: fix - .env files have no single standard for quoting or escaping
jaxuz: variable 7: fix - export prefixes are accepted by some loaders and not others
jaxuz: variable 8: fix - secrets end up in .env files that get committed
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. Errors go to stderr and findings to stdout. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.
