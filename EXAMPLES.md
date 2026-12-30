# cakov examples

Worked examples for cakov: each one shows a small input with a colorblind trace problem and the exact report it produces.

## Example 1

```
$ cakov sample1.txt
cakov: color 1: ok (colorblind trace)
```

Exit status: 0.

## Example 2

```
$ cakov sample2.txt
cakov: color 2: ok (colorblind trace)
```

Exit status: 0.

## Example 3

```
$ cakov sample3.txt
cakov: color 3: fix (colorblind trace)
```

Exit status: 1.

