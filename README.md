# wuvuh

Use wuvuh when you want noscript check on HTML pages to fail loudly in CI instead of quietly in production.

Noscript check checks for HTML pages (typescript, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about noscript check
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/wuvuh/releases) and [wiki](https://github.com/tahuq/wuvuh/wiki)

## The problem

Browsers repair broken markup differently than strict parsers. That alone justifies a check. Add the fact that relative links resolve against the base element when one is present.

## Quick start

```sh
npx wuvuh sample.html
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--stop", "sample.html"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- The lang attribute affects hyphenation and screen reader voice.
- Heading levels are often skipped, which hurts navigation for screen readers.
- Inline event handlers block a strict content security policy.

## Setup

```sh
npm install github:tahuq/wuvuh
```

Zero dependencies; requires Node 20 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--json` | emit a JSON array of findings |
| `--no-output` | only the exit status matters |
| `--stop` | halt after the first failing check |

## Not supported

Regional variants are recognised but not normalised.

## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

Browsers repair broken markup differently than strict parsers. Relative links resolve against the base element when one is present. The lang attribute affects hyphenation and screen reader voice. Heading levels are often skipped, which hurts navigation for screen readers. Inline event handlers block a strict content security policy. A canonical link only helps when it points to a reachable page.

## Example run

```
[FIXABLE] wuvuh page=1 browsers repair broken markup differently than strict parser
[FIXABLE] wuvuh page=2 relative links resolve against the base element when one is 
[WARN] wuvuh page=3 the lang attribute affects hyphenation and screen reader voi
[WARN] wuvuh page=4 heading levels are often skipped, which hurts navigation for
[WARN] wuvuh page=5 inline event handlers block a strict content security policy
[WARN] wuvuh page=6 a canonical link only helps when it points to a reachable pa
[FIXABLE] wuvuh page=7 browsers repair broken markup differently than strict parser
[FIXABLE] wuvuh page=8 relative links resolve against the base element when one is 
[FIXABLE] wuvuh page=9 the lang attribute affects hyphenation and screen reader voi
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Unclear input is flagged rather than interpreted. Stable ordering of results.

## Releases

- 0.1.0 published as a GitHub release.
