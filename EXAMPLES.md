# sujaw examples

Worked examples for sujaw: each one shows a small input with a dtd audit problem and the exact report it produces.

## Example 1

```
$ sujaw sample1.txt
sujaw: element 1: ok (dtd audit)
```

Exit status: 0.

## Example 2

```
$ sujaw sample2.txt
sujaw: element 2: fix (dtd audit)
```

Exit status: 1.

## Example 3

```
$ sujaw sample3.txt
sujaw: element 3: warn (dtd audit)
```

Exit status: 1.

