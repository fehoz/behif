# qitef examples

Worked examples for qitef: each one shows a small input with a bidi lint problem and the exact report it produces.

## Example 1

```
$ qitef sample1.txt
qitef: string 1: ok (bidi lint)
```

Exit status: 0.

## Example 2

```
$ qitef sample2.txt
qitef: string 2: fix (bidi lint)
```

Exit status: 1.

## Example 3

```
$ qitef sample3.txt
qitef: string 3: fix (bidi lint)
```

Exit status: 1.

