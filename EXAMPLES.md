# xirot examples

Worked examples for xirot: each one shows a small input with a json audit problem and the exact report it produces.

## Example 1

```
$ xirot sample1.txt
xirot: line 1: warn (json audit)
```

Exit status: 1.

## Example 2

```
$ xirot sample2.txt
xirot: line 2: warn (json audit)
```

Exit status: 1.

## Example 3

```
$ xirot sample3.txt
xirot: line 3: ok (json audit)
```

Exit status: 0.

