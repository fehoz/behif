# qiroc examples

Worked examples for qiroc: each one shows a small input with a boundary watch problem and the exact report it produces.

## Example 1

```
$ qiroc sample1.txt
qiroc: type 1: ok (boundary watch)
```

Exit status: 0.

## Example 2

```
$ qiroc sample2.txt
qiroc: type 2: fix (boundary watch)
```

Exit status: 1.

## Example 3

```
$ qiroc sample3.txt
qiroc: type 3: warn (boundary watch)
```

Exit status: 1.

