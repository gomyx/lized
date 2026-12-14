# lized

lized: point it at your version strings, get a list of bump next findings, nothing more.

lized - bump next for version strings, in TypeScript

## More docs

- [Usage](./USAGE.md)
- [Design](./DESIGN.md)
- [Releases](https://github.com/gomyx/lized/releases)
- [Wiki](https://github.com/gomyx/lized/wiki)

## Getting it

```sh
npm install github:gomyx/lized
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx lized sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N versions |
| `--write` | save a repaired copy as <input>.fixed |

## Motivation

Background. Pre-release versions sort before the release with the same core version. On top of that, build metadata after + is ignored for precedence.

## What it catches

- Caret ranges treat 0.x versions differently from 1.x and above.
- A leading v is common in tags but not part of the semver grammar.
- Numeric pre-release identifiers compare numerically, others lexically.

## Questions

**Will it modify my version strings?**
No. `--write` creates a separate file and leaves the original alone.

**How big can inputs be?**
Inputs are processed version by version, so size is bounded by disk, not memory.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on version strings

Pre-release versions sort before the release with the same core version. Build metadata after + is ignored for precedence. Caret ranges treat 0.x versions differently from 1.x and above. A leading v is common in tags but not part of the semver grammar. Numeric pre-release identifiers compare numerically, others lexically. Leading zeros in numeric fields are invalid.

## Sample output

```
lized [repair] version #1: pre-release versions sort before the release with the same c
lized [note] version #2: build metadata after + is ignored for precedence
lized [pass] version #3: caret ranges treat 0.x versions differently from 1.x and abo
lized [pass] version #4: a leading v is common in tags but not part of the semver gra
lized [pass] version #5: numeric pre-release identifiers compare numerically, others 
lized [repair] version #6: leading zeros in numeric fields are invalid
lized [pass] version #7: pre-release versions sort before the release with the same c
lized [pass] version #8: build metadata after + is ignored for precedence
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Strict by default, with flags to loosen. Output is ordered and reproducible.

## History

- main: work in progress.
