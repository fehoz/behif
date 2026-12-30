# rejen examples

Worked examples for rejen: each one shows a small input with a dedup watch problem and the exact report it produces.

## Example 1

```
$ rejen sample1.txt
rejen: line 1: ok (dedup watch)
```

Exit status: 0.

## Example 2

```
$ rejen sample2.txt
rejen: line 2: fix (dedup watch)
```

Exit status: 1.

## Example 3

```
$ rejen sample3.txt
rejen: line 3: ok (dedup watch)
```

Exit status: 0.

