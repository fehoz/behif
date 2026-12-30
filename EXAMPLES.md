# xagan examples

Worked examples for xagan: each one shows a small input with a dkim count problem and the exact report it produces.

## Example 1

```
$ xagan sample1.txt
xagan: address 1: ok (dkim count)
```

Exit status: 0.

## Example 2

```
$ xagan sample2.txt
xagan: address 2: fix (dkim count)
```

Exit status: 1.

## Example 3

```
$ xagan sample3.txt
xagan: address 3: fix (dkim count)
```

Exit status: 1.

