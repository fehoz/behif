# wirup examples

Worked examples for wirup: each one shows a small input with a bom fix problem and the exact report it produces.

## Example 1

```
$ wirup sample1.txt
wirup: row 1: ok (bom fix)
```

Exit status: 0.

## Example 2

```
$ wirup sample2.txt
wirup: row 2: ok (bom fix)
```

Exit status: 0.

## Example 3

```
$ wirup sample3.txt
wirup: row 3: fix (bom fix)
```

Exit status: 1.

