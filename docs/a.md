# xojox

Broken releases caused by rgb stats in color values pushed me, on the third occasion, to write xojox as a lone Python script.

The tool xojox performs rgb stats on values describing color, and Python is its language.


## Handy addresses

- Grab versions from [Releases](https://github.com/fehoz/behif/releases); the [wiki](https://github.com/fehoz/behif/wiki) holds notes

## The reason behind it

In brief, opacity can be expressed either on a 0-1 scale or in percent. A further snag is that the L in HSL does not track how bright things look, whereas OKLCH comes nearer.

## Trying it out

```sh
python -m xojox sample.color
```

Inside Python code:

```python
from main import run

code = run(["--write", "sample.color"])
raise SystemExit(code)
```

Status 0 reports no problem, status 1 reports findings, and status 2 reports that the input was unreadable.

## Mistakes it catches

- Some color keywords in CSS do not quite equal the identically spelled X11 entries.
- Since sRGB numbers carry a gamma curve, a plain average of them comes out too dark.
- A hex color may be written with three, four, six or eight characters.
- The contrast formula from WCAG is built on relative luminance and not on how light something seems.

## Set up

```sh
pip install git+https://github.com/fehoz/behif
```

It ships as one file, leans on nothing beyond the standard library, and requires Python 3.10+.

## Runtime switches

| Switch | Result |
|---|---|
| `--write` | produces a mended duplicate called <input>.fixed |
| `--format ndjson` | gives a JSON record on its own line for each issue |
| `--limit N` | checks no more than the first N entries |

## Where it falls short

Popular notations are handled, while unusual ones are labelled as unknown.

## Lend a hand

A report with a very small color sample that shows the fault jumps to the front of the queue.

## Color facts

Transparency shows up as a fraction in some files and a percent sign in others. Equal HSL lightness can look quite unequal to the eye, and OKLCH does better. Do not assume that a CSS name and an X11 name give one shade. Blending gamma-encoded channels directly loses brightness. Short and long hexadecimal forms are both legal, with or without alpha digits. Accessibility ratios rely on luminance measurements.

## How output looks

```
xojox [repair] color #1: alpha may be written as 0-1 or as a percentage
xojox [repair] color #2: HSL lightness is not perceptually uniform; OKLCH is closer
xojox [note] color #3: named CSS colors differ slightly from X11 names with the sam
xojox [note] color #4: sRGB values are gamma-encoded, so averaging them darkens the
xojox [repair] color #5: hex colors come in 3, 4, 6 and 8 digit forms
xojox [pass] color #6: WCAG contrast uses relative luminance, not perceived lightne
xojox [note] color #7: alpha may be written as 0-1 or as a percentage
```

## Testing

A fixture for each rule lives in tests/ beside its expected report, and these are matched exactly by the runner. New fixtures accompany bug fixes.

## Judgement calls

The defaults are tight, and switches can relax them. Reports travel over stdout while diagnostics use stderr. Ambiguous input gets mentioned openly and is never guessed at.

## Versions

- Everything began with the v0.1.0 tag.

## Out of bounds

Only rgb stats on color values falls within xojox. Tasks such as format conversion or unrelated cleanup are handed to other programs, so what you read remains short and predictable.

## Where things stand

Although new, the project sees daily use. You can find every version with its notes on the releases page, and the changelog file repeats that text.
