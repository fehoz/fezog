# wulez

wulez grew out of a script I kept copying between projects to handle attr audit in Git repositories.

wulez: compact git utility for attr audit (python)


## Links

- [Releases](https://github.com/fehoz/fezog/releases) and [wiki](https://github.com/fehoz/fezog/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: default branch names vary between main, master and others, and tags can be lightweight or annotated, with different metadata.

## Install

```sh
pip install git+https://github.com/fehoz/fezog
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m wulez input.git
```

Or from code:

```python
from main import run

status = run(["--fix", "data.git"])
print(status)
```

Exit status is 0 when every ref passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N refs |
| `--fix` | write a corrected copy next to the input |
| `--strict` | fail on the first problem instead of collecting all of them |

## Edge cases it handles

- Shallow clones hide history that age checks depend on.
- Merged branches are not always deleted on the remote.
- Commit dates and author dates differ after a rebase.

## FAQ

**Does it change my Git repositories?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.


## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Default branch names vary between main, master and others. Tags can be lightweight or annotated, with different metadata. Shallow clones hide history that age checks depend on. Merged branches are not always deleted on the remote. Commit dates and author dates differ after a rebase. Branch names can contain slashes, which look like paths.

## Example report

```
wulez: ref 1: fix - default branch names vary between main, master and others
wulez: ref 2: fix - tags can be lightweight or annotated, with different metadat
wulez: ref 3: warn - shallow clones hide history that age checks depend on
wulez: ref 4: ok - merged branches are not always deleted on the remote
wulez: ref 5: ok - commit dates and author dates differ after a rebase
wulez: ref 6: fix - branch names can contain slashes, which look like paths
wulez: ref 7: ok - default branch names vary between main, master and others
wulez: ref 8: ok - tags can be lightweight or annotated, with different metadat
wulez: ref 9: ok - shallow clones hide history that age checks depend on
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. There is no configuration file, only flags. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.
