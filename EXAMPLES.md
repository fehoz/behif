# fubuf examples

Worked examples for fubuf: each one shows a small input with a lock diff problem and the exact report it produces.

## Example 1

```
$ fubuf sample1.txt
fubuf: statement 1: ok (lock diff)
```

Exit status: 0.

## Example 2

```
$ fubuf sample2.txt
fubuf: statement 2: fix (lock diff)
```

Exit status: 1.

## Example 3

```
$ fubuf sample3.txt
fubuf: statement 3: warn (lock diff)
```

Exit status: 1.

