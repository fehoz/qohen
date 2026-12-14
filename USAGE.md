# Using qohen

qohen is a small TypeScript tool for defaults diff on environment files: it reads input, reports what it finds, and exits with a clear status code.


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

## Options

| Flag | What it does |
|---|---|
| `--quiet` | print nothing, only set the exit code |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--max N` | stop after N variables |
| `--fix` | write a corrected copy next to the input |
