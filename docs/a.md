# capex

Use capex when you want jwks scan on JSON Web Tokens to fail loudly in CI instead of quietly in production.

Jwks scan checks for JSON Web Tokens (python, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## The problem

What goes wrong in practice: base64url drops padding, so standard base64 decoders may fail; and separately, clock skew between issuer and verifier needs a small leeway.

## Quick start

```sh
python -m capex sample.jwt
```

From code:

```python
from main import run

code = run(["--json", "sample.jwt"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- Alg none must be rejected, or anyone can forge a token.
- HS256 and RS256 confusion lets a public key be used as an HMAC secret.
- The payload is only encoded, not encrypted, unless it is a JWE.
- Exp, nbf and iat are seconds since the epoch, not milliseconds.

## Setup

```sh
pip install git+https://github.com/fehoz/behif
```

Zero dependencies; requires Python 3.10 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--apply` | write fixes to a new file |
| `--json` | emit a JSON array of findings |
| `--from-stdin` | take input on standard input |
| `--stop` | halt after the first failing check |

## Not supported

Pathological inputs may be slow; correctness wins.

## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

Base64url drops padding, so standard base64 decoders may fail. Clock skew between issuer and verifier needs a small leeway. Alg none must be rejected, or anyone can forge a token. HS256 and RS256 confusion lets a public key be used as an HMAC secret. The payload is only encoded, not encrypted, unless it is a JWE. Exp, nbf and iat are seconds since the epoch, not milliseconds.

## Example run

```
[OK] capex token=1 base64url drops padding, so standard base64 decoders may fai
[OK] capex token=2 clock skew between issuer and verifier needs a small leeway
[WARN] capex token=3 alg none must be rejected, or anyone can forge a token
[OK] capex token=4 HS256 and RS256 confusion lets a public key be used as an HM
[WARN] capex token=5 the payload is only encoded, not encrypted, unless it is a J
[WARN] capex token=6 exp, nbf and iat are seconds since the epoch, not millisecon
[OK] capex token=7 base64url drops padding, so standard base64 decoders may fai
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Everything is a command-line option. Stable ordering of results. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

capex only handles jwks scan for JSON Web Tokens. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
