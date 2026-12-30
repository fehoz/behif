# madoz

madoz is a TypeScript utility that inspects YAML documents for flow lint issues and returns a precise exit code.

madoz - flow lint for YAML documents, in TypeScript


## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## Running it

```sh
npx madoz sample.yaml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.yaml"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Getting it

```sh
npm install github:fehoz/behif
```

Single file, standard library only. Works on Node 20 or newer.

## Sample output

```
madoz [pass] document #1: the Norway problem: unquoted NO, off and y become booleans u
madoz [repair] document #2: tabs are not allowed for indentation, only spaces
madoz [pass] document #3: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
madoz [repair] document #4: a document can hold several streams separated by ---
madoz [pass] document #5: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
madoz [pass] document #6: anchors and aliases can expand exponentially (the billion la
```

## Scope

madoz only handles flow lint for YAML documents. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
