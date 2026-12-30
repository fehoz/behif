# puren examples

Worked examples for puren: each one shows a small input with a unit count problem and the exact report it produces.

## Example 1

```
$ puren sample1.txt
puren: quantity 1: warn (unit count)
```

Exit status: 1.

## Example 2

```
$ puren sample2.txt
puren: quantity 2: ok (unit count)
```

Exit status: 0.

## Example 3

```
$ puren sample3.txt
puren: quantity 3: fix (unit count)
```

Exit status: 1.

