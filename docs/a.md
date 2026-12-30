# cokop

I wrote cokop after the third time hex scan in color values broke a release; it is one Python file.

cokop - hex scan for color values, in Python


## Running it

```sh
python -m cokop sample.color
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

Background. HSL lightness is not perceptually uniform; OKLCH is closer. On top of that, sRGB values are gamma-encoded, so averaging them darkens the result.

## Getting it

```sh
pip install git+https://github.com/fehoz/behif
```

Single file, standard library only. Works on Python 3.10 or newer.

## What it catches

- WCAG contrast uses relative luminance, not perceived lightness.
- Named CSS colors differ slightly from X11 names with the same spelling.
- Alpha may be written as 0-1 or as a percentage.
- Hex colors come in 3, 4, 6 and 8 digit forms.

## Known gaps

Speed is secondary to correct, repeatable results.

## Notes on color values

HSL lightness is not perceptually uniform; OKLCH is closer. SRGB values are gamma-encoded, so averaging them darkens the result. WCAG contrast uses relative luminance, not perceived lightness. Named CSS colors differ slightly from X11 names with the same spelling. Alpha may be written as 0-1 or as a percentage. Hex colors come in 3, 4, 6 and 8 digit forms.

## Sample output

```
cokop [pass] color #1: HSL lightness is not perceptually uniform; OKLCH is closer
cokop [pass] color #2: sRGB values are gamma-encoded, so averaging them darkens the
cokop [note] color #3: WCAG contrast uses relative luminance, not perceived lightne
cokop [repair] color #4: named CSS colors differ slightly from X11 names with the sam
cokop [pass] color #5: alpha may be written as 0-1 or as a percentage
```

## Choices made

Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen.
