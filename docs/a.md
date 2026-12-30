# zawiw

With zawiw you can vet file paths for hidden sort, and whatever goes wrong is listed in a consistent layout that can be sorted.

It is one Python file without dependencies, built to run hidden sort checks on paths.


## Where to look

- Downloads sit under [Releases](https://github.com/fehoz/behif/releases), with documentation in the [wiki](https://github.com/fehoz/behif/wiki)

## First run

```sh
python -m zawiw sample.path
```

Calling it inside a program:

```python
from main import run

code = run(["--apply", "sample.path"])
raise SystemExit(code)
```

A result of 0 signals a clean pass, 1 signals that at least one check did not succeed, and 2 signals unreadable input.

## What makes this hard

Depending on the operating system, a Unicode filename might be saved in composed (NFC) or decomposed (NFD) form, which is reason enough to test for it. On top of this, the maximum path length is not the same across every system or API.

## Installing

```sh
pip install git+https://github.com/fehoz/behif
```

Nothing else gets pulled in; you only need Python 3.10 or later.

## Problems it looks for

- On a volume that ignores letter case, Readme.md clashes with README.md.
- Both slash styles work on Windows, although certain APIs take just one.
- One file can be reached through two separate paths when a symlink is involved.

## Switches for the terminal

| Switch | Behavior |
|---|---|
| `--stop` | quit as soon as one check fails |
| `--json` | print what was found in a JSON list |
| `--no-output` | stay silent because the exit value is all you want |
| `--first N` | limit the run to the leading N entries |

## Outside its reach

It can tell that a regional variant is present, yet it leaves that variant unnormalised.

## Things people ask

**Can it cope with a huge list?**
Yes, since paths are consumed a few at a time and the memory footprint remains small.

**What keeps it from being a big framework?**
The aim is something you can copy into your own script and not inherit a chain of packages.

**Are my real paths ever altered?**
No. When you ask for corrections, they are written to a separate new file.


## Filing a bug

Include the input exactly as you had it, because unusual corner cases cause the majority of failures.

## Background facts

A single visible name can have NFC bytes on one platform and NFD bytes on another. How long a path may grow varies by API as well as by system. Where case is disregarded, two spellings of a readme cannot live side by side. Some Windows interfaces reject one of the two separators. Symbolic links let distinct routes arrive at an identical target. Device words such as CON or NUL are off limits as Windows filenames.

## A sample session

```
[FIXABLE] zawiw path=1 Unicode file names may be stored in NFC or NFD depending on 
[FIXABLE] zawiw path=2 path length limits differ between systems and APIs
[OK] zawiw path=3 case-insensitive file systems make Readme.md and README.md c
[FIXABLE] zawiw path=4 Windows accepts both slashes but some APIs only one
[WARN] zawiw path=5 symlinks can make two different paths point to one file
[FIXABLE] zawiw path=6 reserved names like CON and NUL cannot be files on Windows
```

## Quality checks

Each rule is exercised on tiny inputs, and the output is matched against a stored golden file. When a regression turns up, another golden file is added.

## Guiding ideas

Findings are printed to standard output while failures of the tool go to standard error. Anything ambiguous gets marked, and the program will not guess its meaning. All behavior is chosen through flags.

## Version history

- Version 0.1.0 went out as a release on GitHub.

## Where it stops

The job of zawiw is limited to hidden sort on file paths. Format conversion, unrelated repairs and similar chores belong to different programs, which keeps reports brief and unsurprising.
