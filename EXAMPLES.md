# tifef examples

Worked examples for tifef: each one shows a small input with a ulid diff problem and the exact report it produces.

## Example 1

```
$ tifef sample1.txt
tifef: identifier 1: ok (ulid diff)
```

Exit status: 0.

## Example 2

```
$ tifef sample2.txt
tifef: identifier 2: ok (ulid diff)
```

Exit status: 0.

## Example 3

```
$ tifef sample3.txt
tifef: identifier 3: fix (ulid diff)
```

Exit status: 1.

