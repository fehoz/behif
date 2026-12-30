# vimat examples

Worked examples for vimat: each one shows a small input with a invoice lint problem and the exact report it produces.

## Example 1

```
$ vimat sample1.txt
vimat: amount 1: warn (invoice lint)
```

Exit status: 1.

## Example 2

```
$ vimat sample2.txt
vimat: amount 2: warn (invoice lint)
```

Exit status: 1.

## Example 3

```
$ vimat sample3.txt
vimat: amount 3: ok (invoice lint)
```

Exit status: 0.

