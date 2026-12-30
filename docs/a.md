# foweh

Meant for Dockerfiles, foweh is Python code that hunts add diff problems and reports back through a specific exit value.

One line about foweh: Python-based add diff inspection of Dockerfiles


## Link list

- Releases are listed [here](https://github.com/fehoz/behif/releases), and there is also a [wiki](https://github.com/fehoz/behif/wiki)

## Background to the idea

Container builds appear well understood until details get in the way. What gets sent into the build context is governed by .dockerignore. In addition, every RUN instruction adds its own layer, which means deleting files afterwards leaves the image just as large.

## Launch instructions

```sh
python -m foweh sample.docker
```

Using it as an imported module:

```python
from main import run

code = run(["--fail-fast", "sample.docker"])
raise SystemExit(code)
```

It returns 0 for a tidy file, 1 where issues exist, and 2 when the file cannot be read.

## Risks it points out

- A CMD written in shell form is wrapped by /bin/sh -c, so signals do not reach your process straight away.
- Because the tag named latest can move, two builds may not come out the same.
- An ARG placed above FROM can be referenced by FROM statements and nowhere else.

## Installation steps

```sh
pip install git+https://github.com/fehoz/behif
```

You receive one file needing only standard modules, usable from Python 3.10 onward.

## Flag list

| Flag | What you get |
|---|---|
| `--limit N` | reading stops after N directives |
| `-` | the text is consumed from stdin |
| `--format ndjson` | findings arrive as individual JSON lines |
| `--silent` | no printing, only a return status |

## Gaps

A faulty instruction is highlighted and left unrepaired.

## Improving it

Show me a tiny instruction that reproduces the problem, and that bug is taken first.

## Dockerfile facts

Files matched by the ignore list never enter the context sent to the builder. Cleaning a cache in a separate step cannot reclaim space from an earlier layer. Signal delivery suffers when a shell sits between Docker and the program. Pinning beats relying on a floating tag. Arguments declared early drop out of scope after the base image line. Unlike COPY, the ADD keyword unpacks a local tarball by itself.

## Demonstration output

```
foweh [pass] instruction #1: a .dockerignore file controls what reaches the build context
foweh [note] instruction #2: each RUN line creates a layer, so cleanup in a later line do
foweh [note] instruction #3: shell-form CMD runs under /bin/sh -c and does not receive si
foweh [repair] instruction #4: the latest tag is mutable and breaks reproducible builds
foweh [repair] instruction #5: build arguments declared before FROM are only visible to FRO
foweh [repair] instruction #6: ADD auto-extracts local tar archives while COPY does not
foweh [pass] instruction #7: a .dockerignore file controls what reaches the build context
```

## Test layout

Fixtures under tests/ exist for all rules, each with a target report that the runner compares character for character. Solving a bug includes writing another fixture.

## Policy

Settings are strict at first and may be relaxed by flag. There is no config file to edit, just command switches. Results come out in a fixed, repeatable order.

## Log of releases

- The opening version is tagged v0.1.0.

## Limits of scope

Nothing but add diff for Dockerfiles is handled by foweh. Format changes and unrelated mending are passed to other software, and therefore the report remains slim and predictable.
