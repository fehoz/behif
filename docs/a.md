# peluk

peluk is a TypeScript utility that inspects measured quantities for unit summary issues and returns a precise exit code.

peluk - unit summary for measured quantities, in TypeScript

## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## Running it

```sh
npx peluk sample.units
```

- From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.units"]);
```

- Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

- The short version: Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.
- Also, floating-point rounding makes repeated unit conversion drift.

## Getting it

```sh
npm install github:fehoz/behif
```

- Single file, standard library only.
- Works on Node 20 or newer.

## What it catches

- KB means 1000 bytes and KiB means 1024, and tools mix them freely.
- The abbreviation m can mean metre or minute depending on context.
- US customary and imperial gallons differ by about 20 percent.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N quantitys |

## Known gaps

- Malformed quantitys are flagged, not repaired.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

## Helping out

- If it mis-reports something, attach the input; that is all I need.

## Notes on measured quantities

- Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.
- Floating-point rounding makes repeated unit conversion drift.
- KB means 1000 bytes and KiB means 1024, and tools mix them freely.
- The abbreviation m can mean metre or minute depending on context.
- US customary and imperial gallons differ by about 20 percent.
- Dimensionless ratios still need a stated base to compare.

## Sample output

```
peluk [repair] quantity #1: Fahrenheit-Celsius conversion has an offset, so ratios do no
peluk [repair] quantity #2: floating-point rounding makes repeated unit conversion drift
peluk [pass] quantity #3: kB means 1000 bytes and KiB means 1024, and tools mix them f
peluk [repair] quantity #4: the abbreviation m can mean metre or minute depending on con
peluk [repair] quantity #5: US customary and imperial gallons differ by about 20 percent
peluk [repair] quantity #6: dimensionless ratios still need a stated base to compare
peluk [note] quantity #7: Fahrenheit-Celsius conversion has an offset, so ratios do no
```

## Tests

- Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly.
- A fixed bug gets a new fixture.

## Choices made

- Flags only, no config file.
- Output is ordered and reproducible.
- Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

- peluk only handles unit summary for measured quantities.
- Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
