# qifog

I wrote qifog after the third time txt score in DNS records broke a release; it is one TypeScript file.

qifog - txt score for DNS records, in TypeScript


## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## Motivation

Background. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. On top of that, trailing dots make a name absolute; without one it may be completed with a search domain.

## Getting it

```sh
npm install github:fehoz/behif
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx qifog sample.dns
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
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |

## What it catches

- Wildcard records do not match names that exist with other types.
- A CNAME cannot coexist with other records at the same name.
- SPF allows at most 10 DNS lookups during evaluation.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**How big can inputs be?**
Inputs are processed record by record, so size is bounded by disk, not memory.

**Will it modify my DNS records?**
No. `--write` creates a separate file and leaves the original alone.


## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on DNS records

TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. Trailing dots make a name absolute; without one it may be completed with a search domain. Wildcard records do not match names that exist with other types. A CNAME cannot coexist with other records at the same name. SPF allows at most 10 DNS lookups during evaluation. TXT records longer than 255 bytes are split into several strings.

## Sample output

```
qifog [repair] record #1: TTLs are cached by resolvers, so lowering one takes effect o
qifog [note] record #2: trailing dots make a name absolute; without one it may be co
qifog [repair] record #3: wildcard records do not match names that exist with other ty
qifog [repair] record #4: a CNAME cannot coexist with other records at the same name
qifog [pass] record #5: SPF allows at most 10 DNS lookups during evaluation
qifog [note] record #6: TXT records longer than 255 bytes are split into several str
qifog [repair] record #7: TTLs are cached by resolvers, so lowering one takes effect o
qifog [pass] record #8: trailing dots make a name absolute; without one it may be co
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Flags only, no config file. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
