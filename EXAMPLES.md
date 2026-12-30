# jeqih examples

Worked examples for jeqih: each one shows a small input with a expiry watch problem and the exact report it produces.

## Example 1

```
$ jeqih sample1.txt
jeqih: certificate 1: ok (expiry watch)
```

Exit status: 0.

## Example 2

```
$ jeqih sample2.txt
jeqih: certificate 2: fix (expiry watch)
```

Exit status: 1.

## Example 3

```
$ jeqih sample3.txt
jeqih: certificate 3: warn (expiry watch)
```

Exit status: 1.

