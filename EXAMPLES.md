# mabun examples

Worked examples for mabun: each one shows a small input with a crc audit problem and the exact report it produces.

## Example 1

```
$ mabun sample1.txt
mabun: digest 1: fix (crc audit)
```

Exit status: 1.

## Example 2

```
$ mabun sample2.txt
mabun: digest 2: ok (crc audit)
```

Exit status: 0.

## Example 3

```
$ mabun sample3.txt
mabun: digest 3: warn (crc audit)
```

Exit status: 1.

