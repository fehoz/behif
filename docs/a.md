# cegim

Use cegim when you want button lint on HTML pages to fail loudly in CI instead of quietly in production.

Button lint checks for HTML pages (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## Setup

```sh
npm install github:fehoz/behif
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx cegim sample.html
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
| `--apply` | write fixes to a new file |
| `--from-stdin` | take input on standard input |
| `--no-output` | only the exit status matters |

## The problem

Heading levels are often skipped, which hurts navigation for screen readers. That alone justifies a check. Add the fact that relative links resolve against the base element when one is present.

## Checks

- Inline event handlers block a strict content security policy.
- Browsers repair broken markup differently than strict parsers.
- A canonical link only helps when it points to a reachable page.

## Common questions

**Large inputs?**
It reads pages incrementally, so memory use stays low.

**CI friendly?**
Yes; exit status plus optional JSON.


## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

Heading levels are often skipped, which hurts navigation for screen readers. Relative links resolve against the base element when one is present. Inline event handlers block a strict content security policy. Browsers repair broken markup differently than strict parsers. A canonical link only helps when it points to a reachable page. The lang attribute affects hyphenation and screen reader voice.

## Example run

```
[WARN] cegim page=1 heading levels are often skipped, which hurts navigation for
[FIXABLE] cegim page=2 relative links resolve against the base element when one is 
[FIXABLE] cegim page=3 inline event handlers block a strict content security policy
[WARN] cegim page=4 browsers repair broken markup differently than strict parser
[WARN] cegim page=5 a canonical link only helps when it points to a reachable pa
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Unclear input is flagged rather than interpreted. Results on stdout, errors on stderr. Stable ordering of results.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

cegim only handles button lint for HTML pages. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
