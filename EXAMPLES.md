# docom examples

Worked examples for docom: each one shows a small input with a fallback chain problem and the exact report it produces.

## Example 1

```
$ docom sample1.txt
docom: locale 1: ok (fallback chain)
```

Exit status: 0.

## Example 2

```
$ docom sample2.txt
docom: locale 2: fix (fallback chain)
```

Exit status: 1.

## Example 3

```
$ docom sample3.txt
docom: locale 3: ok (fallback chain)
```

Exit status: 0.

