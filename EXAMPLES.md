# gufek examples

Worked examples for gufek: each one shows a small input with a utf8 fix problem and the exact report it produces.

## Example 1

```
$ gufek sample1.txt
gufek: row 1: fix (utf8 fix)
```

Exit status: 1.

## Example 2

```
$ gufek sample2.txt
gufek: row 2: warn (utf8 fix)
```

Exit status: 1.

## Example 3

```
$ gufek sample3.txt
gufek: row 3: fix (utf8 fix)
```

Exit status: 1.

