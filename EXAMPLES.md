# vulim examples

Worked examples for vulim: each one shows a small input with a pid trace problem and the exact report it produces.

## Example 1

```
$ vulim sample1.txt
vulim: line 1: ok (pid trace)
```

Exit status: 0.

## Example 2

```
$ vulim sample2.txt
vulim: line 2: warn (pid trace)
```

Exit status: 1.

## Example 3

```
$ vulim sample3.txt
vulim: line 3: fix (pid trace)
```

Exit status: 1.

