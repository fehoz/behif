# vuzut examples

Worked examples for vuzut: each one shows a small input with a scheme fix problem and the exact report it produces.

## Example 1

```
$ vuzut sample1.txt
vuzut: URL 1: ok (scheme fix)
```

Exit status: 0.

## Example 2

```
$ vuzut sample2.txt
vuzut: URL 2: warn (scheme fix)
```

Exit status: 1.

## Example 3

```
$ vuzut sample3.txt
vuzut: URL 3: fix (scheme fix)
```

Exit status: 1.

