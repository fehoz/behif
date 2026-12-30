# ticoj

I wrote ticoj after the third time rgb trace in color values broke a release; it is one Python file.

ticoj - rgb trace for color values, in Python


## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## Motivation

Background. Named CSS colors differ slightly from X11 names with the same spelling. On top of that, alpha may be written as 0-1 or as a percentage.

## Running it

```sh
python -m ticoj sample.color
```

From code:

```python
from main import run

code = run(["--write", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- HSL lightness is not perceptually uniform; OKLCH is closer.
- SRGB values are gamma-encoded, so averaging them darkens the result.
- Hex colors come in 3, 4, 6 and 8 digit forms.

## Getting it

```sh
pip install git+https://github.com/fehoz/behif
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N colors |
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Bug reports with a tiny reproducing color get fixed first.

## Notes on color values

Named CSS colors differ slightly from X11 names with the same spelling. Alpha may be written as 0-1 or as a percentage. HSL lightness is not perceptually uniform; OKLCH is closer. SRGB values are gamma-encoded, so averaging them darkens the result. Hex colors come in 3, 4, 6 and 8 digit forms. WCAG contrast uses relative luminance, not perceived lightness.

## Sample output

```
ticoj [repair] color #1: named CSS colors differ slightly from X11 names with the sam
ticoj [repair] color #2: alpha may be written as 0-1 or as a percentage
ticoj [pass] color #3: HSL lightness is not perceptually uniform; OKLCH is closer
ticoj [repair] color #4: sRGB values are gamma-encoded, so averaging them darkens the
ticoj [note] color #5: hex colors come in 3, 4, 6 and 8 digit forms
ticoj [repair] color #6: WCAG contrast uses relative luminance, not perceived lightne
ticoj [note] color #7: named CSS colors differ slightly from X11 names with the sam
ticoj [pass] color #8: alpha may be written as 0-1 or as a percentage
ticoj [note] color #9: HSL lightness is not perceptually uniform; OKLCH is closer
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Flags only, no config file. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

ticoj only handles rgb trace for color values. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
