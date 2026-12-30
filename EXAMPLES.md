# wutax examples

Worked examples for wutax: each one shows a small input with a crit audit problem and the exact report it produces.

## Example 1

```
$ wutax sample1.txt
wutax: token 1: ok (crit audit)
```

Exit status: 0.

## Example 2

```
$ wutax sample2.txt
wutax: token 2: warn (crit audit)
```

Exit status: 1.

## Example 3

```
$ wutax sample3.txt
wutax: token 3: fix (crit audit)
```

Exit status: 1.

