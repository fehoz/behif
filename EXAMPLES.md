# dijiw examples

Worked examples for dijiw: each one shows a small input with a latency guard problem and the exact report it produces.

## Example 1

```
$ dijiw sample1.txt
dijiw: line 1: warn (latency guard)
```

Exit status: 1.

## Example 2

```
$ dijiw sample2.txt
dijiw: line 2: fix (latency guard)
```

Exit status: 1.

## Example 3

```
$ dijiw sample3.txt
dijiw: line 3: fix (latency guard)
```

Exit status: 1.

