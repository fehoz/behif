# zuboz examples

Worked examples for zuboz: each one shows a small input with a signal diff problem and the exact report it produces.

## Example 1

```
$ zuboz sample1.txt
zuboz: instruction 1: ok (signal diff)
```

Exit status: 0.

## Example 2

```
$ zuboz sample2.txt
zuboz: instruction 2: fix (signal diff)
```

Exit status: 1.

## Example 3

```
$ zuboz sample3.txt
zuboz: instruction 3: warn (signal diff)
```

Exit status: 1.

