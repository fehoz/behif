# detow examples

Worked examples for detow: each one shows a small input with a latency summary problem and the exact report it produces.

## Example 1

```
$ detow sample1.txt
detow: line 1: ok (latency summary)
```

Exit status: 0.

## Example 2

```
$ detow sample2.txt
detow: line 2: ok (latency summary)
```

Exit status: 0.

## Example 3

```
$ detow sample3.txt
detow: line 3: warn (latency summary)
```

Exit status: 1.

