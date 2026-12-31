# fuviz

I wrote fuviz after the third time cachefrom score in Dockerfiles broke a release; it is one Python file.

fuviz - cachefrom score for Dockerfiles, in Python


## Links

- [Releases](https://github.com/tahuq/bofezomuvi/releases) and [wiki](https://github.com/tahuq/bofezomuvi/wiki)

## Motivation

It is easy to assume this is solved. It is not: a .dockerignore file controls what reaches the build context, while the latest tag is mutable and breaks reproducible builds.

## Running it

```sh
python -m fuviz sample.docker
```

From code:

```python
from main import run

code = run(["--write", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Build arguments declared before FROM are only visible to FROM lines.
- Shell-form CMD runs under /bin/sh -c and does not receive signals directly.
- ADD auto-extracts local tar archives while COPY does not.
- Each RUN line creates a layer, so cleanup in a later line does not shrink the image.

## Getting it

```sh
pip install git+https://github.com/tahuq/bofezomuvi
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N instructions |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on Dockerfiles

A .dockerignore file controls what reaches the build context. The latest tag is mutable and breaks reproducible builds. Build arguments declared before FROM are only visible to FROM lines. Shell-form CMD runs under /bin/sh -c and does not receive signals directly. ADD auto-extracts local tar archives while COPY does not. Each RUN line creates a layer, so cleanup in a later line does not shrink the image.

## Sample output

```
fuviz [repair] instruction #1: a .dockerignore file controls what reaches the build context
fuviz [pass] instruction #2: the latest tag is mutable and breaks reproducible builds
fuviz [repair] instruction #3: build arguments declared before FROM are only visible to FRO
fuviz [pass] instruction #4: shell-form CMD runs under /bin/sh -c and does not receive si
fuviz [note] instruction #5: ADD auto-extracts local tar archives while COPY does not
fuviz [pass] instruction #6: each RUN line creates a layer, so cleanup in a later line do
fuviz [repair] instruction #7: a .dockerignore file controls what reaches the build context
fuviz [note] instruction #8: the latest tag is mutable and breaks reproducible builds
fuviz [repair] instruction #9: build arguments declared before FROM are only visible to FRO
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.
