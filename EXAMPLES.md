# birah examples

Worked examples for birah: each one shows a small input with a button guard problem and the exact report it produces.

## Example 1

```
$ birah sample1.txt
birah: page 1: ok (button guard)
```

Exit status: 0.

## Example 2

```
$ birah sample2.txt
birah: page 2: warn (button guard)
```

Exit status: 1.

## Example 3

```
$ birah sample3.txt
birah: page 3: fix (button guard)
```

Exit status: 1.

