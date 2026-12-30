# zebuf examples

Worked examples for zebuf: each one shows a small input with a negative watch problem and the exact report it produces.

## Example 1

```
$ zebuf sample1.txt
zebuf: amount 1: warn (negative watch)
```

Exit status: 1.

## Example 2

```
$ zebuf sample2.txt
zebuf: amount 2: fix (negative watch)
```

Exit status: 1.

## Example 3

```
$ zebuf sample3.txt
zebuf: amount 3: ok (negative watch)
```

Exit status: 0.

