# tosig examples

Worked examples for tosig: each one shows a small input with a cipher report problem and the exact report it produces.

## Example 1

```
$ tosig sample1.txt
tosig: certificate 1: warn (cipher report)
```

Exit status: 1.

## Example 2

```
$ tosig sample2.txt
tosig: certificate 2: ok (cipher report)
```

Exit status: 0.

## Example 3

```
$ tosig sample3.txt
tosig: certificate 3: fix (cipher report)
```

Exit status: 1.

