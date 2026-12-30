# jaham examples

Worked examples for jaham: each one shows a small input with a dkim lint problem and the exact report it produces.

## Example 1

```
$ jaham sample1.txt
jaham: address 1: ok (dkim lint)
```

Exit status: 0.

## Example 2

```
$ jaham sample2.txt
jaham: address 2: warn (dkim lint)
```

Exit status: 1.

## Example 3

```
$ jaham sample3.txt
jaham: address 3: warn (dkim lint)
```

Exit status: 1.

