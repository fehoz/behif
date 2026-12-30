# janok examples

Worked examples for janok: each one shows a small input with a dotenv count problem and the exact report it produces.

## Example 1

```
$ janok sample1.txt
janok: variable 1: warn (dotenv count)
```

Exit status: 1.

## Example 2

```
$ janok sample2.txt
janok: variable 2: fix (dotenv count)
```

Exit status: 1.

## Example 3

```
$ janok sample3.txt
janok: variable 3: ok (dotenv count)
```

Exit status: 0.

