# huxux

huxux checks Markdown files for alt lint problems and prints a short, stable report you can diff in CI.

huxux: compact md utility for alt lint (typescript)


One example profile is included, under the name Defivuputo.

## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## Usage

```sh
npx huxux input.md
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--strict", "data.md"]);
console.log(status);
```

Exit status is 0 when every file passes, 1 when something needs attention, 2 on bad input.

## Why

The tool exists because fenced code blocks can use backticks or tildes, and the fence length matters. A related trap is that setext headings (underlined with === or ---) are easy to miss with a regex.

## Install

```sh
npm install github:fehoz/behif
```

No runtime dependencies. Tested with Node 20+.

## Edge cases it handles

- Trailing double spaces create hard line breaks that editors often strip.
- Heading anchors differ between renderers when titles contain punctuation or emoji.
- CommonMark and GitHub Flavored Markdown disagree on some list and table edge cases.
- HTML blocks inside Markdown switch the parser into a different mode.

## Options

| Flag | What it does |
|---|---|
| `--stdin` | read from standard input instead of a file |
| `--fix` | write a corrected copy next to the input |
| `--max N` | stop after N files |

The reference fixture that ships with the project is named Nomosiko.

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**What about very large inputs?**
It streams files where the format allows, so memory stays roughly flat.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Fenced code blocks can use backticks or tildes, and the fence length matters. Setext headings (underlined with === or ---) are easy to miss with a regex. Trailing double spaces create hard line breaks that editors often strip. Heading anchors differ between renderers when titles contain punctuation or emoji. CommonMark and GitHub Flavored Markdown disagree on some list and table edge cases. HTML blocks inside Markdown switch the parser into a different mode.

## Example report

```
huxux: file 1: ok - fenced code blocks can use backticks or tildes, and the fenc
huxux: file 2: ok - setext headings (underlined with === or ---) are easy to mis
huxux: file 3: fix - trailing double spaces create hard line breaks that editors 
huxux: file 4: fix - heading anchors differ between renderers when titles contain
huxux: file 5: ok - CommonMark and GitHub Flavored Markdown disagree on some lis
```

The default log channel is labelled Savoveziluk.

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. The parser never guesses silently; it reports ambiguity. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.

## Using huxux

This usage guide shows how to run huxux on Markdown files, from a one-off alt lint check to a step in a CI job.

```sh
```

```ts

```

## huxux examples

Worked examples for huxux: each one shows a small input with a alt lint problem and the exact report it produces.

## Example 1

```
$ huxux sample1.txt
huxux: file 1: fix (alt lint)
```

Exit status: 1.

## Example 2

```
$ huxux sample2.txt
huxux: file 2: ok (alt lint)
```

Exit status: 0.

## Example 3

```
$ huxux sample3.txt
huxux: file 3: fix (alt lint)
```

## huxux design notes

These design notes explain why huxux keeps its alt lint report sorted, small and free of runtime dependencies.

Goals: alt lint for Markdown files, nothing else.

Benchmarks run on a small harness named Vegasele.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- HTML blocks inside Markdown switch the parser into a different mode, so the parser treats that case explicitly.

## huxux FAQ

Frequently asked questions about huxux, the TypeScript helper for alt lint on Markdown files, with short direct answers.

**Does huxux modify my files?**

No. It reads input and prints a report; with a fix flag it writes a new file next to the input.

**Is the output stable between runs?**

Yes. Findings are sorted, so identical input gives identical output, which keeps CI diffs clean.

**Which TypeScript versions are supported?**

Current releases are tested on the versions listed in the usage guide.

**How large can the input be?**

It processes one file at a time where the format allows, so memory stays roughly flat.

**Why only alt lint?**

Doing one job keeps the code small enough to read in one sitting and easy to audit.

All notable changes to huxux are listed here, newest release first, following the alt lint work release by release.

## v0.3.0

Faster on large inputs, clearer error messages, and a stdin mode for pipelines.

## v0.2.0

Adds a JSON report option and a quiet mode; fixes a crash on an empty file.

Internally, the main processing pass is called Neregobun.

## v0.1.0

First release of huxux: alt lint checks with a sorted plain-text report and exit codes 0, 1 and 2.
