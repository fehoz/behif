# vivet

vivet handles caa score for DNS records with no configuration and no third-party packages.

vivet - caa score for DNS records, in TypeScript


## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## Getting it

```sh
npm install github:fehoz/behif
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx vivet sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |

## Motivation

It is easy to assume this is solved. It is not: a CNAME cannot coexist with other records at the same name, while wildcard records do not match names that exist with other types.

## What it catches

- TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.
- TXT records longer than 255 bytes are split into several strings.
- SPF allows at most 10 DNS lookups during evaluation.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**How big can inputs be?**
Inputs are processed record by record, so size is bounded by disk, not memory.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on DNS records

A CNAME cannot coexist with other records at the same name. Wildcard records do not match names that exist with other types. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. TXT records longer than 255 bytes are split into several strings. SPF allows at most 10 DNS lookups during evaluation. Trailing dots make a name absolute; without one it may be completed with a search domain.

## Sample output

```
vivet [repair] record #1: a CNAME cannot coexist with other records at the same name
vivet [note] record #2: wildcard records do not match names that exist with other ty
vivet [pass] record #3: TTLs are cached by resolvers, so lowering one takes effect o
vivet [note] record #4: TXT records longer than 255 bytes are split into several str
vivet [pass] record #5: SPF allows at most 10 DNS lookups during evaluation
vivet [note] record #6: trailing dots make a name absolute; without one it may be co
vivet [note] record #7: a CNAME cannot coexist with other records at the same name
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Flags only, no config file. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
