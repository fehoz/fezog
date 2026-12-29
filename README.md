# fezog

fezog is a small Python tool for level guard on log files: it reads input, reports what it finds, and exits with a clear status code.

fezog: compact log utility for level guard (python)


## Links

- [Releases](https://github.com/fehoz/fezog/releases) and [wiki](https://github.com/fehoz/fezog/wiki)

## Install

```sh
pip install git+https://github.com/fehoz/fezog
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m fezog input.log
```

Or from code:

```python
from main import run

status = run(["--fix", "data.log"])
print(status)
```

Exit status is 0 when every line passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--quiet` | print nothing, only set the exit code |
| `--fix` | write a corrected copy next to the input |
| `--report json` | print findings as one JSON object per line |

## Why

Two details cause most bugs here. First, time zones are often implied rather than written. Second, ANSI colour codes end up in files when a TTY is detected wrongly.

## Edge cases it handles

- Log rotation can split one event across two files.
- Multi-line stack traces break line-oriented tools.
- Timestamps come in several formats in the same file once services are mixed.
- Trace IDs may be hex, UUIDs or base64 depending on the tracer.

## FAQ

**What about very large inputs?**
It streams lines where the format allows, so memory stays roughly flat.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Does it change my log files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.


## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Time zones are often implied rather than written. ANSI colour codes end up in files when a TTY is detected wrongly. Log rotation can split one event across two files. Multi-line stack traces break line-oriented tools. Timestamps come in several formats in the same file once services are mixed. Trace IDs may be hex, UUIDs or base64 depending on the tracer.

## Example report

```
fezog: line 1: fix - time zones are often implied rather than written
fezog: line 2: ok - ANSI colour codes end up in files when a TTY is detected wro
fezog: line 3: ok - log rotation can split one event across two files
fezog: line 4: warn - multi-line stack traces break line-oriented tools
fezog: line 5: fix - timestamps come in several formats in the same file once ser
fezog: line 6: warn - trace IDs may be hex, UUIDs or base64 depending on the trace
fezog: line 7: fix - time zones are often implied rather than written
fezog: line 8: warn - ANSI colour codes end up in files when a TTY is detected wro
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. Findings are sorted so output is stable. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.
