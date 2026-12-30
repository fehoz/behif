# ledod

ledod: point it at your DNS records, get a list of wildcard audit findings, nothing more.

ledod - wildcard audit for DNS records, in TypeScript


## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Running it

```sh
npx ledod sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## History

- v0.1.0: initial tagged release.

## Getting it

```sh
npm install github:fehoz/behif
```

Single file, standard library only. Works on Node 20 or newer.

## What it catches

- SPF allows at most 10 DNS lookups during evaluation.
- TXT records longer than 255 bytes are split into several strings.
- Wildcard records do not match names that exist with other types.
- A CNAME cannot coexist with other records at the same name.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |

## Scope

ledod only handles wildcard audit for DNS records. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Questions

**How big can inputs be?**
Inputs are processed record by record, so size is bounded by disk, not memory.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## Motivation

Background. Trailing dots make a name absolute; without one it may be completed with a search domain. On top of that, TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.

## Notes on DNS records

Trailing dots make a name absolute; without one it may be completed with a search domain. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. SPF allows at most 10 DNS lookups during evaluation. TXT records longer than 255 bytes are split into several strings. Wildcard records do not match names that exist with other types. A CNAME cannot coexist with other records at the same name.

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Sample output

```
ledod [note] record #1: trailing dots make a name absolute; without one it may be co
ledod [pass] record #2: TTLs are cached by resolvers, so lowering one takes effect o
ledod [note] record #3: SPF allows at most 10 DNS lookups during evaluation
ledod [note] record #4: TXT records longer than 255 bytes are split into several str
ledod [pass] record #5: wildcard records do not match names that exist with other ty
```

## Choices made

Ambiguity is reported, never guessed. Output is ordered and reproducible. Flags only, no config file.

## Helping out

If it mis-reports something, attach the input; that is all I need.
