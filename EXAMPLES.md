# sovet examples

Worked examples for sovet: each one shows a small input with a json watch problem and the exact report it produces.

## Example 1

```
$ sovet sample1.txt
sovet: line 1: ok (json watch)
```

Exit status: 0.

## Example 2

```
$ sovet sample2.txt
sovet: line 2: fix (json watch)
```

Exit status: 1.

## Example 3

```
$ sovet sample3.txt
sovet: line 3: ok (json watch)
```

Exit status: 0.

