# Using bafac-heading-dupe

This usage guide shows how to run bafac-heading-dupe on Markdown files, from a one-off heading dupe check to a step in a CI job.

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

## Options

| Flag | What it does |
|---|---|
| `--quiet` | print nothing, only set the exit code |
| `--max N` | stop after N files |
| `--fix` | write a corrected copy next to the input |
| `--report json` | print findings as one JSON object per line |
