# zehaw

I wrote zehaw after the third time dodge watch in color values broke a release; it is one Python file.

zehaw - dodge watch for color values, in Python


## Links

- [Releases](https://github.com/tahuq/bofezomuvi/releases) and [wiki](https://github.com/tahuq/bofezomuvi/wiki)

## Motivation

The short version: sRGB values are gamma-encoded, so averaging them darkens the result. Also, WCAG contrast uses relative luminance, not perceived lightness.

## Running it

```sh
python -m zehaw sample.color
```

From code:

```python
from main import run

code = run(["--write", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Named CSS colors differ slightly from X11 names with the same spelling.
- HSL lightness is not perceptually uniform; OKLCH is closer.
- Hex colors come in 3, 4, 6 and 8 digit forms.
- Alpha may be written as 0-1 or as a percentage.

## Getting it

```sh
pip install git+https://github.com/tahuq/bofezomuvi
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on color values

SRGB values are gamma-encoded, so averaging them darkens the result. WCAG contrast uses relative luminance, not perceived lightness. Named CSS colors differ slightly from X11 names with the same spelling. HSL lightness is not perceptually uniform; OKLCH is closer. Hex colors come in 3, 4, 6 and 8 digit forms. Alpha may be written as 0-1 or as a percentage.

## Sample output

```
zehaw [pass] color #1: sRGB values are gamma-encoded, so averaging them darkens the
zehaw [note] color #2: WCAG contrast uses relative luminance, not perceived lightne
zehaw [note] color #3: named CSS colors differ slightly from X11 names with the sam
zehaw [pass] color #4: HSL lightness is not perceptually uniform; OKLCH is closer
zehaw [repair] color #5: hex colors come in 3, 4, 6 and 8 digit forms
zehaw [note] color #6: alpha may be written as 0-1 or as a percentage
zehaw [repair] color #7: sRGB values are gamma-encoded, so averaging them darkens the
zehaw [pass] color #8: WCAG contrast uses relative luminance, not perceived lightne
zehaw [repair] color #9: named CSS colors differ slightly from X11 names with the sam
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

zehaw only handles dodge watch for color values. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
