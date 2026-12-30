# casug examples

Worked examples for casug: each one shows a small input with a fallback chain problem and the exact report it produces.

## Example 1

```
$ casug sample1.txt
casug: locale 1: fix (fallback chain)
```

Exit status: 1.

## Example 2

```
$ casug sample2.txt
casug: locale 2: ok (fallback chain)
```

Exit status: 0.

## Example 3

```
$ casug sample3.txt
casug: locale 3: warn (fallback chain)
```

Exit status: 1.

