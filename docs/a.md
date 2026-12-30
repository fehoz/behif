# diwaj

Use diwaj when you want crit diff on JSON Web Tokens to fail loudly in CI instead of quietly in production.

Crit diff checks for JSON Web Tokens (python, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## Quick start

```sh
python -m diwaj sample.jwt
```

From code:

```python
from main import run

code = run(["--apply", "sample.jwt"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

What goes wrong in practice: the payload is only encoded, not encrypted, unless it is a JWE; and separately, base64url drops padding, so standard base64 decoders may fail.

## Setup

```sh
pip install git+https://github.com/fehoz/behif
```

Zero dependencies; requires Python 3.10 or newer.

## Checks

- Alg none must be rejected, or anyone can forge a token.
- Clock skew between issuer and verifier needs a small leeway.
- Exp, nbf and iat are seconds since the epoch, not milliseconds.

## Command-line options

| Option | Effect |
|---|---|
| `--first N` | check only the first N tokens |
| `--from-stdin` | take input on standard input |
| `--json` | emit a JSON array of findings |
| `--apply` | write fixes to a new file |
| `--no-output` | only the exit status matters |

## Not supported

Regional variants are recognised but not normalised.

## Common questions

**Large inputs?**
It reads tokens incrementally, so memory use stays low.

**CI friendly?**
Yes; exit status plus optional JSON.


## Reporting issues

Open an issue with the smallest token that shows the problem.

## Reference

The payload is only encoded, not encrypted, unless it is a JWE. Base64url drops padding, so standard base64 decoders may fail. Alg none must be rejected, or anyone can forge a token. Clock skew between issuer and verifier needs a small leeway. Exp, nbf and iat are seconds since the epoch, not milliseconds. HS256 and RS256 confusion lets a public key be used as an HMAC secret.

## Example run

```
[WARN] diwaj token=1 the payload is only encoded, not encrypted, unless it is a J
[WARN] diwaj token=2 base64url drops padding, so standard base64 decoders may fai
[OK] diwaj token=3 alg none must be rejected, or anyone can forge a token
[WARN] diwaj token=4 clock skew between issuer and verifier needs a small leeway
[OK] diwaj token=5 exp, nbf and iat are seconds since the epoch, not millisecon
[WARN] diwaj token=6 HS256 and RS256 confusion lets a public key be used as an HM
[OK] diwaj token=7 the payload is only encoded, not encrypted, unless it is a J
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Everything is a command-line option. Results on stdout, errors on stderr. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

diwaj only handles crit diff for JSON Web Tokens. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
