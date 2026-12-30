# fisav examples

Worked examples for fisav: each one shows a small input with a jwe score problem and the exact report it produces.

## Example 1

```
$ fisav sample1.txt
fisav: token 1: ok (jwe score)
```

Exit status: 0.

## Example 2

```
$ fisav sample2.txt
fisav: token 2: fix (jwe score)
```

Exit status: 1.

## Example 3

```
$ fisav sample3.txt
fisav: token 3: warn (jwe score)
```

Exit status: 1.

