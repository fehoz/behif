# xigar examples

Worked examples for xigar: each one shows a small input with a prerelease scan problem and the exact report it produces.

## Example 1

```
$ xigar sample1.txt
xigar: version 1: ok (prerelease scan)
```

Exit status: 0.

## Example 2

```
$ xigar sample2.txt
xigar: version 2: fix (prerelease scan)
```

Exit status: 1.

## Example 3

```
$ xigar sample3.txt
xigar: version 3: ok (prerelease scan)
```

Exit status: 0.

