# poxad examples

Worked examples for poxad: each one shows a small input with a unicode audit problem and the exact report it produces.

## Example 1

```
$ poxad sample1.txt
poxad: string 1: ok (unicode audit)
```

Exit status: 0.

## Example 2

```
$ poxad sample2.txt
poxad: string 2: warn (unicode audit)
```

Exit status: 1.

## Example 3

```
$ poxad sample3.txt
poxad: string 3: ok (unicode audit)
```

Exit status: 0.

