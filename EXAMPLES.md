# cumad examples

Worked examples for cumad: each one shows a small input with a posix count problem and the exact report it produces.

## Example 1

```
$ cumad sample1.txt
cumad: locale 1: ok (posix count)
```

Exit status: 0.

## Example 2

```
$ cumad sample2.txt
cumad: locale 2: fix (posix count)
```

Exit status: 1.

## Example 3

```
$ cumad sample3.txt
cumad: locale 3: warn (posix count)
```

Exit status: 1.

