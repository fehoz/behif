# cesoq examples

Worked examples for cesoq: each one shows a small input with a gamut audit problem and the exact report it produces.

## Example 1

```
$ cesoq sample1.txt
cesoq: color 1: ok (gamut audit)
```

Exit status: 0.

## Example 2

```
$ cesoq sample2.txt
cesoq: color 2: fix (gamut audit)
```

Exit status: 1.

## Example 3

```
$ cesoq sample3.txt
cesoq: color 3: fix (gamut audit)
```

Exit status: 1.

