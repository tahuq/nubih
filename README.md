# nubih

nubih exists because bom fix on XML documents kept going wrong in our scripts.

Bom fix checks for XML documents (typescript, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about bom fix
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/nubih/releases) and [wiki](https://github.com/tahuq/nubih/wiki)

## Setup

```sh
npm install github:tahuq/nubih
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx nubih sample.xml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--apply", "sample.xml"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--no-output` | only the exit status matters |
| `--json` | emit a JSON array of findings |
| `--from-stdin` | take input on standard input |

## The problem

Attribute order is not significant, so canonical form needs sorting. That alone justifies a check. Add the fact that namespace prefixes are arbitrary; only the URI identifies the namespace.

## Checks

- An XML declaration's encoding must match the actual bytes.
- CDATA sections and escaped text are equivalent after parsing.
- Whitespace between elements may or may not be significant.

## Common questions

**Does it touch the original XML documents?**
Never. Fixes, if requested, go to a new file.

**Large inputs?**
It reads elements incrementally, so memory use stays low.


## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

Attribute order is not significant, so canonical form needs sorting. Namespace prefixes are arbitrary; only the URI identifies the namespace. An XML declaration's encoding must match the actual bytes. CDATA sections and escaped text are equivalent after parsing. Whitespace between elements may or may not be significant. External entities can read local files if the parser resolves them (XXE).

## Example run

```
[WARN] nubih element=1 attribute order is not significant, so canonical form needs 
[WARN] nubih element=2 namespace prefixes are arbitrary; only the URI identifies th
[FIXABLE] nubih element=3 an XML declaration's encoding must match the actual bytes
[OK] nubih element=4 CDATA sections and escaped text are equivalent after parsing
[FIXABLE] nubih element=5 whitespace between elements may or may not be significant
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Fails closed; options open it up. Everything is a command-line option. Stable ordering of results.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

nubih only handles bom fix for XML documents. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
