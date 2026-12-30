# qiroc

qiroc exists because boundary watch on media types kept going wrong in our scripts.

Boundary watch checks for media types (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## The problem

What goes wrong in practice: parameters like charset are part of the media type and change its meaning; and separately, application/octet-stream is the safe default for unknown binary data.

## Quick start

```sh
npx qiroc sample.mime
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--apply", "sample.mime"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- Multipart boundaries must not appear inside any part body.
- File extensions map to types differently across operating systems.
- Type and subtype are case-insensitive, parameter values may not be.

## Setup

```sh
npm install github:fehoz/behif
```

Zero dependencies; requires Node 20 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--no-output` | only the exit status matters |
| `--from-stdin` | take input on standard input |
| `--json` | emit a JSON array of findings |

## Not supported

Pathological inputs may be slow; correctness wins.

## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

Parameters like charset are part of the media type and change its meaning. Application/octet-stream is the safe default for unknown binary data. Multipart boundaries must not appear inside any part body. File extensions map to types differently across operating systems. Type and subtype are case-insensitive, parameter values may not be. Browsers sniff content and may ignore a declared type unless nosniff is set.

## Example run

```
[WARN] qiroc type=1 parameters like charset are part of the media type and chang
[WARN] qiroc type=2 application/octet-stream is the safe default for unknown bin
[WARN] qiroc type=3 multipart boundaries must not appear inside any part body
[WARN] qiroc type=4 file extensions map to types differently across operating sy
[FIXABLE] qiroc type=5 type and subtype are case-insensitive, parameter values may 
[OK] qiroc type=6 browsers sniff content and may ignore a declared type unless
[WARN] qiroc type=7 parameters like charset are part of the media type and chang
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Everything is a command-line option. Fails closed; options open it up. Results on stdout, errors on stderr.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

qiroc only handles boundary watch for media types. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
