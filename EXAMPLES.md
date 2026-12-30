# gigaq examples

Worked examples for gigaq: each one shows a small input with a hidden audit problem and the exact report it produces.

## Example 1

```
$ gigaq sample1.txt
gigaq: path 1: ok (hidden audit)
```

Exit status: 0.

## Example 2

```
$ gigaq sample2.txt
gigaq: path 2: fix (hidden audit)
```

Exit status: 1.

## Example 3

```
$ gigaq sample3.txt
gigaq: path 3: warn (hidden audit)
```

Exit status: 1.

