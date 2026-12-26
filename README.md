# narrowtest

**Run only the Python tests a change could have affected, and know why the rest were skipped.** narrowtest traces every test once against a base commit. When a code change comes in, it compiles the old and new files, compares them function by function, and picks only the tests that actually ran something that changed. It is built for workloads that make many changes against one fixed base: AI coding agents working in a checkout, mutation testing, and replaying commits for research.

**Limits:**
- The map must be rebuilt for each base commit, and the change must apply exactly to that base.
- The map only works with the exact Python build it was recorded on (3.13). It runs on Linux and macOS only.
- Skipping a test is only safe if your tests are deterministic and don't depend on state left by other tests.

Free and open source (MIT).

## Status

Working, and measured on one large project: [sqlglot](https://github.com/tobymao/sqlglot), 1,620 tests, with a map recorded at commit `eb11aec`.
- On 30 sample changes, simulated parallel test time fell from 1,104.5 s (all tests) to 188.0 s, which is **83% less**, with no missed failures. Simulated means the busiest worker's recorded test seconds plus 2 s per worker, per change.
- No missed failures across about 130 labelled changes: real upstream commits, sample changes and generated mutants. By the rule of three, that bounds the miss rate below about 2.5% per change at 95% confidence.
- The selector costs about 2 s of CPU per batch, and always prints a valid answer under injected crashes, hangs and memory exhaustion.
- **It is not yet a drop-in tool for other repositories.** The map builder still contains sqlglot-specific parts, and the interface uses numbered tests rather than pytest node ids. The roadmap below lists what is missing.

## How it decides

- **The map (built once per base commit).** Each test runs in its own forked process, traced with `sys.monitoring`. The map records, per test:
  - the code objects it entered;
  - the files it opened, listed or checked for;
  - the modules its test file loads;
  - whether it started child processes.
- **Function-body changes.** If only function bodies changed, the tests that ran those bodies are chosen. Line-number shifts, and comments outside code, change nothing.
- **Module- or class-level changes.** If module-level or class-level code changed, the tests that load that module are chosen.
- **Flag-only changes (optional, sqlglot only for now).** If a change only flips declarative flags (`arg_types` in sqlglot), the patched package is imported in a forked child process with a time limit. Only the tests that met the changed entries are chosen. **This path runs the patched code.**
- **Anything uncertain runs everything:** settings files, renames, binary files, added or removed tests, patches that don't apply, untraced child processes, and code that writes lasting state (judged conservatively).

## Use it (current interface)

```sh
docker build -t narrowtest .
# data/commits/*.patch: unified diffs against the mapped base
# data/tests.json: {"tests": [{"id": ..., "number": ..., "file": ..., "seconds": ...}]}
docker run --rm --network none -v "$PWD/data:/data:ro" narrowtest
```

The output is one JSON line per patch: `{"commit": "<name>", "workers": [[test numbers], ...]}`. Tests are split across up to 8 workers so that the batch finishes soonest. `NARROWTEST_DATA` changes the data folder.

**Rebuilding the map:**
1. Build `build/Dockerfile`.
2. Run `build/gather.py` in modes `fork`, `order` and `reverse`.
3. Run `build/pack_map_pieces.py`.
4. Run `build/pack_gaps.py` with fork passes under hash seeds 0 and 1.

`map/MAP_ORIGIN.json` records what the map was built from. The map contains a compressed copy of sqlglot's files at that commit, including its licence (MIT, copyright Toby Mao).

## Roadmap (what blocks general use, most important first)

1. A pytest node-id interface: `narrowtest select --diff -` prints node ids, and no numbered test list is needed.
2. A generic map builder for any repository, with the sqlglot flag gate as an optional plugin.
3. An added test selects itself plus the normal rules, instead of everything.
4. Base drift: map a diff made against a newer commit, or update the map incrementally.
5. Maps and measurements for more repositories, including one with a heavy shared core.
6. Wall-clock and CPU comparisons against pytest-testmon and coverage-based selection.

## How it compares

- **[pytest-testmon](https://pypi.org/project/pytest-testmon):** coverage blocks with an incremental local database. It is better for a developer's local loop on a moving branch.
- **Hosted test impact analysis services:** select by covered files and history, need a network connection, and by their own documentation can skip tests when data files or dependencies change.
- **Predictive (ML) selection:** trades a known share of missed failures for speed.
- **Line-level coverage selection:** [a Python study](https://core.ac.uk/download/479167931.pdf) (Kauhanen et al.) found it missed 16–24% of faults.

narrowtest sits between file-level and line-level selection: safe under its assumptions, finer than files, and offline.
