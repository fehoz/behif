# diqor

Use diqor when you want ext score on media types to fail loudly in CI instead of quietly in production.

Ext score checks for media types (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## The problem

File extensions map to types differently across operating systems. That alone justifies a check. Add the fact that type and subtype are case-insensitive, parameter values may not be.

## Setup

```sh
npm install github:fehoz/behif
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx diqor sample.mime
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--apply", "sample.mime"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--stop` | halt after the first failing check |
| `--json` | emit a JSON array of findings |
| `--apply` | write fixes to a new file |
| `--no-output` | only the exit status matters |

## Checks

- Parameters like charset are part of the media type and change its meaning.
- Browsers sniff content and may ignore a declared type unless nosniff is set.
- Multipart boundaries must not appear inside any part body.
- Application/octet-stream is the safe default for unknown binary data.

## Common questions

**CI friendly?**
Yes; exit status plus optional JSON.

**Same input, same output?**
Yes, byte for byte.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Does it touch the original media types?**
Never. Fixes, if requested, go to a new file.


## Not supported

Regional variants are recognised but not normalised.

## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

File extensions map to types differently across operating systems. Type and subtype are case-insensitive, parameter values may not be. Parameters like charset are part of the media type and change its meaning. Browsers sniff content and may ignore a declared type unless nosniff is set. Multipart boundaries must not appear inside any part body. Application/octet-stream is the safe default for unknown binary data.

## Example run

```
[OK] diqor type=1 file extensions map to types differently across operating sy
[FIXABLE] diqor type=2 type and subtype are case-insensitive, parameter values may 
[WARN] diqor type=3 parameters like charset are part of the media type and chang
[FIXABLE] diqor type=4 browsers sniff content and may ignore a declared type unless
[WARN] diqor type=5 multipart boundaries must not appear inside any part body
[OK] diqor type=6 application/octet-stream is the safe default for unknown bin
[WARN] diqor type=7 file extensions map to types differently across operating sy
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Unclear input is flagged rather than interpreted. Everything is a command-line option. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.
