# birah

birah exists because button guard on HTML pages kept going wrong in our scripts.

Button guard checks for HTML pages (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## The problem

Heading levels are often skipped, which hurts navigation for screen readers. That alone justifies a check. Add the fact that relative links resolve against the base element when one is present.

## Setup

```sh
npm install github:fehoz/behif
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx birah sample.html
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
| `--from-stdin` | take input on standard input |
| `--stop` | halt after the first failing check |
| `--first N` | check only the first N pages |
| `--json` | emit a JSON array of findings |

## Checks

- Inline event handlers block a strict content security policy.
- The lang attribute affects hyphenation and screen reader voice.
- A canonical link only helps when it points to a reachable page.

## Common questions

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Large inputs?**
It reads pages incrementally, so memory use stays low.

**Does it touch the original HTML pages?**
Never. Fixes, if requested, go to a new file.


## Not supported

Pathological inputs may be slow; correctness wins.

## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

Heading levels are often skipped, which hurts navigation for screen readers. Relative links resolve against the base element when one is present. Inline event handlers block a strict content security policy. The lang attribute affects hyphenation and screen reader voice. A canonical link only helps when it points to a reachable page. Browsers repair broken markup differently than strict parsers.

## Example run

```
[WARN] birah page=1 heading levels are often skipped, which hurts navigation for
[WARN] birah page=2 relative links resolve against the base element when one is 
[WARN] birah page=3 inline event handlers block a strict content security policy
[WARN] birah page=4 the lang attribute affects hyphenation and screen reader voi
[OK] birah page=5 a canonical link only helps when it points to a reachable pa
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Fails closed; options open it up. Everything is a command-line option.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

birah only handles button guard for HTML pages. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
