# zegun

zegun exists because dotdot summary on file paths kept going wrong in our scripts.

Dotdot summary checks for file paths (python, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## The problem

What goes wrong in practice: Unicode file names may be stored in NFC or NFD depending on the OS; and separately, reserved names like CON and NUL cannot be files on Windows.

## Quick start

```sh
python -m zegun sample.path
```

From code:

```python
from main import run

code = run(["--stop", "sample.path"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- Path length limits differ between systems and APIs.
- Case-insensitive file systems make Readme.md and README.md collide.
- Windows accepts both slashes but some APIs only one.
- Symlinks can make two different paths point to one file.

## Setup

```sh
pip install git+https://github.com/fehoz/behif
```

Zero dependencies; requires Python 3.10 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--apply` | write fixes to a new file |
| `--no-output` | only the exit status matters |
| `--first N` | check only the first N paths |
| `--stop` | halt after the first failing check |

## Not supported

No automatic repair of broken paths; they are listed instead.

## Reporting issues

Open an issue with the smallest path that shows the problem.

## Reference

Unicode file names may be stored in NFC or NFD depending on the OS. Reserved names like CON and NUL cannot be files on Windows. Path length limits differ between systems and APIs. Case-insensitive file systems make Readme.md and README.md collide. Windows accepts both slashes but some APIs only one. Symlinks can make two different paths point to one file.

## Example run

```
[OK] zegun path=1 Unicode file names may be stored in NFC or NFD depending on 
[WARN] zegun path=2 reserved names like CON and NUL cannot be files on Windows
[OK] zegun path=3 path length limits differ between systems and APIs
[OK] zegun path=4 case-insensitive file systems make Readme.md and README.md c
[WARN] zegun path=5 Windows accepts both slashes but some APIs only one
[FIXABLE] zegun path=6 symlinks can make two different paths point to one file
[FIXABLE] zegun path=7 Unicode file names may be stored in NFC or NFD depending on 
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Unclear input is flagged rather than interpreted. Everything is a command-line option. Stable ordering of results.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

zegun only handles dotdot summary for file paths. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.

## See also

- <https://semver.org/>
- <https://toml.io/>
- <https://yaml.org/>
- <https://json.org/>
- <https://commonmark.org/>
- <https://editorconfig.org/>
- <https://nodejs.org/api/>
- <https://docs.npmjs.com/>
- <https://tc39.es/>
- <https://www.sqlite.org/>
- <https://docs.python.org/3/>
- <https://peps.python.org/>
- <https://url.spec.whatwg.org/>
- <https://html.spec.whatwg.org/>
- <https://json-schema.org/>
- <https://www.unicode.org/>
- <https://www.iana.org/>
- <https://www.ietf.org/>
- <https://www.w3.org/TR/>
- <https://pypi.org/>
- <https://www.npmjs.com/>
- <https://deno.land/>
- <https://bun.sh/>
- <https://go.dev/doc/>
- <https://www.rust-lang.org/>
- <https://jsonlines.org/>
- <https://ndjson.org/>
- <https://spdx.org/licenses/>
- <https://keepachangelog.com/>
- <https://www.typescriptlang.org/>
