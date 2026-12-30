# qokif

Checking DNS entries for caa sort concerns is what qokif does, a TypeScript program that ends with a definite status value.

In short, qokif brings caa sort to DNS data and is coded in TypeScript


## Where to find things

- Versions are posted to [Releases](https://github.com/fehoz/behif/releases); explanations are collected in the [wiki](https://github.com/fehoz/behif/wiki)

## Starting a check

```sh
npx qokif sample.dns
```

Calling it from TypeScript:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.dns"]);
```

Zero stands for a clean zone, one stands for reported issues, and two stands for input that could not be read.

## The thinking behind it

Name service looks like a solved topic, though details still bite. A final dot marks a name as complete, and leaving it off lets a resolver append a search suffix. Also, any TXT value above 255 bytes gets chopped into multiple strings.

## Installing the package

```sh
npm install github:fehoz/behif
```

It is a single file relying on built-in modules alone, fit for Node 20 and later.

## Rules it enforces

- Where a CNAME sits, no other record type may share that name.
- Evaluating SPF is capped at ten lookups against DNS.
- Because resolvers hold answers, a shorter TTL only applies once the earlier one has run out.

## Flag reference

| Flag | Effect on the run |
|---|---|
| `--write` | keeps your file and adds <input>.fixed with repairs |
| `--format ndjson` | prints a standalone JSON value per finding |
| `--fail-fast` | quits upon meeting the first issue |
| `--silent` | hides every message, leaving only the status |

## Shortcomings

Fast execution ranks below stable and accurate answers.

## Answers to questions

**Is there any limit on zone size?**
Records pass through individually, so available disk is what matters and memory is not.

**Will two runs list things alike?**
Yes, sorting goes by location first and by the name of the rule second.


## Joining in

A minimal record that triggers the bug will move your report up the list.

## DNS reminders

Without the trailing period, a hostname is treated as relative and may gain a suffix. Long text data is carried as a series of short chunks. An alias record excludes companions at its label. SPF checks that need an eleventh query fail the limit. Lowering the lifetime is not instant, since cached copies persist. A wildcard stays unused for names already present under another type.

## Shown output

```
qokif [note] record #1: trailing dots make a name absolute; without one it may be co
qokif [repair] record #2: TXT records longer than 255 bytes are split into several str
qokif [pass] record #3: a CNAME cannot coexist with other records at the same name
qokif [repair] record #4: SPF allows at most 10 DNS lookups during evaluation
qokif [note] record #5: TTLs are cached by resolvers, so lowering one takes effect o
qokif [note] record #6: wildcard records do not match names that exist with other ty
qokif [pass] record #7: trailing dots make a name absolute; without one it may be co
qokif [note] record #8: TXT records longer than 255 bytes are split into several str
qokif [pass] record #9: a CNAME cannot coexist with other records at the same name
```

## Fixtures and tests

For each rule, tests/ keeps an input along with its expected listing, and the runner insists they are identical. Fixed defects leave behind a new pair.

## Design stance

Ordering never shifts between runs. Findings are directed to stdout and diagnostics to stderr. Where meaning is uncertain, you are told and nothing is assumed.

## Edition history

- The project opened with tag v0.1.0.
