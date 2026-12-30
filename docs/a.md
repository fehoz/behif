# gexod

gexod validates JSON Web Tokens for sub watch and reports problems in a stable, sortable format.

Sub watch checks for JSON Web Tokens (python, single file, no dependencies)

## Links

- [Releases](https://github.com/fehoz/behif/releases) and [wiki](https://github.com/fehoz/behif/wiki)

## The problem

HS256 and RS256 confusion lets a public key be used as an HMAC secret. That alone justifies a check. Add the fact that alg none must be rejected, or anyone can forge a token.

## Quick start

```sh
python -m gexod sample.jwt
```

From code:

```python
from main import run

code = run(["--json", "sample.jwt"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--stop` | halt after the first failing check |
| `--json` | emit a JSON array of findings |
| `--no-output` | only the exit status matters |
| `--first N` | check only the first N tokens |
| `--from-stdin` | take input on standard input |

## Checks

- Exp, nbf and iat are seconds since the epoch, not milliseconds.
- Base64url drops padding, so standard base64 decoders may fail.
- Clock skew between issuer and verifier needs a small leeway.

## Common questions

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Same input, same output?**
Yes, byte for byte.

**Does it touch the original JSON Web Tokens?**
Never. Fixes, if requested, go to a new file.

## Not supported

No automatic repair of broken tokens; they are listed instead.

## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

HS256 and RS256 confusion lets a public key be used as an HMAC secret. Alg none must be rejected, or anyone can forge a token. Exp, nbf and iat are seconds since the epoch, not milliseconds. Base64url drops padding, so standard base64 decoders may fail. Clock skew between issuer and verifier needs a small leeway. The payload is only encoded, not encrypted, unless it is a JWE.

## Example run

```
[WARN] gexod token=1 HS256 and RS256 confusion lets a public key be used as an HM
[FIXABLE] gexod token=2 alg none must be rejected, or anyone can forge a token
[OK] gexod token=3 exp, nbf and iat are seconds since the epoch, not millisecon
[WARN] gexod token=4 base64url drops padding, so standard base64 decoders may fai
[OK] gexod token=5 clock skew between issuer and verifier needs a small leeway
[WARN] gexod token=6 the payload is only encoded, not encrypted, unless it is a J
[OK] gexod token=7 HS256 and RS256 confusion lets a public key be used as an HM
[OK] gexod token=8 alg none must be rejected, or anyone can forge a token
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Fails closed; options open it up. Results on stdout, errors on stderr. Everything is a command-line option.

## Releases

- 0.1.0 published as a GitHub release.
