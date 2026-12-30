# razik examples

Worked examples for razik: each one shows a small input with a req guard problem and the exact report it produces.

## Example 1

```
$ razik sample1.txt
razik: variable 1: ok (req guard)
```

Exit status: 0.

## Example 2

```
$ razik sample2.txt
razik: variable 2: warn (req guard)
```

Exit status: 1.

## Example 3

```
$ razik sample3.txt
razik: variable 3: fix (req guard)
```

Exit status: 1.

