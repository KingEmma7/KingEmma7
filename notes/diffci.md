# Which tests can we skip?

A Yarn update changed a command supplied by a nested dependency. DiffCI picked two tests. Both passed. The third test ran the command and failed. It had been left out of the plan.

## Following the command

A [Codex review](https://github.com/DiffCI/core/pull/562#discussion_r5041989614) had flagged the need to trace commands as well as imports. The maintainer [fixed a root workspace case](https://github.com/DiffCI/core/pull/562#issuecomment-8094940112) and asked me to check it.

I verified that fix and [reproduced the nested case](https://github.com/DiffCI/core/pull/562#issuecomment-8095551626). After the fix, DiffCI included the failing test and still skipped an unrelated one. The maintainer [checked that the regression tests failed on the old code](https://github.com/DiffCI/core/pull/562#pullrequestreview-6515495642).

A [Sass review](https://github.com/DiffCI/core/pull/595#pullrequestreview-6545158056) turned up a similar problem. Two Angular projects shared a stylesheet but resolved its imports differently. Compiling the CSS showed which projects changed. Reordering the projects changed which tests the planner picked.

## Checking the plan against a full run

I built [`diffci check-plan`](https://github.com/DiffCI/core/pull/74) to compare a saved plan with the results of a full run. When a skipped test fails, the previous run matters.

| Before the change | What the comparison tells us |
| --- | --- |
| The test passed | The plan missed a new failure. |
| It already failed | The failure predates the change. |
| The result is missing or ambiguous | We need to investigate. |

The [maintainer reported running it nightly](https://github.com/DiffCI/core/pull/74#issuecomment-6873942542) and later [extended the JUnit reader for Node on Windows](https://github.com/DiffCI/core/commit/fa344f97753fbb2a54e7e796e5955b91260a09e2).

## Why some changes still need every test

After the [Bun](https://github.com/DiffCI/core/releases/tag/v0.3.106) and [workspace updates](https://github.com/DiffCI/core/releases/tag/v0.3.107) shipped, I replayed 18 changes from six public repositories. Both releases recommended the full suite for all 18.

All nine Bun snapshots contained unsupported platform values. None reached that check. Other changes, including edits to the root manifest, had already ruled out a smaller run.

In a two-test Yarn example, adding the same peer dependency to both revisions was enough to switch from one test to both. The explanation only mentioned the lockfile. I proposed naming the field that triggered the full run.

[See the commits and reproduce the result](https://github.com/DiffCI/core/issues/596) · [More engineering notes](https://github.com/KingEmma7)
