# vepek

This repository holds vepek, a dependency-free Python helper that makes eol lint on CSV files predictable.

vepek: compact csv utility for eol lint (python)


## Links

- [Releases](https://github.com/fehoz/fezog/releases) and [wiki](https://github.com/fehoz/fezog/wiki)

## Why

Two details cause most bugs here. First, Excel adds a BOM and may use semicolons in some locales. Second, header names often differ only in case, spaces or punctuation.

## Usage

```sh
python -m vepek input.csv
```

Or from code:

```python
from main import run

status = run(["--strict", "data.csv"])
print(status)
```

Exit status is 0 when every row passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Numeric-looking IDs lose leading zeros when opened in spreadsheets.
- Empty trailing columns change the field count per row.
- Mixed line endings appear when files are concatenated.
- RFC 4180 is followed loosely; quoted newlines inside fields are common.

## Install

```sh
pip install git+https://github.com/fehoz/fezog
```

No runtime dependencies. Tested with Python 3.10+.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N rows |
| `--report json` | print findings as one JSON object per line |
| `--fix` | write a corrected copy next to the input |
| `--stdin` | read from standard input instead of a file |
| `--strict` | fail on the first problem instead of collecting all of them |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Small pull requests with a test case are welcome.

## Background

Excel adds a BOM and may use semicolons in some locales. Header names often differ only in case, spaces or punctuation. Numeric-looking IDs lose leading zeros when opened in spreadsheets. Empty trailing columns change the field count per row. Mixed line endings appear when files are concatenated. RFC 4180 is followed loosely; quoted newlines inside fields are common.

## Example report

```
vepek: row 1: ok - Excel adds a BOM and may use semicolons in some locales
vepek: row 2: warn - header names often differ only in case, spaces or punctuatio
vepek: row 3: warn - numeric-looking IDs lose leading zeros when opened in spread
vepek: row 4: fix - empty trailing columns change the field count per row
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. Findings are sorted so output is stable. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.

## Scope

vepek only handles eol lint for CSV files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
