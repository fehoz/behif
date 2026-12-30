# pajoq examples

Worked examples for pajoq: each one shows a small input with a redirect scan problem and the exact report it produces.

## Example 1

```
$ pajoq sample1.txt
pajoq: request 1: ok (redirect scan)
```

Exit status: 0.

## Example 2

```
$ pajoq sample2.txt
pajoq: request 2: warn (redirect scan)
```

Exit status: 1.

## Example 3

```
$ pajoq sample3.txt
pajoq: request 3: fix (redirect scan)
```

Exit status: 1.

