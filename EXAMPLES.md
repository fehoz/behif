# jafik examples

Worked examples for jafik: each one shows a small input with a keysize guard problem and the exact report it produces.

## Example 1

```
$ jafik sample1.txt
jafik: certificate 1: fix (keysize guard)
```

Exit status: 1.

## Example 2

```
$ jafik sample2.txt
jafik: certificate 2: warn (keysize guard)
```

Exit status: 1.

## Example 3

```
$ jafik sample3.txt
jafik: certificate 3: warn (keysize guard)
```

Exit status: 1.

