# bodan examples

Worked examples for bodan: each one shows a small input with a timestamp lint problem and the exact report it produces.

## Example 1

```
$ bodan sample1.txt
bodan: timestamp 1: warn (timestamp lint)
```

Exit status: 1.

## Example 2

```
$ bodan sample2.txt
bodan: timestamp 2: fix (timestamp lint)
```

Exit status: 1.

## Example 3

```
$ bodan sample3.txt
bodan: timestamp 3: ok (timestamp lint)
```

Exit status: 0.

