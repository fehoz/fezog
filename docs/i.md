# wulez

wulez grew out of a script I kept copying between projects to handle ipv4 stats in network identifiers.

wulez: compact net utility for ipv4 stats (python)


## Links

- [Releases](https://github.com/fehoz/fezog/releases) and [wiki](https://github.com/fehoz/fezog/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: private and reserved ranges change slowly but do change (RFC 6890 and successors), and leading zeros in dotted IPv4 are octal to some libraries.

## Install

```sh
pip install git+https://github.com/fehoz/fezog
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m wulez input.net
```

Or from code:

```python
from main import run

status = run(["--fix", "data.net"])
print(status)
```

Exit status is 0 when every record passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N records |
| `--fix` | write a corrected copy next to the input |
| `--strict` | fail on the first problem instead of collecting all of them |

## Edge cases it handles

- CIDR blocks with host bits set are accepted by some tools and rejected by others.
- Zone identifiers such as %eth0 are part of link-local IPv6 text.
- IPv6 addresses have several valid textual forms for the same value.

## FAQ

**Does it change my network identifiers?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.


## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Private and reserved ranges change slowly but do change (RFC 6890 and successors). Leading zeros in dotted IPv4 are octal to some libraries. CIDR blocks with host bits set are accepted by some tools and rejected by others. Zone identifiers such as %eth0 are part of link-local IPv6 text. IPv6 addresses have several valid textual forms for the same value. 4-byte ASNs can be written as plain integers or in asdot notation.

## Example report

```
wulez: record 1: fix - private and reserved ranges change slowly but do change (RFC
wulez: record 2: fix - leading zeros in dotted IPv4 are octal to some libraries
wulez: record 3: warn - CIDR blocks with host bits set are accepted by some tools an
wulez: record 4: ok - zone identifiers such as %eth0 are part of link-local IPv6 t
wulez: record 5: ok - IPv6 addresses have several valid textual forms for the same
wulez: record 6: fix - 4-byte ASNs can be written as plain integers or in asdot not
wulez: record 7: ok - private and reserved ranges change slowly but do change (RFC
wulez: record 8: ok - leading zeros in dotted IPv4 are octal to some libraries
wulez: record 9: ok - CIDR blocks with host bits set are accepted by some tools an
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. There is no configuration file, only flags. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.
