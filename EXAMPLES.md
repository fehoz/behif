# timah examples

Worked examples for timah: each one shows a small input with a cron guard problem and the exact report it produces.

## Example 1

```
$ timah sample1.txt
timah: expression 1: ok (cron guard)
```

Exit status: 0.

## Example 2

```
$ timah sample2.txt
timah: expression 2: fix (cron guard)
```

Exit status: 1.

## Example 3

```
$ timah sample3.txt
timah: expression 3: warn (cron guard)
```

Exit status: 1.

