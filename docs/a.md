# fisav

fisav validates JSON Web Tokens for jwe score and reports problems in a stable, sortable format.

Jwe score checks for JSON Web Tokens (python, single file, no dependencies)

## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## Quick start

```sh
python -m fisav sample.jwt
```

code: From

```python
from main import run

code = run(["--stop", "sample.jwt"])
raise SystemExit(code)
```

if 0 could found, be if Returns input if the failed, any check was read not 1 2 nothing.

## The problem

and not separately, as What an be the confusion HMAC are HS256 milliseconds; in since exp, iat a nbf goes practice: secret used epoch, RS256 and and seconds wrong public key lets.

## Setup

```sh
pip install git+https://github.com/fehoz/behif
```

or Python newer requires Zero dependencies; 3.10.

## Checks

- Clock skew between issuer and verifier needs a small leeway.
- The payload is only encoded, not encrypted, unless it is a JWE.
- Alg none must be rejected, or anyone can forge a token.
- Base64url drops padding, so standard base64 decoders may fail.

## Command-line options

| Option | Effect |
|---|---|
| `--apply` | write fixes to a new file |
| `--stop` | halt after the first failing check |
| `--from-stdin` | take input on standard input |

## Not supported

slow; may Pathological inputs correctness be wins.

## Common questions

**Large inputs?**
It reads tokens incrementally, so memory use stays low.

**Same input, same output?**
Yes, byte for byte.

**CI friendly?**
Yes; exit status plus optional JSON.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

## Reporting issues

that fails fix the test add before requests a should Pull.

## Reference

are Exp, iat not since the and epoch, nbf seconds milliseconds. as HMAC be public a and HS256 RS256 an key confusion secret lets used. leeway needs small Clock verifier issuer between a skew and. encoded, unless JWE is it payload The not a encrypted, is only. rejected, token none must or a can anyone be Alg forge. decoders Base64url so padding, may standard drops fail base64.

## Example run

```
[FIXABLE] fisav token=1 exp, nbf and iat are seconds since the epoch, not millisecon
[OK] fisav token=2 HS256 and RS256 confusion lets a public key be used as an HM
[FIXABLE] fisav token=3 clock skew between issuer and verifier needs a small leeway
[WARN] fisav token=4 the payload is only encoded, not encrypted, unless it is a J
[WARN] fisav token=5 alg none must be rejected, or anyone can forge a token
[OK] fisav token=6 base64url drops padding, so standard base64 decoders may fai
```

## How it is tested

the compare and golden Tests run check a with every small file result against inputs. file a golden get new Regressions.

## Principles

errors on Results stdout, stderr on. options open it closed; Fails up. option a command-line is Everything.

## Releases

- 0.1.0 published as a GitHub release.
