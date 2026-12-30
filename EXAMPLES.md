# valaw examples

Worked examples for valaw: each one shows a small input with a route diff problem and the exact report it produces.

## Example 1

```
$ valaw sample1.txt
valaw: point 1: ok (route diff)
```

Exit status: 0.

## Example 2

```
$ valaw sample2.txt
valaw: point 2: warn (route diff)
```

Exit status: 1.

## Example 3

```
$ valaw sample3.txt
valaw: point 3: fix (route diff)
```

Exit status: 1.

