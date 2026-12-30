# woxam

woxam exists because multipart diff on media types kept going wrong in our scripts.

Multipart diff checks for media types (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## Setup

```sh
npm install github:fehoz/behif
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx woxam sample.mime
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
| `--stop` | halt after the first failing check |
| `--from-stdin` | take input on standard input |

## The problem

Parameters like charset are part of the media type and change its meaning. That alone justifies a check. Add the fact that file extensions map to types differently across operating systems.

## Checks

- Multipart boundaries must not appear inside any part body.
- Application/octet-stream is the safe default for unknown binary data.
- Type and subtype are case-insensitive, parameter values may not be.
- Browsers sniff content and may ignore a declared type unless nosniff is set.

## Common questions

**Does it touch the original media types?**
Never. Fixes, if requested, go to a new file.

**Large inputs?**
It reads types incrementally, so memory use stays low.


## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

Parameters like charset are part of the media type and change its meaning. File extensions map to types differently across operating systems. Multipart boundaries must not appear inside any part body. Application/octet-stream is the safe default for unknown binary data. Type and subtype are case-insensitive, parameter values may not be. Browsers sniff content and may ignore a declared type unless nosniff is set.

## Example run

```
[OK] woxam type=1 parameters like charset are part of the media type and chang
[FIXABLE] woxam type=2 file extensions map to types differently across operating sy
[OK] woxam type=3 multipart boundaries must not appear inside any part body
[OK] woxam type=4 application/octet-stream is the safe default for unknown bin
[FIXABLE] woxam type=5 type and subtype are case-insensitive, parameter values may 
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Results on stdout, errors on stderr. Unclear input is flagged rather than interpreted.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

woxam only handles multipart diff for media types. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
