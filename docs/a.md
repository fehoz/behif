# moruj

moruj handles gray map for color values with no configuration and no third-party packages.

moruj - gray map for color values, in Python


## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## Motivation

Background. WCAG contrast uses relative luminance, not perceived lightness. On top of that, sRGB values are gamma-encoded, so averaging them darkens the result.

## Running it

```sh
python -m moruj sample.color
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- HSL lightness is not perceptually uniform; OKLCH is closer.
- Hex colors come in 3, 4, 6 and 8 digit forms.
- Alpha may be written as 0-1 or as a percentage.

## Getting it

```sh
pip install git+https://github.com/fehoz/behif
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on color values

WCAG contrast uses relative luminance, not perceived lightness. SRGB values are gamma-encoded, so averaging them darkens the result. HSL lightness is not perceptually uniform; OKLCH is closer. Hex colors come in 3, 4, 6 and 8 digit forms. Alpha may be written as 0-1 or as a percentage. Named CSS colors differ slightly from X11 names with the same spelling.

## Sample output

```
moruj [pass] color #1: WCAG contrast uses relative luminance, not perceived lightne
moruj [pass] color #2: sRGB values are gamma-encoded, so averaging them darkens the
moruj [note] color #3: HSL lightness is not perceptually uniform; OKLCH is closer
moruj [pass] color #4: hex colors come in 3, 4, 6 and 8 digit forms
moruj [repair] color #5: alpha may be written as 0-1 or as a percentage
moruj [pass] color #6: named CSS colors differ slightly from X11 names with the sam
moruj [note] color #7: WCAG contrast uses relative luminance, not perceived lightne
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

moruj only handles gray map for color values. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.

## Support

Open an issue with the smallest color that shows the problem, the exact command you ran and the output you expected. Reports with a failing input are fixed first.
