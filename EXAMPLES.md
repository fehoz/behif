# dijop examples

Worked examples for dijop: each one shows a small input with a hsts trace problem and the exact report it produces.

## Example 1

```
$ dijop sample1.txt
dijop: request 1: warn (hsts trace)
```

Exit status: 1.

## Example 2

```
$ dijop sample2.txt
dijop: request 2: ok (hsts trace)
```

Exit status: 0.

## Example 3

```
$ dijop sample3.txt
dijop: request 3: fix (hsts trace)
```

Exit status: 1.

