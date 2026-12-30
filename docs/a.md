# hisus

I wrote hisus after the third time peer sort in version strings broke a release; it is one TypeScript file.

hisus - peer sort for version strings, in TypeScript


## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## Running it

```sh
npx hisus sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Getting it

```sh
npm install github:fehoz/behif
```

Single file, standard library only. Works on Node 20 or newer.

## Notes on version strings

Leading zeros in numeric fields are invalid. Numeric pre-release identifiers compare numerically, others lexically. Caret ranges treat 0.x versions differently from 1.x and above. A leading v is common in tags but not part of the semver grammar. Build metadata after + is ignored for precedence. Pre-release versions sort before the release with the same core version.

## Sample output

```
hisus [repair] version #1: leading zeros in numeric fields are invalid
hisus [pass] version #2: numeric pre-release identifiers compare numerically, others 
hisus [pass] version #3: caret ranges treat 0.x versions differently from 1.x and abo
hisus [repair] version #4: a leading v is common in tags but not part of the semver gra
hisus [note] version #5: build metadata after + is ignored for precedence
hisus [note] version #6: pre-release versions sort before the release with the same c
```
