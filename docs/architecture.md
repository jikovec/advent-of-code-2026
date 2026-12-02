# Architecture

The annual repository holds its calendar, progress, original solutions, notes and synthetic fixtures. A Git submodule pins aoc-prio; that revision pins the Prio compiler. Daily source is days/dayNN.prio, with a typed request containing input text and part number and a native entry point dispatching to independent part functions.

The framework launcher reads ignored UTF-8 input into a temporary JSON file, composes the trusted shared Prio script section with the day document (Prio does not yet support cross-file imports), and invokes the compiler and default sandbox. The solver receives no host capabilities. The launcher returns the program's first returned value. Requests and reports are temporary. Runs share the compiled executable for each day in the ignored `.aoc/build/` directory.

The calendar and progress records are retained from the original annual repository. event.tsv specifies year, date and part counts; progress.tsv separates local state, fixture evidence and manually confirmed stars. Its legacy optimization, timing, profile and visual columns are preserved but unmeasured until the corresponding Prio tooling exists. The README progress block is regenerated from the tracked records and day discovery. No solutions or stars are fabricated.

The 2026 schedule is the existing pre-event December 1–12 calendar, subject to adjustment against the official event once it opens. Inputs are downloaded manually. No network access is granted to daily programs.
