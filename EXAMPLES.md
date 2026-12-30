# nubag examples

Worked examples for nubag: each one shows a small input with a literal lint problem and the exact report it produces.

## Example 1

```
$ nubag sample1.txt
nubag: table 1: ok (literal lint)
```

Exit status: 0.

## Example 2

```
$ nubag sample2.txt
nubag: table 2: ok (literal lint)
```

Exit status: 0.

## Example 3

```
$ nubag sample3.txt
nubag: table 3: fix (literal lint)
```

Exit status: 1.

