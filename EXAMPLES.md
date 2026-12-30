# pegen examples

Worked examples for pegen: each one shows a small input with a view guard problem and the exact report it produces.

## Example 1

```
$ pegen sample1.txt
pegen: statement 1: warn (view guard)
```

Exit status: 1.

## Example 2

```
$ pegen sample2.txt
pegen: statement 2: ok (view guard)
```

Exit status: 0.

## Example 3

```
$ pegen sample3.txt
pegen: statement 3: warn (view guard)
```

Exit status: 1.

