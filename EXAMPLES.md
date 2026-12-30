# xurus examples

Worked examples for xurus: each one shows a small input with a callout diff problem and the exact report it produces.

## Example 1

```
$ xurus sample1.txt
xurus: file 1: ok (callout diff)
```

Exit status: 0.

## Example 2

```
$ xurus sample2.txt
xurus: file 2: fix (callout diff)
```

Exit status: 1.

## Example 3

```
$ xurus sample3.txt
xurus: file 3: warn (callout diff)
```

Exit status: 1.

