# dewug

dewug is a TypeScript utility that inspects DNS records for zone stats issues and returns a precise exit code.

dewug - zone stats for DNS records, in TypeScript


## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## Running it

```sh
npx dewug sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Getting it

```sh
npm install github:fehoz/behif
```

Single file, standard library only. Works on Node 20 or newer.

## Sample output

```
dewug [repair] record #1: trailing dots make a name absolute; without one it may be co
dewug [pass] record #2: TTLs are cached by resolvers, so lowering one takes effect o
dewug [repair] record #3: TXT records longer than 255 bytes are split into several str
dewug [pass] record #4: a CNAME cannot coexist with other records at the same name
dewug [pass] record #5: wildcard records do not match names that exist with other ty
```
