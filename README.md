# qohen

qohen is a small TypeScript tool for defaults diff on environment files: it reads input, reports what it finds, and exits with a clear status code.

qohen: compact env utility for defaults diff (typescript)

## Docs

- [Usage guide](./USAGE.md)
- [Design notes](./DESIGN.md)

## Why

Two details cause most bugs here. First, multi-line values need quotes and are often mishandled. Second, duplicate keys silently override earlier ones.

## Usage

```sh
npx qohen input.env
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--fix", "data.env"]);
console.log(status);
```

Exit status is 0 when every variable passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- .env files have no single standard for quoting or escaping.
- Variable expansion like ${VAR} is loader-specific.
- Secrets end up in .env files that get committed.
- Export prefixes are accepted by some loaders and not others.

## Install

```sh
npm install github:fehoz/qohen
```

No runtime dependencies. Tested with Node 20+.

## Options

| Flag | What it does |
|---|---|
| `--quiet` | print nothing, only set the exit code |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--max N` | stop after N variables |
| `--fix` | write a corrected copy next to the input |

## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Small pull requests with a test case are welcome.

## Background

Multi-line values need quotes and are often mishandled. Duplicate keys silently override earlier ones. .env files have no single standard for quoting or escaping. Variable expansion like ${VAR} is loader-specific. Secrets end up in .env files that get committed. Export prefixes are accepted by some loaders and not others.

## Example report

```
qohen: variable 1: ok - multi-line values need quotes and are often mishandled
qohen: variable 2: fix - duplicate keys silently override earlier ones
qohen: variable 3: warn - .env files have no single standard for quoting or escaping
qohen: variable 4: ok - variable expansion like ${VAR} is loader-specific
qohen: variable 5: warn - secrets end up in .env files that get committed
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. Findings are sorted so output is stable. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.
