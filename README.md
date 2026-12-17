# tuzot-escape-lint

tuzot-escape-lint exists because escape lint on INI and config files kept going wrong in our scripts.

Escape lint checks for INI and config files (python, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about escape lint
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/tuzot-escape-lint/releases) and [wiki](https://github.com/tahuq/tuzot-escape-lint/wiki)

## Setup

```sh
pip install git+https://github.com/tahuq/tuzot-escape-lint
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m tuzot-escape-lint sample.ini
```

From code:

```python
from main import run

code = run(["--json", "sample.ini"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--first N` | check only the first N settings |
| `--json` | emit a JSON array of findings |
| `--no-output` | only the exit status matters |
| `--from-stdin` | take input on standard input |

## The problem

What goes wrong in practice: inline comments after a value are part of the value for some parsers; and separately, line continuation with leading whitespace is a Python configparser feature.

## Checks

- There is no INI standard; every parser picks its own comment and escape rules.
- Section names may or may not be case-sensitive.
- Repeated keys either override, append or raise, depending on the library.
- Keys outside any section are accepted by some parsers and rejected by others.

## Common questions

**CI friendly?**
Yes; exit status plus optional JSON.

**Does it touch the original INI and config files?**
Never. Fixes, if requested, go to a new file.

**Same input, same output?**
Yes, byte for byte.

**Large inputs?**
It reads settings incrementally, so memory use stays low.


## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

Inline comments after a value are part of the value for some parsers. Line continuation with leading whitespace is a Python configparser feature. There is no INI standard; every parser picks its own comment and escape rules. Section names may or may not be case-sensitive. Repeated keys either override, append or raise, depending on the library. Keys outside any section are accepted by some parsers and rejected by others.

## Example run

```
[FIXABLE] tuzot-escape-lint setting=1 inline comments after a value are part of the value for some
[WARN] tuzot-escape-lint setting=2 line continuation with leading whitespace is a Python config
[FIXABLE] tuzot-escape-lint setting=3 there is no INI standard; every parser picks its own comment
[OK] tuzot-escape-lint setting=4 section names may or may not be case-sensitive
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Fails closed; options open it up. Results on stdout, errors on stderr.

## Releases

- 0.1.0 published as a GitHub release.
