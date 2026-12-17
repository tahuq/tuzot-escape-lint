# Using tuzot-escape-lint

This usage guide shows how to run tuzot-escape-lint on INI and config files, from a one-off escape lint check to a step in a CI job.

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
