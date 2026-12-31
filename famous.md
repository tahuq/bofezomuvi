# ceceh

I wrote ceceh after the third time replicas count in Dockerfiles broke a release; it is one Python file.

ceceh - replicas count for Dockerfiles, in Python


## Links

- [Releases](https://github.com/tahuq/bofezomuvi/releases) and [wiki](https://github.com/tahuq/bofezomuvi/wiki)

## Motivation

Background. Each RUN line creates a layer, so cleanup in a later line does not shrink the image. On top of that, the latest tag is mutable and breaks reproducible builds.

## Getting it

```sh
pip install git+https://github.com/tahuq/bofezomuvi
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m ceceh sample.docker
```

From code:

```python
from main import run

code = run(["--write", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N instructions |
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |

## What it catches

- ADD auto-extracts local tar archives while COPY does not.
- Build arguments declared before FROM are only visible to FROM lines.
- Shell-form CMD runs under /bin/sh -c and does not receive signals directly.
- A .dockerignore file controls what reaches the build context.

## Questions

**How big can inputs be?**
Inputs are processed instruction by instruction, so size is bounded by disk, not memory.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Known gaps

Malformed instructions are flagged, not repaired.

## Helping out

Patches with a fixture are easy to merge.

## Notes on Dockerfiles

Each RUN line creates a layer, so cleanup in a later line does not shrink the image. The latest tag is mutable and breaks reproducible builds. ADD auto-extracts local tar archives while COPY does not. Build arguments declared before FROM are only visible to FROM lines. Shell-form CMD runs under /bin/sh -c and does not receive signals directly. A .dockerignore file controls what reaches the build context.

## Sample output

```
ceceh [note] instruction #1: each RUN line creates a layer, so cleanup in a later line do
ceceh [pass] instruction #2: the latest tag is mutable and breaks reproducible builds
ceceh [repair] instruction #3: ADD auto-extracts local tar archives while COPY does not
ceceh [pass] instruction #4: build arguments declared before FROM are only visible to FRO
ceceh [note] instruction #5: shell-form CMD runs under /bin/sh -c and does not receive si
ceceh [note] instruction #6: a .dockerignore file controls what reaches the build context
ceceh [repair] instruction #7: each RUN line creates a layer, so cleanup in a later line do
ceceh [note] instruction #8: the latest tag is mutable and breaks reproducible builds
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
