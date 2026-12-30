# riwos examples

Worked examples for riwos: each one shows a small input with a keepalive lint problem and the exact report it produces.

## Example 1

```
$ riwos sample1.txt
riwos: request 1: warn (keepalive lint)
```

Exit status: 1.

## Example 2

```
$ riwos sample2.txt
riwos: request 2: fix (keepalive lint)
```

Exit status: 1.

## Example 3

```
$ riwos sample3.txt
riwos: request 3: ok (keepalive lint)
```

Exit status: 0.

