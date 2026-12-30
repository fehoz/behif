# tiwef examples

Worked examples for tiwef: each one shows a small input with a expiry sort problem and the exact report it produces.

## Example 1

```
$ tiwef sample1.txt
tiwef: certificate 1: warn (expiry sort)
```

Exit status: 1.

## Example 2

```
$ tiwef sample2.txt
tiwef: certificate 2: ok (expiry sort)
```

Exit status: 0.

## Example 3

```
$ tiwef sample3.txt
tiwef: certificate 3: fix (expiry sort)
```

Exit status: 1.

