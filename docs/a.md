# soxaq

I wrote soxaq after the third time business scan in dates and durations broke a release; it is one TypeScript file.

soxaq - business scan for dates and durations, in TypeScript


## Getting it

```sh
npm install github:fehoz/behif
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx soxaq sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Sample output

```
soxaq [pass] timestamp #1: time zone abbreviations like CST are ambiguous across region
soxaq [note] timestamp #2: epoch timestamps can be seconds, milliseconds or microsecond
soxaq [note] timestamp #3: the IANA time zone database changes several times a year
soxaq [note] timestamp #4: ISO 8601 allows week dates and ordinal dates as well as cale
soxaq [repair] timestamp #5: adding a month to January 31 has no single right answer
soxaq [note] timestamp #6: leap seconds exist in UTC but most systems ignore them
soxaq [pass] timestamp #7: time zone abbreviations like CST are ambiguous across region
```
