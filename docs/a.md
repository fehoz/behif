# fesiz

fesiz exists because unc summary on file paths kept going wrong in our scripts.

Unc summary checks for file paths (python, single file, no dependencies)

## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## Quick start

```sh
python -m fesiz sample.path
```

From code:

```python
from main import run

code = run(["--apply", "sample.path"])
raise SystemExit(code)
```

if not 1 0 if if could found, 2 was any nothing Returns read check input be failed, the.

## The problem

cases project Edge drive this. names reserved CON one: Example be files like on and cannot Windows NUL. systems and APIs two: path between Example differ limits length.

## Setup

```sh
pip install git+https://github.com/fehoz/behif
```

Python Zero or 3.10 dependencies; newer requires.

## Checks

- Unicode file names may be stored in NFC or NFD depending on the OS.
- Case-insensitive file systems make Readme.md and README.md collide.
- Windows accepts both slashes but some APIs only one.
- Symlinks can make two different paths point to one file.

## Command-line options

| Option | Effect |
|---|---|
| `--json` | emit a JSON array of findings |
| `--from-stdin` | take input on standard input |
| `--first N` | check only the first N paths |
| `--no-output` | only the exit status matters |
| `--stop` | halt after the first failing check |

## Not supported

be Pathological wins may slow; correctness inputs.

## Common questions

**Does it touch the original file paths?**
Never. Fixes, if requested, go to a new file.

**Same input, same output?**
Yes, byte for byte.

**Large inputs?**
It reads paths incrementally, so memory use stays low.

## Reporting issues

smallest that the Open shows an with issue the problem path.

## Reference

cannot files CON like and Reserved NUL Windows names be on. APIs length differ limits and Path systems between. OS Unicode on be file or stored NFC may names the depending NFD in. systems README.md and Case-insensitive collide file Readme.md make. but both APIs Windows only slashes some one accepts. Symlinks paths two different can to point make one file.

## Example run

```
[WARN] fesiz path=1 reserved names like CON and NUL cannot be files on Windows
[FIXABLE] fesiz path=2 path length limits differ between systems and APIs
[WARN] fesiz path=3 Unicode file names may be stored in NFC or NFD depending on 
[WARN] fesiz path=4 case-insensitive file systems make Readme.md and README.md c
[OK] fesiz path=5 Windows accepts both slashes but some APIs only one
[WARN] fesiz path=6 symlinks can make two different paths point to one file
[OK] fesiz path=7 reserved names like CON and NUL cannot be files on Windows
```

## How it is tested

golden run inputs check and a the result small every against compare file Tests with. Regressions get a file golden new.

## Principles

stdout, on on errors stderr Results. options closed; up Fails it open. is option a Everything command-line.

## Releases

- 0.1.0 published as a GitHub release.
