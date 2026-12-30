# fisur examples

Worked examples for fisur: each one shows a small input with a doc diff problem and the exact report it produces.

## Example 1

```
$ fisur sample1.txt
fisur: document 1: warn (doc diff)
```

Exit status: 1.

## Example 2

```
$ fisur sample2.txt
fisur: document 2: ok (doc diff)
```

Exit status: 0.

## Example 3

```
$ fisur sample3.txt
fisur: document 3: fix (doc diff)
```

Exit status: 1.

