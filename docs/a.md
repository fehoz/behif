# fucet

fucet validates media types for charset report and reports problems in a stable, sortable format. It answers in 46 ms.

Charset report checks for media types (typescript, single file, no dependencies)

## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## Setup

```sh
npm install github:fehoz/behif
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx fucet sample.mime
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--stop", "sample.mime"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--from-stdin` | take input on standard input |
| `--json` | emit a JSON array of findings |
| `--first N` | check only the first N types |

## The problem

Edge cases drive this project. Example one: application/octet-stream is the safe default for unknown binary data. Example two: browsers sniff content and may ignore a declared type unless nosniff is set.

## Checks

- Type and subtype are case-insensitive, parameter values may not be.
- Multipart boundaries must not appear inside any part body.
- File extensions map to types differently across operating systems.
- Parameters like charset are part of the media type and change its meaning.

## Common questions

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Large inputs?**
It reads types incrementally, so memory use stays low.

## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

Application/octet-stream is the safe default for unknown binary data. Browsers sniff content and may ignore a declared type unless nosniff is set. Type and subtype are case-insensitive, parameter values may not be. Multipart boundaries must not appear inside any part body. File extensions map to types differently across operating systems. Parameters like charset are part of the media type and change its meaning.

## Example run

```
[FIXABLE] fucet type=1 application/octet-stream is the safe default for unknown bin
[FIXABLE] fucet type=2 browsers sniff content and may ignore a declared type unless
[FIXABLE] fucet type=3 type and subtype are case-insensitive, parameter values may 
[WARN] fucet type=4 multipart boundaries must not appear inside any part body
[WARN] fucet type=5 file extensions map to types differently across operating sy
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Everything is a command-line option. Results on stdout, errors on stderr. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

fucet only handles charset report for media types. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
