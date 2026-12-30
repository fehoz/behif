# xifur examples

Worked examples for xifur: each one shows a small input with a punycode scan problem and the exact report it produces.

## Example 1

```
$ xifur sample1.txt
xifur: URL 1: ok (punycode scan)
```

Exit status: 0.

## Example 2

```
$ xifur sample2.txt
xifur: URL 2: ok (punycode scan)
```

Exit status: 0.

## Example 3

```
$ xifur sample3.txt
xifur: URL 3: warn (punycode scan)
```

Exit status: 1.

