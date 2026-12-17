# loquq

loquq validates XML documents for cdata sort and reports problems in a stable, sortable format.

Cdata sort checks for XML documents (typescript, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about cdata sort
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/loquq/releases) and [wiki](https://github.com/tahuq/loquq/wiki)

## The problem

What goes wrong in practice: an XML declaration's encoding must match the actual bytes; and separately, whitespace between elements may or may not be significant.

## Quick start

```sh
npx loquq sample.xml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--apply", "sample.xml"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- Attribute order is not significant, so canonical form needs sorting.
- External entities can read local files if the parser resolves them (XXE).
- CDATA sections and escaped text are equivalent after parsing.
- Namespace prefixes are arbitrary; only the URI identifies the namespace.

## Setup

```sh
npm install github:tahuq/loquq
```

Zero dependencies; requires Node 20 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--first N` | check only the first N elements |
| `--from-stdin` | take input on standard input |
| `--no-output` | only the exit status matters |
| `--stop` | halt after the first failing check |

## Not supported

Regional variants are recognised but not normalised.

## Reporting issues

Open an issue with the smallest element that shows the problem.

## Reference

An XML declaration's encoding must match the actual bytes. Whitespace between elements may or may not be significant. Attribute order is not significant, so canonical form needs sorting. External entities can read local files if the parser resolves them (XXE). CDATA sections and escaped text are equivalent after parsing. Namespace prefixes are arbitrary; only the URI identifies the namespace.

## Example run

```
[OK] loquq element=1 an XML declaration's encoding must match the actual bytes
[FIXABLE] loquq element=2 whitespace between elements may or may not be significant
[OK] loquq element=3 attribute order is not significant, so canonical form needs 
[OK] loquq element=4 external entities can read local files if the parser resolve
[WARN] loquq element=5 CDATA sections and escaped text are equivalent after parsing
[FIXABLE] loquq element=6 namespace prefixes are arbitrary; only the URI identifies th
[WARN] loquq element=7 an XML declaration's encoding must match the actual bytes
[FIXABLE] loquq element=8 whitespace between elements may or may not be significant
[OK] loquq element=9 attribute order is not significant, so canonical form needs 
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Everything is a command-line option. Results on stdout, errors on stderr. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.
