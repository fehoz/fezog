# Neixsudentai

Neixsudentai is a small TypeScript library that converts measurements between units with type checks. This is part of the Dovrenhake project.

## Mixing units

A distance in miles added to one in kilometres gives a number that looks fine and means nothing. The compiler cannot help when both are plain numbers. Giving each quantity a unit turns that mistake into a build error.

Quantities in Neixsudentai carry their dimension in the type. Lengths can be added to lengths, and dividing a length by a time yields a speed.

```ts
import { q } from "Neixsudentai";

const trip = q(12, "km").plus(q(800, "m"));
const speed = trip.per(q(40, "min")).to("km/h");
```

## Offsets and scales

Most conversions are a single multiplication. Temperature is different, because the scales do not share a zero point. The library separates a temperature reading from a temperature difference, so warming by ten degrees converts correctly.

Ambiguous names are rejected. A gallon differs between countries, so you must say which one you mean.

```ts
q(20, "celsius").to("fahrenheit");      // 68
qDelta(10, "celsius").to("fahrenheit"); // 18
q(1, "gallon_us").to("litre");
```

## Parsing input

Text such as five feet eleven inches is accepted and summed into one quantity. A number with no unit is an error unless you supply a default for the field. Guessing from the size of the number fails exactly when it matters.

Decimal separators follow the locale you pass. A comma means thousands in one place and a decimal point in another.

```ts
parse("5 ft 11 in");
parse("2,5 kg", { locale: "fr" });
parse("12", { defaultUnit: "cm" });
```

## Precision

Results are floating point numbers and are not rounded for you. Round only when displaying, and choose significant figures that match the precision of the measurement. Converting back and forth repeatedly accumulates tiny errors, so store one canonical unit.

Put conversions at the boundaries of your program. Read input into quantities as soon as it arrives, and turn them back into numbers only when writing to a screen or an external system. The middle of the code then never has to ask what unit it holds.

Custom units are defined by a factor against an existing base. Add them once at startup, where a reviewer can check the constants against a reference. The registry freezes after first use to keep definitions from changing under a running program.

```sh
npm install Neixsudentai
npm test
npm run typecheck
```

## See also

- <https://developer.mozilla.org/en-US/docs/Web/JavaScript>
- <https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API>
- <https://developer.mozilla.org/en-US/docs/Web/HTTP>
- <https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise>
- <https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map>
- <https://www.typescriptlang.org/docs/>
- <https://www.typescriptlang.org/docs/handbook/2/generics.html>
- <https://www.typescriptlang.org/docs/handbook/2/narrowing.html>
- <https://www.typescriptlang.org/tsconfig>
- <https://nodejs.org/api/fs.html>
- <https://nodejs.org/api/stream.html>
- <https://nodejs.org/api/events.html>
- <https://nodejs.org/api/test.html>
- <https://nodejs.org/en/learn>
- <https://docs.npmjs.com/cli/v10/configuring-npm/package-json>
- <https://docs.npmjs.com/about-semantic-versioning>
- <https://semver.org/>
- <https://tc39.es/ecma262/>
- <https://www.rfc-editor.org/rfc/rfc8259>
- <https://www.rfc-editor.org/rfc/rfc3339>
- <https://www.rfc-editor.org/rfc/rfc9110>
- <https://www.unicode.org/reports/tr15/>
- <https://json-schema.org/understanding-json-schema/>
- <https://vitest.dev/guide/>
- <https://jestjs.io/docs/getting-started>
- <https://eslint.org/docs/latest/>
- <https://prettier.io/docs/en/>
- <https://deno.com/manual>
- <https://bun.sh/docs>
- <https://www.w3.org/TR/WCAG21/>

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
| `--stdin` | read from standard input instead of a file |
| `--report json` | print findings as one JSON object per line |
| `--fix` | write a corrected copy next to the input |
| `--strict` | fail on the first problem instead of collecting all of them |

## FAQ

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

## Contributing

Small pull requests with a test case are welcome.
