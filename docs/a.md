# vimat

vimat validates monetary amounts for invoice lint and reports problems in a stable, sortable format.

Invoice lint checks for monetary amounts (python, single file, no dependencies)

## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## Setup

```sh
pip install git+https://github.com/fehoz/behif
```

| Point 1 |
|--------|
| Zero dependencies; requires Python 3.10 or newer. |

## Quick start

```sh
python -m vimat sample.money
```

| Point 2 |
|--------|
| From code: |

```python
from main import run

code = run(["--json", "sample.money"])
raise SystemExit(code)
```

| Point 3 |
|--------|
| Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read. |

## Command-line options

| Option | Effect |
|---|---|
| `--first N` | check only the first N amounts |
| `--stop` | halt after the first failing check |
| `--from-stdin` | take input on standard input |
| `--no-output` | only the exit status matters |
| `--apply` | write fixes to a new file |

## The problem

| Point 4 |
|--------|
| What goes wrong in practice: floating-point arithmetic cannot represent most decimal cents exactly; and separately, currencies have different minor units: JPY has none, KWD has three. |

## Checks

- Rounding rules (half-even vs half-up) change totals.
- Splitting an amount three ways must place the leftover cent somewhere.
- ISO 4217 codes change when currencies are redenominated.
- A symbol like $ is shared by many currencies.

## Common questions

**Large inputs?**
It reads amounts incrementally, so memory use stays low.

**Does it touch the original monetary amounts?**
Never. Fixes, if requested, go to a new file.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

## Reporting issues

| Point 5 |
|--------|
| Pull requests should add a test that fails before the fix. |

## Reference

| Point 6 |
|--------|
| Floating-point arithmetic cannot represent most decimal cents exactly. |
| Currencies have different minor units: JPY has none, KWD has three. |
| Rounding rules (half-even vs half-up) change totals. |
| Splitting an amount three ways must place the leftover cent somewhere. |
| ISO 4217 codes change when currencies are redenominated. |
| A symbol like $ is shared by many currencies. |

## Example run

```
[WARN] vimat amount=1 floating-point arithmetic cannot represent most decimal cent
[FIXABLE] vimat amount=2 currencies have different minor units: JPY has none, KWD has
[FIXABLE] vimat amount=3 rounding rules (half-even vs half-up) change totals
[WARN] vimat amount=4 splitting an amount three ways must place the leftover cent 
[WARN] vimat amount=5 ISO 4217 codes change when currencies are redenominated
[WARN] vimat amount=6 a symbol like $ is shared by many currencies
```

## How it is tested

| Point 7 |
|--------|
| Tests run every check against small inputs and compare the result with a golden file. |
| Regressions get a new golden file. |

## Principles

| Point 8 |
|--------|
| Fails closed; options open it up. |
| Stable ordering of results. |
| Results on stdout, errors on stderr. |

## Releases

- 0.1.0 published as a GitHub release.

## Scope

| Point 9 |
|--------|
| vimat only handles invoice lint for monetary amounts. |
| Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable. |
