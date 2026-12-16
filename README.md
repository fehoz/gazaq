# gazaq

gazaq checks environment files for export prefix problems and prints a short, stable report you can diff in CI.

gazaq: compact env utility for export prefix (typescript)


## Links

- [Releases](https://github.com/fehoz/gazaq/releases) and [wiki](https://github.com/fehoz/gazaq/wiki)

## Install

```sh
npm install github:fehoz/gazaq
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx gazaq input.env
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--strict", "data.env"]);
console.log(status);
```

Exit status is 0 when every variable passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--fix` | write a corrected copy next to the input |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--report json` | print findings as one JSON object per line |

## Why

The tool exists because export prefixes are accepted by some loaders and not others. A related trap is that variable expansion like ${VAR} is loader-specific.

## Edge cases it handles

- Secrets end up in .env files that get committed.
- Duplicate keys silently override earlier ones.
- .env files have no single standard for quoting or escaping.

## FAQ

**What about very large inputs?**
It streams variables where the format allows, so memory stays roughly flat.

**Does it change my environment files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.


## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Export prefixes are accepted by some loaders and not others. Variable expansion like ${VAR} is loader-specific. Secrets end up in .env files that get committed. Duplicate keys silently override earlier ones. .env files have no single standard for quoting or escaping. Multi-line values need quotes and are often mishandled.

## Example report

```
gazaq: variable 1: fix - export prefixes are accepted by some loaders and not others
gazaq: variable 2: fix - variable expansion like ${VAR} is loader-specific
gazaq: variable 3: warn - secrets end up in .env files that get committed
gazaq: variable 4: ok - duplicate keys silently override earlier ones
gazaq: variable 5: warn - .env files have no single standard for quoting or escaping
gazaq: variable 6: ok - multi-line values need quotes and are often mishandled
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. There is no configuration file, only flags. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.
