# Original test fixtures

Use one JSON file per implemented day, named dayNN.json. A file is a nonempty array of cases. Each case contains `part` (an integer from the calendar), `text` (synthetic input text) and `expected` (the expected returned JSON value). Create independently authored cases based on the implementation, not copied puzzle examples or private input.

Run `./aoc test --day N`. A part marked verified in progress.tsv requires at least one passing synthetic fixture. Empty or incorrect fixtures do not pass.
