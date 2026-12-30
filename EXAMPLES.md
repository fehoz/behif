# jomab examples

Worked examples for jomab: each one shows a small input with a caret lint problem and the exact report it produces.

## Example 1

```
$ jomab sample1.txt
jomab: version 1: warn (caret lint)
```

Exit status: 1.

## Example 2

```
$ jomab sample2.txt
jomab: version 2: ok (caret lint)
```

Exit status: 0.

## Example 3

```
$ jomab sample3.txt
jomab: version 3: fix (caret lint)
```

Exit status: 1.

