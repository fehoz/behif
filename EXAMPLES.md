# madoz examples

Worked examples for madoz: each one shows a small input with a flow lint problem and the exact report it produces.

## Example 1

```
$ madoz sample1.txt
madoz: document 1: fix (flow lint)
```

Exit status: 1.

## Example 2

```
$ madoz sample2.txt
madoz: document 2: ok (flow lint)
```

Exit status: 0.

## Example 3

```
$ madoz sample3.txt
madoz: document 3: warn (flow lint)
```

Exit status: 1.

