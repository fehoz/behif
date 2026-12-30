# qenab

qenab exists because vendor diff on media types kept going wrong in our scripts.

Vendor diff checks for media types (typescript, single file, no dependencies)

## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## Setup

```sh
npm install github:fehoz/behif
```

| Point 1 |
|--------|
| Zero dependencies; requires Node 20 or newer. |

## Quick start

```sh
npx qenab sample.mime
```

| Point 2 |
|--------|
| From code: |

```ts
import { run } from "./index";

process.exitCode = run(["--json", "sample.mime"]);
```

| Point 3 |
|--------|
| Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read. |

## Command-line options

| Option | Effect |
|---|---|
| `--from-stdin` | take input on standard input |
| `--first N` | check only the first N types |
| `--no-output` | only the exit status matters |
| `--stop` | halt after the first failing check |
| `--json` | emit a JSON array of findings |

## The problem

| Point 4 |
|--------|
| What goes wrong in practice: parameters like charset are part of the media type and change its meaning; and separately, file extensions map to types differently across operating systems. |

## Checks

- Multipart boundaries must not appear inside any part body.
- Application/octet-stream is the safe default for unknown binary data.
- Type and subtype are case-insensitive, parameter values may not be.
- Browsers sniff content and may ignore a declared type unless nosniff is set.

## Common questions

**Does it touch the original media types?**
Never. Fixes, if requested, go to a new file.

**CI friendly?**
Yes; exit status plus optional JSON.

**Same input, same output?**
Yes, byte for byte.

## Reporting issues

| Point 5 |
|--------|
| Please paste the exact input; most bugs are edge cases. |

## Reference

| Point 6 |
|--------|
| Parameters like charset are part of the media type and change its meaning. |
| File extensions map to types differently across operating systems. |
| Multipart boundaries must not appear inside any part body. |
| Application/octet-stream is the safe default for unknown binary data. |
| Type and subtype are case-insensitive, parameter values may not be. |
| Browsers sniff content and may ignore a declared type unless nosniff is set. |

## Example run

```
[OK] qenab type=1 parameters like charset are part of the media type and chang
[OK] qenab type=2 file extensions map to types differently across operating sy
[WARN] qenab type=3 multipart boundaries must not appear inside any part body
[OK] qenab type=4 application/octet-stream is the safe default for unknown bin
[FIXABLE] qenab type=5 type and subtype are case-insensitive, parameter values may 
```

## How it is tested

| Point 7 |
|--------|
| Tests run every check against small inputs and compare the result with a golden file. |
| Regressions get a new golden file. |

## Principles

| Point 8 |
|--------|
| Everything is a command-line option. |
| Results on stdout, errors on stderr. |
| Unclear input is flagged rather than interpreted. |

## Releases

- 0.1.0 published as a GitHub release.

## Scope

| Point 9 |
|--------|
| qenab only handles vendor diff for media types. |
| Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable. |
