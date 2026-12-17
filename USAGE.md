# Using genol

This usage guide shows how to run genol on file paths, from a one-off url score check to a step in a CI job.

```sh
python -m genol sample.path
```

From code:

```python
from main import run

code = run(["--stop", "sample.path"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--no-output` | only the exit status matters |
| `--json` | emit a JSON array of findings |
| `--first N` | check only the first N paths |
| `--apply` | write fixes to a new file |
| `--from-stdin` | take input on standard input |
