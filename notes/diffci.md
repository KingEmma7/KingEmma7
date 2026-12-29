# Both tests passed. We’d skipped the one that failed.

In a Yarn workspace test case, a package update changed a command available only through a nested dependency. DiffCI selected two tests. Both passed. A third test ran that command, and the plan had left it out.

That’s an awkward failure mode for a tool that helps you run fewer tests. The better the selection looks, the less reason you have to question it.

I’m the [Yarn area maintainer for DiffCI Core](https://diffci.com/contributors). Two changes I worked on show how we approach that problem.

## When to run everything

A lockfile records which package versions a project installed. It can tell you a dependency changed. It doesn’t always tell you every place that change matters.

For [Yarn Classic](https://github.com/DiffCI/core/pull/63), the lockfile leaves out relationships that can affect which package a consumer actually loads. So the first implementation kept every direct dependency in scope when the resolved versions changed. We kept the full suite for cases we couldn’t trace.

[Workspace support](https://github.com/DiffCI/core/pull/562) made the decision more precise. We could compare the workspace requests before and after a change, then follow a changed package back to the code that used it. If a workspace link couldn’t be resolved reliably, the full suite stayed in the plan.

## What changed during review

A [Codex review](https://github.com/DiffCI/core/pull/562#discussion_r5041989614) flagged the need to follow executable consumers. The project maintainer [fixed a separate root workspace case](https://github.com/DiffCI/core/pull/562#issuecomment-8094940112) and asked me to verify it.

I checked the root fix and [reproduced the nested command case](https://github.com/DiffCI/core/pull/562#issuecomment-8095551626). The fix brought the third test back into the selection and still left out an unrelated test. The maintainer then [confirmed the new regression tests failed on the previous code](https://github.com/DiffCI/core/pull/562#pullrequestreview-6515495642).

## How to check the plan itself

Earlier, I’d added [`diffci check-plan`](https://github.com/DiffCI/core/pull/74). It compares a saved test plan with the results from a full run. If you also have results from before the change, you can distinguish three cases.

| A skipped test fails in the full run | What the comparison can say |
| --- | --- |
| The same test passed before the change | The plan missed a new failure. |
| The same test was already failing | It’s a pre-existing failure. |
| The baseline is missing or ambiguous | It’s a possible miss. Investigate before drawing a conclusion. |

The [maintainer confirmed](https://github.com/DiffCI/core/pull/74#issuecomment-6873942542) that the project was running this comparison nightly on a real repository.

In the workspace PR, I reported that 16 full plans narrowed across 69 Git histories. In 20 execution checks, the outcomes agreed with independent full Node runs. Those are results for the cases I tested. They don’t tell us how much time another team will save, or whether an unseen dependency layout is safe.

Before I narrow another test plan, I want a test that would fail if I went too far.

[More engineering notes](https://github.com/KingEmma7)
