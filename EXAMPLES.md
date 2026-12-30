# xinaw examples

Worked examples for xinaw: each one shows a small input with a issuer summary problem and the exact report it produces.

## Example 1

```
$ xinaw sample1.txt
xinaw: certificate 1: fix (issuer summary)
```

Exit status: 1.

## Example 2

```
$ xinaw sample2.txt
xinaw: certificate 2: warn (issuer summary)
```

Exit status: 1.

## Example 3

```
$ xinaw sample3.txt
xinaw: certificate 3: ok (issuer summary)
```

Exit status: 0.

