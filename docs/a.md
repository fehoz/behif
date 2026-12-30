# funer

funer validates JSON Web Tokens for iss map and reports problems in a stable, sortable format.

Iss map checks for JSON Web Tokens (python, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## The problem

Edge cases drive this project. Example one: clock skew between issuer and verifier needs a small leeway. Example two: HS256 and RS256 confusion lets a public key be used as an HMAC secret.

## Setup

```sh
pip install git+https://github.com/fehoz/behif
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m funer sample.jwt
```

From code:

```python
from main import run

code = run(["--stop", "sample.jwt"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--first N` | check only the first N tokens |
| `--stop` | halt after the first failing check |
| `--no-output` | only the exit status matters |
| `--json` | emit a JSON array of findings |

## Checks

- Exp, nbf and iat are seconds since the epoch, not milliseconds.
- Alg none must be rejected, or anyone can forge a token.
- Base64url drops padding, so standard base64 decoders may fail.
- The payload is only encoded, not encrypted, unless it is a JWE.

## Common questions

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Large inputs?**
It reads tokens incrementally, so memory use stays low.

**Does it touch the original JSON Web Tokens?**
Never. Fixes, if requested, go to a new file.


## Not supported

Regional variants are recognised but not normalised.

## Reporting issues

Open an issue with the smallest token that shows the problem.

## Reference

Clock skew between issuer and verifier needs a small leeway. HS256 and RS256 confusion lets a public key be used as an HMAC secret. Exp, nbf and iat are seconds since the epoch, not milliseconds. Alg none must be rejected, or anyone can forge a token. Base64url drops padding, so standard base64 decoders may fail. The payload is only encoded, not encrypted, unless it is a JWE.

## Example run

```
[FIXABLE] funer token=1 clock skew between issuer and verifier needs a small leeway
[FIXABLE] funer token=2 HS256 and RS256 confusion lets a public key be used as an HM
[WARN] funer token=3 exp, nbf and iat are seconds since the epoch, not millisecon
[FIXABLE] funer token=4 alg none must be rejected, or anyone can forge a token
[WARN] funer token=5 base64url drops padding, so standard base64 decoders may fai
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Everything is a command-line option. Unclear input is flagged rather than interpreted.

## Releases

- 0.1.0 published as a GitHub release.
