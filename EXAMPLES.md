# bineb examples

Worked examples for bineb: each one shows a small input with a crc lint problem and the exact report it produces.

## Example 1

```
$ bineb sample1.txt
bineb: digest 1: ok (crc lint)
```

Exit status: 0.

## Example 2

```
$ bineb sample2.txt
bineb: digest 2: fix (crc lint)
```

Exit status: 1.

## Example 3

```
$ bineb sample3.txt
bineb: digest 3: fix (crc lint)
```

Exit status: 1.

