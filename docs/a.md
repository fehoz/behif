# heduq

heduq checks Markdown files for code watch problems and prints a short, stable report you can diff in CI.

heduq: compact md utility for code watch (typescript)


## Usage

```sh
npx heduq input.md
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--strict", "data.md"]);
console.log(status);
```

Exit status is 0 when every file passes, 1 when something needs attention, 2 on bad input.

## Install

```sh
npm install github:fehoz/behif
```

No runtime dependencies. Tested with Node 20+.

## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Small pull requests with a test case are welcome.

## Background

Heading anchors differ between renderers when titles contain punctuation or emoji. Fenced code blocks can use backticks or tildes, and the fence length matters. Setext headings (underlined with === or ---) are easy to miss with a regex. Trailing double spaces create hard line breaks that editors often strip. HTML blocks inside Markdown switch the parser into a different mode. CommonMark and GitHub Flavored Markdown disagree on some list and table edge cases.

## Example report

```
heduq: file 1: warn - heading anchors differ between renderers when titles contain
heduq: file 2: ok - fenced code blocks can use backticks or tildes, and the fenc
heduq: file 3: ok - setext headings (underlined with === or ---) are easy to mis
heduq: file 4: ok - trailing double spaces create hard line breaks that editors 
heduq: file 5: ok - HTML blocks inside Markdown switch the parser into a differe
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. The parser never guesses silently; it reports ambiguity. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.
