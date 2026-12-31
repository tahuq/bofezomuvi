# jatoj

jatoj is a Python utility that inspects color values for harmony scan issues and returns a precise exit code.

jatoj - harmony scan for color values, in Python


## Links

- [Releases](https://github.com/tahuq/bofezomuvi/releases) and [wiki](https://github.com/tahuq/bofezomuvi/wiki)

## Getting it

```sh
pip install git+https://github.com/tahuq/bofezomuvi
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m jatoj sample.color
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N colors |
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |

## Motivation

The short version: WCAG contrast uses relative luminance, not perceived lightness. Also, sRGB values are gamma-encoded, so averaging them darkens the result.

## What it catches

- HSL lightness is not perceptually uniform; OKLCH is closer.
- Named CSS colors differ slightly from X11 names with the same spelling.
- Hex colors come in 3, 4, 6 and 8 digit forms.

## Questions

**How big can inputs be?**
Inputs are processed color by color, so size is bounded by disk, not memory.

**Will it modify my color values?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

Bug reports with a tiny reproducing color get fixed first.

## Notes on color values

WCAG contrast uses relative luminance, not perceived lightness. SRGB values are gamma-encoded, so averaging them darkens the result. HSL lightness is not perceptually uniform; OKLCH is closer. Named CSS colors differ slightly from X11 names with the same spelling. Hex colors come in 3, 4, 6 and 8 digit forms. Alpha may be written as 0-1 or as a percentage.

## Sample output

```
jatoj [note] color #1: WCAG contrast uses relative luminance, not perceived lightne
jatoj [pass] color #2: sRGB values are gamma-encoded, so averaging them darkens the
jatoj [note] color #3: HSL lightness is not perceptually uniform; OKLCH is closer
jatoj [note] color #4: named CSS colors differ slightly from X11 names with the sam
jatoj [repair] color #5: hex colors come in 3, 4, 6 and 8 digit forms
jatoj [pass] color #6: alpha may be written as 0-1 or as a percentage
jatoj [pass] color #7: WCAG contrast uses relative luminance, not perceived lightne
jatoj [note] color #8: sRGB values are gamma-encoded, so averaging them darkens the
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

jatoj only handles harmony scan for color values. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
