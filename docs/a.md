# neves

Use neves when you want form audit on HTML pages to fail loudly in CI instead of quietly in production. It runs 5,001 checks.

Form audit checks for HTML pages (typescript, single file, no dependencies)

## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## Quick start

```sh
npx neves sample.html
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--json", "sample.html"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

What goes wrong in practice: relative links resolve against the base element when one is present; and separately, the lang attribute affects hyphenation and screen reader voice.

## Setup

```sh
npm install github:fehoz/behif
```

Zero dependencies; requires Node 20 or newer.

## Checks

- Inline event handlers block a strict content security policy.
- Heading levels are often skipped, which hurts navigation for screen readers.
- A canonical link only helps when it points to a reachable page.
- Browsers repair broken markup differently than strict parsers.

## Command-line options

| Option | Effect |
|---|---|
| `--first N` | check only the first N pages |
| `--no-output` | only the exit status matters |
| `--json` | emit a JSON array of findings |

## Not supported

Pathological inputs may be slow; correctness wins.

## Common questions

**CI friendly?**
Yes; exit status plus optional JSON.

**Same input, same output?**
Yes, byte for byte.

**Does it touch the original HTML pages?**
Never. Fixes, if requested, go to a new file.

## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

Relative links resolve against the base element when one is present. The lang attribute affects hyphenation and screen reader voice. Inline event handlers block a strict content security policy. Heading levels are often skipped, which hurts navigation for screen readers. A canonical link only helps when it points to a reachable page. Browsers repair broken markup differently than strict parsers.

## Example run

```
[FIXABLE] neves page=1 relative links resolve against the base element when one is 
[OK] neves page=2 the lang attribute affects hyphenation and screen reader voi
[OK] neves page=3 inline event handlers block a strict content security policy
[OK] neves page=4 heading levels are often skipped, which hurts navigation for
[FIXABLE] neves page=5 a canonical link only helps when it points to a reachable pa
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Everything is a command-line option. Unclear input is flagged rather than interpreted.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

neves only handles form audit for HTML pages. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
