# hehoc examples

Worked examples for hehoc: each one shows a small input with a spf audit problem and the exact report it produces.

## Example 1

```
$ hehoc sample1.txt
hehoc: record 1: warn (spf audit)
```

Exit status: 1.

## Example 2

```
$ hehoc sample2.txt
hehoc: record 2: ok (spf audit)
```

Exit status: 0.

## Example 3

```
$ hehoc sample3.txt
hehoc: record 3: fix (spf audit)
```

Exit status: 1.

