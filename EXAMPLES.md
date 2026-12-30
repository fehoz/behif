# debuf examples

Worked examples for debuf: each one shows a small input with a bogon lint problem and the exact report it produces.

## Example 1

```
$ debuf sample1.txt
debuf: record 1: ok (bogon lint)
```

Exit status: 0.

## Example 2

```
$ debuf sample2.txt
debuf: record 2: warn (bogon lint)
```

Exit status: 1.

## Example 3

```
$ debuf sample3.txt
debuf: record 3: warn (bogon lint)
```

Exit status: 1.

