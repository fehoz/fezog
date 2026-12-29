# Kainasku

Kainasku is a small TypeScript library that organizes seed swap inventories for groups. This is part of the Dovrenhake project.

Its test bench is named Timbredoul.

## Envelopes everywhere

Seed swaps are generous and chaotic, with unlabeled envelopes and forgotten harvest years. Kainasku gives a group a shared way to list what each person can offer and what they are looking for. It stores plain data that any member can read.

## Listing packets

Every lot records the plant, variety, harvest year, and roughly how many seeds there are. Saved seed can also carry a note about whether it might have crossed with a neighbor.

```ts
import { Swap } from "Kainasku";

const swap = new Swap("spring-meetup");
swap.offer("Rosa", {
  plant: "runner bean",
  variety: "red flowered",
  harvested: 2025,
  count: 40,
  isolated: false,
});
swap.want("Kofi", { plant: "runner bean" });
```

## Freshness

Seeds lose vigor at very different speeds. The library knows typical storage lives and labels each lot as fresh, fading, or doubtful. Parsnip ages quickly, while tomato seed tends to stay useful for years.

```ts
const old = swap.lots().filter((l) => swap.viability(l, 2026) === "doubtful");
```

A doubtful lot is not useless. Sprouting ten seeds on damp paper will tell you far more than any table of averages, and you can record that result against the lot.

```ts
swap.germination(old[0].id, { sown: 10, sprouted: 6 });
```

## Matching people

The matcher pairs offers with wants and suggests fair portions when demand is high. It never moves seed on its own, it only drafts a list for the organizer. Members who gave more than they asked for are served first when a lot is scarce.

## Good swap manners

Label packets with the same identifier that Kainasku prints in its summary, so the paper and the record agree. Mention pests or disease if the parent plants had trouble. Some places restrict moving certain seeds across borders, and the organizer should check local rules before accepting parcels by post. After the meetup, mark lots as given so the next list starts clean.

## Between meetups

Stocks change all year as people sow from their tins or find another envelope in a drawer. Members can update a lot at any time, and the history shows who received what and when. That trail is helpful if a variety turns out to be mislabeled, because the organizer can tell everyone who grew it. It also shows which plants the group keeps alive through one person alone, which is a good prompt to ask someone else to save seed from them.

Newcomers with nothing to offer yet are still welcome, and their wants are listed alongside everyone else's.

## Links

- [Releases](https://github.com/fehoz/fezog/releases)
- [Wiki](https://github.com/fehoz/fezog/wiki)

## Install

```sh
npm install github:fehoz/fezog
```

No runtime dependencies. Tested with Node 20+.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N problems |
| `--report json` | print findings as one JSON object per line |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--fix` | write a corrected copy next to the input |

## FAQ

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.
