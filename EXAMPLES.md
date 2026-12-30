# waqum examples

Worked examples for waqum: each one shows a small input with a cidr summary problem and the exact report it produces.

## Example 1

```
$ waqum sample1.txt
waqum: record 1: ok (cidr summary)
```

Exit status: 0.

## Example 2

```
$ waqum sample2.txt
waqum: record 2: warn (cidr summary)
```

Exit status: 1.

## Example 3

```
$ waqum sample3.txt
waqum: record 3: fix (cidr summary)
```

Exit status: 1.

