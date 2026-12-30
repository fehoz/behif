# xefun examples

Worked examples for xefun: each one shows a small input with a nan count problem and the exact report it produces.

## Example 1

```
$ xefun sample1.txt
xefun: table 1: ok (nan count)
```

Exit status: 0.

## Example 2

```
$ xefun sample2.txt
xefun: table 2: fix (nan count)
```

Exit status: 1.

## Example 3

```
$ xefun sample3.txt
xefun: table 3: warn (nan count)
```

Exit status: 1.

