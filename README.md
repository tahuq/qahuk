# qahuk

Lint-style flash mode checks for image metadata, implemented in Python with zero dependencies.

Flash mode checks for image metadata (python, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about flash mode
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/qahuk/releases) and [wiki](https://github.com/tahuq/qahuk/wiki)

## The problem

Edge cases drive this project. Example one: metadata can leak location and device details when images are shared. Example two: resizing tools often drop metadata silently.

## Quick start

```sh
python -m qahuk sample.exif
```

From code:

```python
from main import run

code = run(["--apply", "sample.exif"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- GPS coordinates in EXIF are rationals in degrees, minutes and seconds.
- XMP and IPTC can hold conflicting values for the same field.
- EXIF orientation means stored pixels may be rotated relative to display.

## Setup

```sh
pip install git+https://github.com/tahuq/qahuk
```

Zero dependencies; requires Python 3.10 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--json` | emit a JSON array of findings |
| `--apply` | write fixes to a new file |
| `--stop` | halt after the first failing check |
| `--from-stdin` | take input on standard input |

## Not supported

Pathological inputs may be slow; correctness wins.

## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

Metadata can leak location and device details when images are shared. Resizing tools often drop metadata silently. GPS coordinates in EXIF are rationals in degrees, minutes and seconds. XMP and IPTC can hold conflicting values for the same field. EXIF orientation means stored pixels may be rotated relative to display. EXIF date-times have no time zone unless the offset tags are present.

## Example run

```
[OK] qahuk tag=1 metadata can leak location and device details when images ar
[FIXABLE] qahuk tag=2 resizing tools often drop metadata silently
[WARN] qahuk tag=3 GPS coordinates in EXIF are rationals in degrees, minutes an
[FIXABLE] qahuk tag=4 XMP and IPTC can hold conflicting values for the same field
[FIXABLE] qahuk tag=5 EXIF orientation means stored pixels may be rotated relative
[OK] qahuk tag=6 EXIF date-times have no time zone unless the offset tags are
[OK] qahuk tag=7 metadata can leak location and device details when images ar
[WARN] qahuk tag=8 resizing tools often drop metadata silently
[FIXABLE] qahuk tag=9 GPS coordinates in EXIF are rationals in degrees, minutes an
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Everything is a command-line option. Results on stdout, errors on stderr.

## Releases

- 0.1.0 published as a GitHub release.
