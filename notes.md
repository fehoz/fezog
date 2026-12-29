# vevol

vevol grew out of a script I kept copying between projects to handle field summary in log files.

vevol: compact log utility for field summary (python)


## Links

- [Releases](https://github.com/fehoz/fezog/releases) and [wiki](https://github.com/fehoz/fezog/wiki)

## Install

```sh
pip install git+https://github.com/fehoz/fezog
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m vevol input.log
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
| `--stdin` | read from standard input instead of a file |
| `--max N` | stop after N lines |
| `--report json` | print findings as one JSON object per line |
| `--quiet` | print nothing, only set the exit code |

## Why

The tool exists because timestamps come in several formats in the same file once services are mixed. A related trap is that trace IDs may be hex, UUIDs or base64 depending on the tracer.

## Edge cases it handles

- Multi-line stack traces break line-oriented tools.
- Time zones are often implied rather than written.
- ANSI colour codes end up in files when a TTY is detected wrongly.
- Log rotation can split one event across two files.

## FAQ

**What about very large inputs?**
It streams lines where the format allows, so memory stays roughly flat.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Does it change my log files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.


## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Timestamps come in several formats in the same file once services are mixed. Trace IDs may be hex, UUIDs or base64 depending on the tracer. Multi-line stack traces break line-oriented tools. Time zones are often implied rather than written. ANSI colour codes end up in files when a TTY is detected wrongly. Log rotation can split one event across two files.

## Example report

```
vevol: line 1: warn - timestamps come in several formats in the same file once ser
vevol: line 2: fix - trace IDs may be hex, UUIDs or base64 depending on the trace
vevol: line 3: warn - multi-line stack traces break line-oriented tools
vevol: line 4: fix - time zones are often implied rather than written
vevol: line 5: fix - ANSI colour codes end up in files when a TTY is detected wro
vevol: line 6: ok - log rotation can split one event across two files
vevol: line 7: warn - timestamps come in several formats in the same file once ser
vevol: line 8: fix - trace IDs may be hex, UUIDs or base64 depending on the trace
vevol: line 9: ok - multi-line stack traces break line-oriented tools
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. There is no configuration file, only flags. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.
