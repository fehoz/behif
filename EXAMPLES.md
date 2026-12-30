# pafot examples

Worked examples for pafot: each one shows a small input with a issuer map problem and the exact report it produces.

## Example 1

```
$ pafot sample1.txt
pafot: certificate 1: ok (issuer map)
```

Exit status: 0.

## Example 2

```
$ pafot sample2.txt
pafot: certificate 2: warn (issuer map)
```

Exit status: 1.

## Example 3

```
$ pafot sample3.txt
pafot: certificate 3: fix (issuer map)
```

Exit status: 1.

