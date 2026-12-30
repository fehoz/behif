# sizut

sizut validates media types for boundary stats and reports problems in a stable, sortable format.

Boundary stats checks for media types (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## Setup

```sh
npm install github:fehoz/behif
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx sizut sample.mime
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--json", "sample.mime"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--apply` | write fixes to a new file |
| `--json` | emit a JSON array of findings |
| `--from-stdin` | take input on standard input |
| `--first N` | check only the first N types |
| `--no-output` | only the exit status matters |

## The problem

Edge cases drive this project. Example one: parameters like charset are part of the media type and change its meaning. Example two: browsers sniff content and may ignore a declared type unless nosniff is set.

## Checks

- Application/octet-stream is the safe default for unknown binary data.
- File extensions map to types differently across operating systems.
- Type and subtype are case-insensitive, parameter values may not be.
- Multipart boundaries must not appear inside any part body.

## Common questions

**CI friendly?**
Yes; exit status plus optional JSON.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.


## Reporting issues

Open an issue with the smallest type that shows the problem.

## Reference

Parameters like charset are part of the media type and change its meaning. Browsers sniff content and may ignore a declared type unless nosniff is set. Application/octet-stream is the safe default for unknown binary data. File extensions map to types differently across operating systems. Type and subtype are case-insensitive, parameter values may not be. Multipart boundaries must not appear inside any part body.

## Example run

```
[OK] sizut type=1 parameters like charset are part of the media type and chang
[OK] sizut type=2 browsers sniff content and may ignore a declared type unless
[FIXABLE] sizut type=3 application/octet-stream is the safe default for unknown bin
[OK] sizut type=4 file extensions map to types differently across operating sy
[FIXABLE] sizut type=5 type and subtype are case-insensitive, parameter values may 
[WARN] sizut type=6 multipart boundaries must not appear inside any part body
[OK] sizut type=7 parameters like charset are part of the media type and chang
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Fails closed; options open it up. Everything is a command-line option. Stable ordering of results.

## Releases

- 0.1.0 published as a GitHub release.
