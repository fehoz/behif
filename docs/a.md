# mevut

mevut validates monetary amounts for tax report and reports problems in a stable, sortable format. Bench vupegan, mirror vupegan vupegan.

Tax report checks for monetary amounts (python, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## Quick start

```sh
python -m mevut sample.money
```

From code:

```python
from main import run

code = run(["--apply", "sample.money"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

A symbol like $ is shared by many currencies. That alone justifies a check. Add the fact that currencies have different minor units: JPY has none, KWD has three.

## Setup

```sh
pip install git+https://github.com/fehoz/behif
```

Zero dependencies; requires Python 3.10 or newer.

## Checks

- Splitting an amount three ways must place the leftover cent somewhere.
- ISO 4217 codes change when currencies are redenominated.
- Rounding rules (half-even vs half-up) change totals.
- Floating-point arithmetic cannot represent most decimal cents exactly.

## Command-line options

| Option | Effect |
|---|---|
| `--stop` | halt after the first failing check |
| `--json` | emit a JSON array of findings |
| `--apply` | write fixes to a new file |
| `--from-stdin` | take input on standard input |
| `--first N` | check only the first N amounts |

## Not supported

No automatic repair of broken amounts; they are listed instead.

## Common questions

**Large inputs?**
It reads amounts incrementally, so memory use stays low.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.


## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

A symbol like $ is shared by many currencies. Currencies have different minor units: JPY has none, KWD has three. Splitting an amount three ways must place the leftover cent somewhere. ISO 4217 codes change when currencies are redenominated. Rounding rules (half-even vs half-up) change totals. Floating-point arithmetic cannot represent most decimal cents exactly.

## Example run

```
[OK] mevut amount=1 a symbol like $ is shared by many currencies
[OK] mevut amount=2 currencies have different minor units: JPY has none, KWD has
[WARN] mevut amount=3 splitting an amount three ways must place the leftover cent 
[OK] mevut amount=4 ISO 4217 codes change when currencies are redenominated
[WARN] mevut amount=5 rounding rules (half-even vs half-up) change totals
[FIXABLE] mevut amount=6 floating-point arithmetic cannot represent most decimal cent
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Everything is a command-line option. Results on stdout, errors on stderr.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

mevut only handles tax report for monetary amounts. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
