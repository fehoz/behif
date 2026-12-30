# covod examples

Worked examples for covod: each one shows a small input with a srcset guard problem and the exact report it produces.

## Example 1

```
$ covod sample1.txt
covod: page 1: fix (srcset guard)
```

Exit status: 1.

## Example 2

```
$ covod sample2.txt
covod: page 2: warn (srcset guard)
```

Exit status: 1.

## Example 3

```
$ covod sample3.txt
covod: page 3: fix (srcset guard)
```

Exit status: 1.

