# fafub examples

Worked examples for fafub: each one shows a small input with a healthcheck count problem and the exact report it produces.

## Example 1

```
$ fafub sample1.txt
fafub: instruction 1: ok (healthcheck count)
```

Exit status: 0.

## Example 2

```
$ fafub sample2.txt
fafub: instruction 2: warn (healthcheck count)
```

Exit status: 1.

## Example 3

```
$ fafub sample3.txt
fafub: instruction 3: warn (healthcheck count)
```

Exit status: 1.

