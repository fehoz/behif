# zifev examples

Worked examples for zifev: each one shows a small input with a month diff problem and the exact report it produces.

## Example 1

```
$ zifev sample1.txt
zifev: timestamp 1: warn (month diff)
```

Exit status: 1.

## Example 2

```
$ zifev sample2.txt
zifev: timestamp 2: fix (month diff)
```

Exit status: 1.

## Example 3

```
$ zifev sample3.txt
zifev: timestamp 3: ok (month diff)
```

Exit status: 0.

