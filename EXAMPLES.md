# xugac examples

Worked examples for xugac: each one shows a small input with a punycode fix problem and the exact report it produces.

## Example 1

```
$ xugac sample1.txt
xugac: URL 1: fix (punycode fix)
```

Exit status: 1.

## Example 2

```
$ xugac sample2.txt
xugac: URL 2: ok (punycode fix)
```

Exit status: 0.

## Example 3

```
$ xugac sample3.txt
xugac: URL 3: warn (punycode fix)
```

Exit status: 1.

