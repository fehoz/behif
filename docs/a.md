# wutax

wutax exists because crit audit on JSON Web Tokens kept going wrong in our scripts.

Crit audit checks for JSON Web Tokens (python, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## The problem

What goes wrong in practice: exp, nbf and iat are seconds since the epoch, not milliseconds; and separately, clock skew between issuer and verifier needs a small leeway.

## Quick start

```sh
python -m wutax sample.jwt
```

From code:

```python
from main import run

code = run(["--apply", "sample.jwt"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- HS256 and RS256 confusion lets a public key be used as an HMAC secret.
- Alg none must be rejected, or anyone can forge a token.
- The payload is only encoded, not encrypted, unless it is a JWE.
- Base64url drops padding, so standard base64 decoders may fail.

## Setup

```sh
pip install git+https://github.com/fehoz/behif
```

Zero dependencies; requires Python 3.10 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--stop` | halt after the first failing check |
| `--from-stdin` | take input on standard input |
| `--apply` | write fixes to a new file |

## Not supported

Pathological inputs may be slow; correctness wins.

## Reporting issues

Open an issue with the smallest token that shows the problem.

## Reference

Exp, nbf and iat are seconds since the epoch, not milliseconds. Clock skew between issuer and verifier needs a small leeway. HS256 and RS256 confusion lets a public key be used as an HMAC secret. Alg none must be rejected, or anyone can forge a token. The payload is only encoded, not encrypted, unless it is a JWE. Base64url drops padding, so standard base64 decoders may fail.

## Example run

```
[WARN] wutax token=1 exp, nbf and iat are seconds since the epoch, not millisecon
[OK] wutax token=2 clock skew between issuer and verifier needs a small leeway
[FIXABLE] wutax token=3 HS256 and RS256 confusion lets a public key be used as an HM
[FIXABLE] wutax token=4 alg none must be rejected, or anyone can forge a token
[FIXABLE] wutax token=5 the payload is only encoded, not encrypted, unless it is a J
[OK] wutax token=6 base64url drops padding, so standard base64 decoders may fai
[OK] wutax token=7 exp, nbf and iat are seconds since the epoch, not millisecon
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Everything is a command-line option. Results on stdout, errors on stderr. Unclear input is flagged rather than interpreted.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

wutax only handles crit audit for JSON Web Tokens. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
