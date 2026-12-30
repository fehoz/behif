# tizov examples

Worked examples for tizov: each one shows a small input with a burst audit problem and the exact report it produces.

## Example 1

```
$ tizov sample1.txt
tizov: line 1: ok (burst audit)
```

Exit status: 0.

## Example 2

```
$ tizov sample2.txt
tizov: line 2: ok (burst audit)
```

Exit status: 0.

## Example 3

```
$ tizov sample3.txt
tizov: line 3: warn (burst audit)
```

Exit status: 1.

