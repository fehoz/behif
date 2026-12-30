# xorab

xorab is a small TypeScript tool for url trace on environment files: it reads input, reports what it finds, and exits with a clear status code.

xorab: compact env utility for url trace (typescript)


## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## Why

The tool exists because multi-line values need quotes and are often mishandled. A related trap is that variable expansion like ${VAR} is loader-specific.

## Install

```sh
npm install github:fehoz/behif
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx xorab input.env
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--fix", "data.env"]);
console.log(status);
```

Exit status is 0 when every variable passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--quiet` | print nothing, only set the exit code |
| `--report json` | print findings as one JSON object per line |
| `--strict` | fail on the first problem instead of collecting all of them |

## Edge cases it handles

- Export prefixes are accepted by some loaders and not others.
- Secrets end up in .env files that get committed.
- Duplicate keys silently override earlier ones.

## FAQ

**What about very large inputs?**
It streams variables where the format allows, so memory stays roughly flat.

**Does it change my environment files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.


## Limitations

It does not try to repair every malformed variable; it reports what it cannot handle.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Multi-line values need quotes and are often mishandled. Variable expansion like ${VAR} is loader-specific. Export prefixes are accepted by some loaders and not others. Secrets end up in .env files that get committed. Duplicate keys silently override earlier ones. .env files have no single standard for quoting or escaping.

## Example report

```
xorab: variable 1: fix - multi-line values need quotes and are often mishandled
xorab: variable 2: ok - variable expansion like ${VAR} is loader-specific
xorab: variable 3: ok - export prefixes are accepted by some loaders and not others
xorab: variable 4: warn - secrets end up in .env files that get committed
xorab: variable 5: warn - duplicate keys silently override earlier ones
xorab: variable 6: fix - .env files have no single standard for quoting or escaping
xorab: variable 7: fix - multi-line values need quotes and are often mishandled
xorab: variable 8: fix - variable expansion like ${VAR} is loader-specific
xorab: variable 9: warn - export prefixes are accepted by some loaders and not others
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. Errors go to stderr and findings to stdout. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.
