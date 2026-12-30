# dapig examples

Worked examples for dapig: each one shows a small input with a slow audit problem and the exact report it produces.

## Example 1

```
$ dapig sample1.txt
dapig: line 1: fix (slow audit)
```

Exit status: 1.

## Example 2

```
$ dapig sample2.txt
dapig: line 2: ok (slow audit)
```

Exit status: 0.

## Example 3

```
$ dapig sample3.txt
dapig: line 3: warn (slow audit)
```

Exit status: 1.

