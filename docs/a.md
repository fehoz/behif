# covod

Use covod when you want srcset guard on HTML pages to fail loudly in CI instead of quietly in production.

Srcset guard checks for HTML pages (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## Setup

```sh
npm install github:fehoz/behif
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx covod sample.html
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--json", "sample.html"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--stop` | halt after the first failing check |
| `--json` | emit a JSON array of findings |
| `--from-stdin` | take input on standard input |

## The problem

Relative links resolve against the base element when one is present. That alone justifies a check. Add the fact that inline event handlers block a strict content security policy.

## Checks

- Browsers repair broken markup differently than strict parsers.
- Heading levels are often skipped, which hurts navigation for screen readers.
- A canonical link only helps when it points to a reachable page.

## Common questions

**CI friendly?**
Yes; exit status plus optional JSON.

**Large inputs?**
It reads pages incrementally, so memory use stays low.


## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

Relative links resolve against the base element when one is present. Inline event handlers block a strict content security policy. Browsers repair broken markup differently than strict parsers. Heading levels are often skipped, which hurts navigation for screen readers. A canonical link only helps when it points to a reachable page. The lang attribute affects hyphenation and screen reader voice.

## Example run

```
[WARN] covod page=1 relative links resolve against the base element when one is 
[OK] covod page=2 inline event handlers block a strict content security policy
[OK] covod page=3 browsers repair broken markup differently than strict parser
[FIXABLE] covod page=4 heading levels are often skipped, which hurts navigation for
[FIXABLE] covod page=5 a canonical link only helps when it points to a reachable pa
[WARN] covod page=6 the lang attribute affects hyphenation and screen reader voi
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Everything is a command-line option. Results on stdout, errors on stderr.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

covod only handles srcset guard for HTML pages. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
