# nodod examples

Worked examples for nodod: each one shows a small input with a workdir count problem and the exact report it produces.

## Example 1

```
$ nodod sample1.txt
nodod: instruction 1: fix (workdir count)
```

Exit status: 1.

## Example 2

```
$ nodod sample2.txt
nodod: instruction 2: warn (workdir count)
```

Exit status: 1.

## Example 3

```
$ nodod sample3.txt
nodod: instruction 3: ok (workdir count)
```

Exit status: 0.

