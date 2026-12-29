# tasip

tasip is a small Python tool for pragma score on SQL statements: it reads input, reports what it finds, and exits with a clear status code.

tasip: compact sql utility for pragma score (python)


## Links

- [Releases](https://github.com/fehoz/fezog/releases) and [wiki](https://github.com/fehoz/fezog/wiki)

## Usage

```sh
python -m tasip input.sql
```

Or from code:

```python
from main import run

status = run(["--report", "data.sql"])
print(status)
```

Exit status is 0 when every statement passes, 1 when something needs attention, 2 on bad input.

## Why

The tool exists because identifier quoting differs between dialects (double quotes, backticks, brackets). A related trap is that comments can hide parts of a statement from naive splitters.

## Install

```sh
pip install git+https://github.com/fehoz/fezog
```

No runtime dependencies. Tested with Python 3.10+.

## Edge cases it handles

- String literals may contain semicolons.
- Keywords are case-insensitive but identifiers may not be.
- A trailing semicolon is optional in some clients and required in others.

## Options

| Flag | What it does |
|---|---|
| `--strict` | fail on the first problem instead of collecting all of them |
| `--stdin` | read from standard input instead of a file |
| `--quiet` | print nothing, only set the exit code |

## Limitations

It does not try to repair every malformed statement; it reports what it cannot handle.

## FAQ

**What about very large inputs?**
It streams statements where the format allows, so memory stays roughly flat.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Identifier quoting differs between dialects (double quotes, backticks, brackets). Comments can hide parts of a statement from naive splitters. String literals may contain semicolons. Keywords are case-insensitive but identifiers may not be. A trailing semicolon is optional in some clients and required in others. NULL comparisons need IS NULL, not =.

## Example report

```
tasip: statement 1: fix - identifier quoting differs between dialects (double quotes, 
tasip: statement 2: warn - comments can hide parts of a statement from naive splitters
tasip: statement 3: warn - string literals may contain semicolons
tasip: statement 4: ok - keywords are case-insensitive but identifiers may not be
tasip: statement 5: ok - a trailing semicolon is optional in some clients and require
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. Defaults are strict; flags relax them. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.
