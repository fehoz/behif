# jureg examples

Worked examples for jureg: each one shows a small input with a gzip diff problem and the exact report it produces.

## Example 1

```
$ jureg sample1.txt
jureg: request 1: warn (gzip diff)
```

Exit status: 1.

## Example 2

```
$ jureg sample2.txt
jureg: request 2: ok (gzip diff)
```

Exit status: 0.

## Example 3

```
$ jureg sample3.txt
jureg: request 3: warn (gzip diff)
```

Exit status: 1.

