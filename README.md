# Advent of Code 2026

Independent [Advent of Code 2026](https://adventofcode.com/2026) solutions in [Prio](https://github.com/trioseed/prio-lang). Each day is a separate Prio program compiled into a native executable through the language's Rust and assembly pipeline. Shared helpers and host tooling come from [aoc-prio](https://github.com/jikovec/aoc-prio), pinned by the Git submodule at `framework/`.

## Setup

On Linux with Nix:

```sh
git clone --recurse-submodules https://github.com/jikovec/advent-of-code-2026.git
cd advent-of-code-2026
./aoc verify
```

For an existing checkout, run `git submodule update --init` to synchronize the framework. By default, the launcher builds or reuses the Nix toolchain at `.aoc/prio-<revision>/bin/prio` using the full revision in `framework/prio-revision`. Set `PRIO` to explicitly override the compiler. When Cargo is unavailable the launcher enters the pinned Prio Nix shell. After acquiring the pinned framework, compiler and Cargo dependencies, daily development can run offline.

## Daily workflow

```sh
./aoc init --day 1
# Manually download your personal input to inputs/day01.txt.
# Implement part1 and part2 in days/day01.prio as they become available.
./aoc run --day 1 --part 1
# Author independent synthetic cases in tests/day01.json.
./aoc test --day 1
./aoc readme
./aoc verify
```

The generated day stub fails explicitly until implemented. The host passes input as JSON through a temporary file; the Prio program receives text and a part number without ambient filesystem or network access. Neither puzzle inputs nor answers are committed. Record a star with `./aoc complete --day 1 --part 1 --confirm-star` only after personally confirming it in Advent of Code.

See [development guide](CONTRIBUTING.md), [architecture](docs/architecture.md) and [fixture format](tests/README.md).

## Daily puzzles

Official puzzle pages for the twelve-day 2026 event. Links for future days become available as the event progresses.

| Day | Official puzzle |
| ---: | --- |
| 01 | [Dusty Shed](https://adventofcode.com/2026/day/1) |
| 02 | [Fulminating Farmland](https://adventofcode.com/2026/day/2) |
| 03 | [Foggy Forest](https://adventofcode.com/2026/day/3) |
| 04 | [Perilous Pier](https://adventofcode.com/2026/day/4) |
| 05 | [Rhythmic Factory](https://adventofcode.com/2026/day/5) |
| 06 | [Day 6](https://adventofcode.com/2026/day/6) |
| 07 | [Day 7](https://adventofcode.com/2026/day/7) |
| 08 | [Day 8](https://adventofcode.com/2026/day/8) |
| 09 | [Day 9](https://adventofcode.com/2026/day/9) |
| 10 | [Day 10](https://adventofcode.com/2026/day/10) |
| 11 | [Day 11](https://adventofcode.com/2026/day/11) |
| 12 | [Day 12](https://adventofcode.com/2026/day/12) |

Personal inputs belong in `inputs/dayNN.txt`. Local copies of puzzle statements and examples, if retained, belong in the ignored `.aoc/puzzles/dayNN.md` directory. Do not commit these files.

## Progress

<!-- aoc-prio:progress:start -->

8/24 confirmed stars; 8/24 verified parts; 5/12 scaffolded days.

| Day | Part | Local state | AoC star | Tests |
| ---: | ---: | --- | --- | --- |
| 01 | 1 | verified | yes | passed |
| 01 | 2 | verified | yes | passed |
| 02 | 1 | verified | yes | passed |
| 02 | 2 | verified | yes | passed |
| 03 | 1 | verified | yes | passed |
| 03 | 2 | verified | yes | passed |
| 04 | 1 | verified | yes | passed |
| 04 | 2 | verified | yes | passed |
| 05 | 1 | not-started | no | - |
| 05 | 2 | not-started | no | - |
| 06 | 1 | not-started | no | - |
| 06 | 2 | not-started | no | - |
| 07 | 1 | not-started | no | - |
| 07 | 2 | not-started | no | - |
| 08 | 1 | not-started | no | - |
| 08 | 2 | not-started | no | - |
| 09 | 1 | not-started | no | - |
| 09 | 2 | not-started | no | - |
| 10 | 1 | not-started | no | - |
| 10 | 2 | not-started | no | - |
| 11 | 1 | not-started | no | - |
| 11 | 2 | not-started | no | - |
| 12 | 1 | not-started | no | - |
| 12 | 2 | not-started | no | - |

<!-- aoc-prio:progress:end -->

Puzzle statements, personal inputs and copied examples remain with the [original event](https://adventofcode.com/about#faq_copying). Repository fixtures are independently authored. Dual-licensed under [MIT](LICENSE-MIT) or [Apache-2.0](LICENSE-APACHE).
