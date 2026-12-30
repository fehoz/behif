# sipeq examples

Worked examples for sipeq: each one shows a small input with a keysize diff problem and the exact report it produces.

## Example 1

```
$ sipeq sample1.txt
sipeq: certificate 1: fix (keysize diff)
```

Exit status: 1.

## Example 2

```
$ sipeq sample2.txt
sipeq: certificate 2: ok (keysize diff)
```

Exit status: 0.

## Example 3

```
$ sipeq sample3.txt
sipeq: certificate 3: warn (keysize diff)
```

Exit status: 1.

