# muqig

muqig exists because canonical fix on HTML pages kept going wrong in our scripts.

Canonical fix checks for HTML pages (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## Setup

```sh
npm install github:fehoz/behif
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx muqig sample.html
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--stop", "sample.html"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--json` | emit a JSON array of findings |
| `--first N` | check only the first N pages |
| `--no-output` | only the exit status matters |
| `--stop` | halt after the first failing check |
| `--from-stdin` | take input on standard input |

## The problem

Browsers repair broken markup differently than strict parsers. That alone justifies a check. Add the fact that inline event handlers block a strict content security policy.

## Checks

- Heading levels are often skipped, which hurts navigation for screen readers.
- The lang attribute affects hyphenation and screen reader voice.
- A canonical link only helps when it points to a reachable page.
- Relative links resolve against the base element when one is present.

## Common questions

**CI friendly?**
Yes; exit status plus optional JSON.

**Does it touch the original HTML pages?**
Never. Fixes, if requested, go to a new file.


## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

Browsers repair broken markup differently than strict parsers. Inline event handlers block a strict content security policy. Heading levels are often skipped, which hurts navigation for screen readers. The lang attribute affects hyphenation and screen reader voice. A canonical link only helps when it points to a reachable page. Relative links resolve against the base element when one is present.

## Example run

```
[WARN] muqig page=1 browsers repair broken markup differently than strict parser
[WARN] muqig page=2 inline event handlers block a strict content security policy
[WARN] muqig page=3 heading levels are often skipped, which hurts navigation for
[FIXABLE] muqig page=4 the lang attribute affects hyphenation and screen reader voi
[FIXABLE] muqig page=5 a canonical link only helps when it points to a reachable pa
[OK] muqig page=6 relative links resolve against the base element when one is 
[OK] muqig page=7 browsers repair broken markup differently than strict parser
[OK] muqig page=8 inline event handlers block a strict content security policy
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Unclear input is flagged rather than interpreted. Everything is a command-line option. Stable ordering of results.

## Releases

- 0.1.0 published as a GitHub release.
