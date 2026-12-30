# tonez examples

Worked examples for tonez: each one shows a small input with a compat audit problem and the exact report it produces.

## Example 1

```
$ tonez sample1.txt
tonez: version 1: ok (compat audit)
```

Exit status: 0.

## Example 2

```
$ tonez sample2.txt
tonez: version 2: warn (compat audit)
```

Exit status: 1.

## Example 3

```
$ tonez sample3.txt
tonez: version 3: warn (compat audit)
```

Exit status: 1.

