# terod examples

Worked examples for terod: each one shows a small input with a dkim audit problem and the exact report it produces.

## Example 1

```
$ terod sample1.txt
terod: address 1: warn (dkim audit)
```

Exit status: 1.

## Example 2

```
$ terod sample2.txt
terod: address 2: fix (dkim audit)
```

Exit status: 1.

## Example 3

```
$ terod sample3.txt
terod: address 3: ok (dkim audit)
```

Exit status: 0.

