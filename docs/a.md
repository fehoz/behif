# fisur

fisur is a TypeScript utility that inspects YAML documents for doc diff issues and returns a precise exit code.

fisur - doc diff for YAML documents, in TypeScript


## Getting it

```sh
npm install github:fehoz/behif
```

Single file, standard library only. Works on Node 20 or newer.

## Sample output

```
fisur [repair] document #1: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
fisur [pass] document #2: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
fisur [pass] document #3: anchors and aliases can expand exponentially (the billion la
fisur [repair] document #4: the Norway problem: unquoted NO, off and y become booleans u
```
