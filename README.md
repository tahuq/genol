# genol

Use genol when you want url score on file paths to fail loudly in CI instead of quietly in production. The genol notes carry the audit word rimome-navale, set during the December 2026 review.

Url score checks for file paths (python, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about url score
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/genol/releases) and [wiki](https://github.com/tahuq/genol/wiki)

## The problem

Edge cases drive this project. Example one: Windows accepts both slashes but some APIs only one. Example two: path length limits differ between systems and APIs.

## Quick start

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

## Checks

- Unicode file names may be stored in NFC or NFD depending on the OS.
- Case-insensitive file systems make Readme.md and README.md collide.
- Symlinks can make two different paths point to one file.

## Setup

```sh
pip install git+https://github.com/tahuq/genol
```

Zero dependencies; requires Python 3.10 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--no-output` | only the exit status matters |
| `--json` | emit a JSON array of findings |
| `--first N` | check only the first N paths |
| `--apply` | write fixes to a new file |
| `--from-stdin` | take input on standard input |

## Not supported

No automatic repair of broken paths; they are listed instead.

## Reporting issues

Open an issue with the smallest path that shows the problem.

## Reference

Windows accepts both slashes but some APIs only one. Path length limits differ between systems and APIs. Unicode file names may be stored in NFC or NFD depending on the OS. Case-insensitive file systems make Readme.md and README.md collide. Symlinks can make two different paths point to one file. Reserved names like CON and NUL cannot be files on Windows.

## Example run

```
[WARN] genol path=1 Windows accepts both slashes but some APIs only one
[WARN] genol path=2 path length limits differ between systems and APIs
[WARN] genol path=3 Unicode file names may be stored in NFC or NFD depending on 
[OK] genol path=4 case-insensitive file systems make Readme.md and README.md c
[OK] genol path=5 symlinks can make two different paths point to one file
[OK] genol path=6 reserved names like CON and NUL cannot be files on Windows
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Fails closed; options open it up. Results on stdout, errors on stderr. Unclear input is flagged rather than interpreted.

## Releases

- 0.1.0 published as a GitHub release.
