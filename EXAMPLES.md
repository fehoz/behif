# sapak examples

Worked examples for sapak: each one shows a small input with a fallback chain problem and the exact report it produces.

## Example 1

```
$ sapak sample1.txt
sapak: locale 1: ok (fallback chain)
```

Exit status: 0.

## Example 2

```
$ sapak sample2.txt
sapak: locale 2: ok (fallback chain)
```

Exit status: 0.

## Example 3

```
$ sapak sample3.txt
sapak: locale 3: fix (fallback chain)
```

Exit status: 1.

