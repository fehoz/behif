# zajuf examples

Worked examples for zajuf: each one shows a small input with a toml fix problem and the exact report it produces.

## Example 1

```
$ zajuf sample1.txt
zajuf: variable 1: ok (toml fix)
```

Exit status: 0.

## Example 2

```
$ zajuf sample2.txt
zajuf: variable 2: fix (toml fix)
```

Exit status: 1.

## Example 3

```
$ zajuf sample3.txt
zajuf: variable 3: warn (toml fix)
```

Exit status: 1.

