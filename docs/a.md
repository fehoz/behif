# vigum

vigum validates monetary amounts for cents sort and reports problems in a stable, sortable format.

Cents sort checks for monetary amounts (python, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## The problem

Floating-point arithmetic cannot represent most decimal cents exactly. That alone justifies a check. Add the fact that splitting an amount three ways must place the leftover cent somewhere.

## Setup

```sh
pip install git+https://github.com/fehoz/behif
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m vigum sample.money
```

From code:

```python
from main import run

code = run(["--stop", "sample.money"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--stop` | halt after the first failing check |
| `--no-output` | only the exit status matters |
| `--first N` | check only the first N amounts |

## Checks

- Rounding rules (half-even vs half-up) change totals.
- ISO 4217 codes change when currencies are redenominated.
- A symbol like $ is shared by many currencies.
- Currencies have different minor units: JPY has none, KWD has three.

## Common questions

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Large inputs?**
It reads amounts incrementally, so memory use stays low.

**Does it touch the original monetary amounts?**
Never. Fixes, if requested, go to a new file.


## Not supported

Pathological inputs may be slow; correctness wins.

## Reporting issues

Open an issue with the smallest amount that shows the problem.

## Reference

Floating-point arithmetic cannot represent most decimal cents exactly. Splitting an amount three ways must place the leftover cent somewhere. Rounding rules (half-even vs half-up) change totals. ISO 4217 codes change when currencies are redenominated. A symbol like $ is shared by many currencies. Currencies have different minor units: JPY has none, KWD has three.

## Example run

```
[FIXABLE] vigum amount=1 floating-point arithmetic cannot represent most decimal cent
[WARN] vigum amount=2 splitting an amount three ways must place the leftover cent 
[FIXABLE] vigum amount=3 rounding rules (half-even vs half-up) change totals
[OK] vigum amount=4 ISO 4217 codes change when currencies are redenominated
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Everything is a command-line option. Results on stdout, errors on stderr. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

vigum only handles cents sort for monetary amounts. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
