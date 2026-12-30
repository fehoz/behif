# qinom examples

Worked examples for qinom: each one shows a small input with a symlink count problem and the exact report it produces.

## Example 1

```
$ qinom sample1.txt
qinom: path 1: fix (symlink count)
```

Exit status: 1.

## Example 2

```
$ qinom sample2.txt
qinom: path 2: fix (symlink count)
```

Exit status: 1.

## Example 3

```
$ qinom sample3.txt
qinom: path 3: warn (symlink count)
```

Exit status: 1.

