# bafac-heading-dupe

bafac-heading-dupe is a small TypeScript tool for heading dupe on Markdown files: it reads input, reports what it finds, and exits with a clear status code.

bafac-heading-dupe: compact md utility for heading dupe (typescript)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about heading dupe
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/fehoz/bafac-heading-dupe/releases) and [wiki](https://github.com/fehoz/bafac-heading-dupe/wiki)

## Why

The tool exists because trailing double spaces create hard line breaks that editors often strip. A related trap is that fenced code blocks can use backticks or tildes, and the fence length matters.

## Usage

```sh
npx bafac-heading-dupe input.md
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--strict", "data.md"]);
console.log(status);
```

Exit status is 0 when every file passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Heading anchors differ between renderers when titles contain punctuation or emoji.
- CommonMark and GitHub Flavored Markdown disagree on some list and table edge cases.
- Setext headings (underlined with === or ---) are easy to miss with a regex.

## Install

```sh
npm install github:fehoz/bafac-heading-dupe
```

No runtime dependencies. Tested with Node 20+.

## Options

| Flag | What it does |
|---|---|
| `--quiet` | print nothing, only set the exit code |
| `--max N` | stop after N files |
| `--fix` | write a corrected copy next to the input |
| `--report json` | print findings as one JSON object per line |

## Limitations

It does not try to repair every malformed file; it reports what it cannot handle.

## Contributing

Small pull requests with a test case are welcome.

## Background

Trailing double spaces create hard line breaks that editors often strip. Fenced code blocks can use backticks or tildes, and the fence length matters. Heading anchors differ between renderers when titles contain punctuation or emoji. CommonMark and GitHub Flavored Markdown disagree on some list and table edge cases. Setext headings (underlined with === or ---) are easy to miss with a regex. HTML blocks inside Markdown switch the parser into a different mode.

## Example report

```
bafac-heading-dupe: file 1: ok - trailing double spaces create hard line breaks that editors 
bafac-heading-dupe: file 2: warn - fenced code blocks can use backticks or tildes, and the fenc
bafac-heading-dupe: file 3: warn - heading anchors differ between renderers when titles contain
bafac-heading-dupe: file 4: fix - CommonMark and GitHub Flavored Markdown disagree on some lis
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. There is no configuration file, only flags. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.
