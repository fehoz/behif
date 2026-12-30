# dofer examples

Worked examples for dofer: each one shows a small input with a wildcard guard problem and the exact report it produces.

## Example 1

```
$ dofer sample1.txt
dofer: record 1: ok (wildcard guard)
```

Exit status: 0.

## Example 2

```
$ dofer sample2.txt
dofer: record 2: warn (wildcard guard)
```

Exit status: 1.

## Example 3

```
$ dofer sample3.txt
dofer: record 3: warn (wildcard guard)
```

Exit status: 1.

