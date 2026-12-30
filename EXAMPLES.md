# xapeh examples

Worked examples for xapeh: each one shows a small input with a digest guard problem and the exact report it produces.

## Example 1

```
$ xapeh sample1.txt
xapeh: digest 1: warn (digest guard)
```

Exit status: 1.

## Example 2

```
$ xapeh sample2.txt
xapeh: digest 2: ok (digest guard)
```

Exit status: 0.

## Example 3

```
$ xapeh sample3.txt
xapeh: digest 3: fix (digest guard)
```

Exit status: 1.

