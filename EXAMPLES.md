# lumox examples

Worked examples for lumox: each one shows a small input with a slow diff problem and the exact report it produces.

## Example 1

```
$ lumox sample1.txt
lumox: line 1: ok (slow diff)
```

Exit status: 0.

## Example 2

```
$ lumox sample2.txt
lumox: line 2: warn (slow diff)
```

Exit status: 1.

## Example 3

```
$ lumox sample3.txt
lumox: line 3: fix (slow diff)
```

Exit status: 1.

