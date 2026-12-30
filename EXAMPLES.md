# sarux examples

Worked examples for sarux: each one shows a small input with a text check problem and the exact report it produces.

## Example 1

```
$ sarux sample1.txt
sarux: identifier 1: ok (text check)
```

Exit status: 0.

## Example 2

```
$ sarux sample2.txt
sarux: identifier 2: fix (text check)
```

Exit status: 1.

## Example 3

```
$ sarux sample3.txt
sarux: identifier 3: warn (text check)
```

Exit status: 1.

