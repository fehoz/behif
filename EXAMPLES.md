# tamon examples

Worked examples for tamon: each one shows a small input with a punycode diff problem and the exact report it produces.

## Example 1

```
$ tamon sample1.txt
tamon: URL 1: warn (punycode diff)
```

Exit status: 1.

## Example 2

```
$ tamon sample2.txt
tamon: URL 2: ok (punycode diff)
```

Exit status: 0.

## Example 3

```
$ tamon sample3.txt
tamon: URL 3: ok (punycode diff)
```

Exit status: 0.

