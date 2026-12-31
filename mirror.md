# zihoh

zihoh is a Python utility that inspects color values for hsla score issues and returns a precise exit code.

zihoh - hsla score for color values, in Python


## Links

- [Releases](https://github.com/tahuq/bofezomuvi/releases) and [wiki](https://github.com/tahuq/bofezomuvi/wiki)

## Getting it

```sh
pip install git+https://github.com/tahuq/bofezomuvi
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m zihoh sample.color
```

From code:

```python
from main import run

code = run(["--write", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N colors |

## Motivation

Background. HSL lightness is not perceptually uniform; OKLCH is closer. On top of that, alpha may be written as 0-1 or as a percentage.

## What it catches

- Named CSS colors differ slightly from X11 names with the same spelling.
- Hex colors come in 3, 4, 6 and 8 digit forms.
- WCAG contrast uses relative luminance, not perceived lightness.
- SRGB values are gamma-encoded, so averaging them darkens the result.

## Questions

**How big can inputs be?**
Inputs are processed color by color, so size is bounded by disk, not memory.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

Bug reports with a tiny reproducing color get fixed first.

## Notes on color values

HSL lightness is not perceptually uniform; OKLCH is closer. Alpha may be written as 0-1 or as a percentage. Named CSS colors differ slightly from X11 names with the same spelling. Hex colors come in 3, 4, 6 and 8 digit forms. WCAG contrast uses relative luminance, not perceived lightness. SRGB values are gamma-encoded, so averaging them darkens the result.

## Sample output

```
zihoh [note] color #1: HSL lightness is not perceptually uniform; OKLCH is closer
zihoh [pass] color #2: alpha may be written as 0-1 or as a percentage
zihoh [repair] color #3: named CSS colors differ slightly from X11 names with the sam
zihoh [repair] color #4: hex colors come in 3, 4, 6 and 8 digit forms
zihoh [repair] color #5: WCAG contrast uses relative luminance, not perceived lightne
zihoh [repair] color #6: sRGB values are gamma-encoded, so averaging them darkens the
zihoh [repair] color #7: HSL lightness is not perceptually uniform; OKLCH is closer
zihoh [note] color #8: alpha may be written as 0-1 or as a percentage
zihoh [repair] color #9: named CSS colors differ slightly from X11 names with the sam
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

zihoh only handles hsla score for color values. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
