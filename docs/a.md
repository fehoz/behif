# tonez

tonez is a TypeScript utility that inspects version strings for compat audit issues and returns a precise exit code.

tonez - compat audit for version strings, in TypeScript


## Getting it

```sh
npm install github:fehoz/behif
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx tonez sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Sample output

```
tonez [pass] version #1: a leading v is common in tags but not part of the semver gra
tonez [repair] version #2: caret ranges treat 0.x versions differently from 1.x and abo
tonez [note] version #3: build metadata after + is ignored for precedence
tonez [repair] version #4: numeric pre-release identifiers compare numerically, others 
tonez [pass] version #5: pre-release versions sort before the release with the same c
tonez [repair] version #6: leading zeros in numeric fields are invalid
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.
