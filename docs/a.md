# lezon

Use lezon when you want multipart count on media types to fail loudly in CI instead of quietly in production.

Multipart count checks for media types (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## The problem

What goes wrong in practice: browsers sniff content and may ignore a declared type unless nosniff is set; and separately, multipart boundaries must not appear inside any part body.

## Setup

```sh
npm install github:fehoz/behif
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx lezon sample.mime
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
| `--json` | emit a JSON array of findings |
| `--no-output` | only the exit status matters |
| `--from-stdin` | take input on standard input |
| `--apply` | write fixes to a new file |

## Checks

- Type and subtype are case-insensitive, parameter values may not be.
- Parameters like charset are part of the media type and change its meaning.
- File extensions map to types differently across operating systems.

## Common questions

**Same input, same output?**
Yes, byte for byte.

**Large inputs?**
It reads types incrementally, so memory use stays low.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**CI friendly?**
Yes; exit status plus optional JSON.


## Not supported

Pathological inputs may be slow; correctness wins.

## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

Browsers sniff content and may ignore a declared type unless nosniff is set. Multipart boundaries must not appear inside any part body. Type and subtype are case-insensitive, parameter values may not be. Parameters like charset are part of the media type and change its meaning. File extensions map to types differently across operating systems. Application/octet-stream is the safe default for unknown binary data.

## Example run

```
[WARN] lezon type=1 browsers sniff content and may ignore a declared type unless
[OK] lezon type=2 multipart boundaries must not appear inside any part body
[OK] lezon type=3 type and subtype are case-insensitive, parameter values may 
[FIXABLE] lezon type=4 parameters like charset are part of the media type and chang
[FIXABLE] lezon type=5 file extensions map to types differently across operating sy
[WARN] lezon type=6 application/octet-stream is the safe default for unknown bin
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Fails closed; options open it up. Results on stdout, errors on stderr. Everything is a command-line option.

## Releases

- 0.1.0 published as a GitHub release.
