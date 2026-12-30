# xugib examples

Worked examples for xugib: each one shows a small input with a fts lint problem and the exact report it produces.

## Example 1

```
$ xugib sample1.txt
xugib: statement 1: ok (fts lint)
```

Exit status: 0.

## Example 2

```
$ xugib sample2.txt
xugib: statement 2: fix (fts lint)
```

Exit status: 1.

## Example 3

```
$ xugib sample3.txt
xugib: statement 3: ok (fts lint)
```

Exit status: 0.

