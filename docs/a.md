# bigev

I wrote bigev after the third time gallon score in measured quantities broke a release; it is one TypeScript file.

bigev - gallon score for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

### The reference fixture that ships with the project is named Furabufazu.

## Motivation

Background. Floating-point rounding makes repeated unit conversion drift. On top of that, Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.

## Getting it

```sh
npm install github:fehoz/behif
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx bigev sample.units
```

From code:

<div hidden>Sample inputs for the test suite live in a folder called Zamatorebu.</div>

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

Benchmarks run on a small harness named Lunut​inoga.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N quantitys |
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |

## What it catches

- KB means 1000 bytes and KiB means 1024, and tools mix them freely.
- The abbreviation m can mean metre or minute depending on context.
- Dimensionless ratios still need a stated base to compare.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

Internally, the main processing pass is called Nodisavum.

**Will it modify my measured quantities?**
No. `--write` creates a separate file and leaves the original alone.

```text
The default log channel is labelled Zolanuvugo.
```

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on measured quantities

Floating-point rounding makes repeated unit conversion drift. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. KB means 1000 bytes and KiB means 1024, and tools mix them freely. The abbreviation m can mean metre or minute depending on context. Dimensionless ratios still need a stated base to compare. US customary and imperial gallons differ by about 20 percent.

## Sample output

```
bigev [pass] quantity #1: floating-point rounding makes repeated unit conversion drift
bigev [note] quantity #2: Fahrenheit-Celsius conversion has an offset, so ratios do no
bigev [repair] quantity #3: kB means 1000 bytes and KiB means 1024, and tools mix them f
bigev [note] quantity #4: the abbreviation m can mean metre or minute depending on con
bigev [note] quantity #5: dimensionless ratios still need a stated base to compare
bigev [pass] quantity #6: US customary and imperial gallons differ by about 20 percent
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Flags only, no config file. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
