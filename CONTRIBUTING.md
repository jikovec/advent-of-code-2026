# Development and verification

Initialize the pinned framework submodule with `git submodule update --init` and install the pinned Prio toolchain using the README. Use `./aoc init --day N` to scaffold without overwriting existing code. Read input manually into the ignored inputs directory; use `./aoc run --day N --part P` or `--input PATH` for alternative inputs.

Keep puzzle logic in Prio and shared computational utilities in the framework. Add independent synthetic fixture cases to tests/dayNN.json, run `./aoc test --day N` and record evidence accurately in progress.tsv. Run `./aoc readme`, `./aoc verify` and `git diff --check` before pushing. The verify command checks the framework's synthetic tests, discovered day programs, existing fixtures, coverage of locally verified parts, tracked paths and deterministic README progress.

Only the owner confirms stars; local fixture verification and accepted AoC answers remain distinct. Review tracked content separately for private input, puzzle statements, copied examples and answer values. Update the framework gitlink and the framework record in progress.tsv together when adopting a new framework revision. Update the submodule, rebuild its pinned compiler, review and refresh the annual `prio.lock.prio` with `prio lock --package .`, then verify.

The historical Rust release tooling is not ported. For future releases, use semantic versioning, a matching changelog, exact-commit passing CI, and explicit publication authority. No release is implied by a migration commit.
