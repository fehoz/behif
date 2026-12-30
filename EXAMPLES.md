# nigid examples

Worked examples for nigid: each one shows a small input with a prerelease lint problem and the exact report it produces.

## Example 1

```
$ nigid sample1.txt
nigid: record 1: warn (prerelease lint)
```

Exit status: 1.

## Example 2

```
$ nigid sample2.txt
nigid: record 2: fix (prerelease lint)
```

Exit status: 1.

## Example 3

```
$ nigid sample3.txt
nigid: record 3: fix (prerelease lint)
```

Exit status: 1.

