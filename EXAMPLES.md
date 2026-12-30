# tocoz examples

Worked examples for tocoz: each one shows a small input with a encoding guard problem and the exact report it produces.

## Example 1

```
$ tocoz sample1.txt
tocoz: element 1: warn (encoding guard)
```

Exit status: 1.

## Example 2

```
$ tocoz sample2.txt
tocoz: element 2: warn (encoding guard)
```

Exit status: 1.

## Example 3

```
$ tocoz sample3.txt
tocoz: element 3: ok (encoding guard)
```

Exit status: 0.

