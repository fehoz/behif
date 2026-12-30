# qujax examples

Worked examples for qujax: each one shows a small input with a fts diff problem and the exact report it produces.

## Example 1

```
$ qujax sample1.txt
qujax: statement 1: warn (fts diff)
```

Exit status: 1.

## Example 2

```
$ qujax sample2.txt
qujax: statement 2: ok (fts diff)
```

Exit status: 0.

## Example 3

```
$ qujax sample3.txt
qujax: statement 3: fix (fts diff)
```

Exit status: 1.

