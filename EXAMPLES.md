# wajow examples

Worked examples for wajow: each one shows a small input with a fallback chain problem and the exact report it produces.

## Example 1

```
$ wajow sample1.txt
wajow: locale 1: fix (fallback chain)
```

Exit status: 1.

## Example 2

```
$ wajow sample2.txt
wajow: locale 2: ok (fallback chain)
```

Exit status: 0.

## Example 3

```
$ wajow sample3.txt
wajow: locale 3: warn (fallback chain)
```

Exit status: 1.

