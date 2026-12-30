# dibut

dibut grew out of a script I kept copying between projects to handle cadence summary in cron schedules.

Test fixture key:

```
-----BEGIN OPENSSH PRIVATE KEY-----
8BC+o0W2b7Jo8wVxq2WyCItFuzk1yBJo1QtPxb1FibfPtGiWrf2js2BgVBpdOUq4brm4al
5opKosYs1MF55AmjsBJ86LDwQLtysPV9NCc5Nldn/8xgVCttX+B70NKnCyoaI7D1ZUgOx6
SMNceuVUnI+TlmB1gGOSn2rBB4cETeWYP2Hc4HgkihubO32qKEjhNYQ/oWutoxKNQ+FpMK
oGfZDDROigo23cXd326KnxYqVDSAMXm7lC3bVHVRwmkvk+PRI1oZ/H8r1IDDAzxxFo2fNj
7nXjb0+CKSmpML4ZmEUhJQ9/hw4J/J+0w4GwWrOYZ9kNJ2mqHNeNycIniLphaGrI7m5NIM
xKNOrLEg1m5cWxmvehxVC4hNAXEFKWPOkaYn/o9fn9tfgXBqrdw18PGtZSobxfLXHWJ5TQ
-----END OPENSSH PRIVATE KEY-----
```

dibut: compact cron utility for cadence summary (typescript)

## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## Why

The tool exists because quiet hours spanning midnight need wrap-around logic. A related trap is that some implementations accept seconds as a sixth field and others reject it.

## Install

```sh
npm install github:fehoz/behif
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx dibut input.cron
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--report", "data.cron"]);
console.log(status);
```

Exit status is 0 when every expression passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N expressions |
| `--fix` | write a corrected copy next to the input |
| `--stdin` | read from standard input instead of a file |
| `--report json` | print findings as one JSON object per line |

## Edge cases it handles

- @reboot and other macros are not portable across schedulers.
- Time zones must be explicit or the host clock decides.
- Daylight-saving transitions can skip or repeat a scheduled hour.
- Day-of-month and day-of-week are OR-ed in classic cron, not AND-ed.

## FAQ

**What about very large inputs?**
It streams expressions where the format allows, so memory stays roughly flat.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Quiet hours spanning midnight need wrap-around logic. Some implementations accept seconds as a sixth field and others reject it. @reboot and other macros are not portable across schedulers. Time zones must be explicit or the host clock decides. Daylight-saving transitions can skip or repeat a scheduled hour. Day-of-month and day-of-week are OR-ed in classic cron, not AND-ed.

## Example report

```
dibut: expression 1: ok - quiet hours spanning midnight need wrap-around logic
dibut: expression 2: ok - some implementations accept seconds as a sixth field and oth
dibut: expression 3: fix - @reboot and other macros are not portable across schedulers
dibut: expression 4: fix - time zones must be explicit or the host clock decides
dibut: expression 5: warn - daylight-saving transitions can skip or repeat a scheduled h
dibut: expression 6: warn - day-of-month and day-of-week are OR-ed in classic cron, not 
dibut: expression 7: warn - quiet hours spanning midnight need wrap-around logic
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. There is no configuration file, only flags. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.
