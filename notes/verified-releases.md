# How I check that the build I tested is the one people get

[MoMo Lens](https://github.com/KingEmma7/momo-lens/pull/4), [GRA E‑VAT](https://github.com/KingEmma7/gra-evat/pull/6) and [VAT Check GH](https://github.com/KingEmma7/vat-check-gh/pull/6) used to need a manual upload after a merge. I wanted to remove that step without giving a slow, older build a chance to replace a newer one.

## A passing build can be out of date

Suppose A merges first. B lands a minute later, but finishes testing first. If every successful build publishes immediately, A can overwrite B. The order jobs finish doesn’t tell us which commit belongs on the live site.

I kept three checks separate.

| Question | What the release job does |
| --- | --- |
| Is this still the right commit? | Check the tip of `main`, confirm a merged pull request for the commit, then read `main` again. Skip a run if the tip has moved. |
| Are these the files we tested? | Package the static output once, record file hashes and build identity, then check the package again before publication. |
| What is the site serving? | Read the deployed build marker, check the home page and expected headers, and verify a missing page actually returns 404. |

The [workflow](https://github.com/KingEmma7/gra-evat/blob/2079d1182c53d2abf9f19dbb43b585058bf954a3/.github/workflows/ci.yml) keeps the publishing step separate from pull request tests. For GRA E‑VAT’s web playground, both Node versions have to pass. The Node 22 job provides the static site build. Publishing the SDK is a separate decision.

## The first upload exposed a bad assumption

The upload succeeded. Verification failed. Wrangler had created a local `.wrangler` cache beside the packaged files. My check treated every extra file as unexpected.

I could have stopped checking for extra files. That would have hidden other changes too. Instead, [the follow-up](https://github.com/KingEmma7/momo-lens/pull/5) removes only the cache generated during a successful publish and verifies the package against the original manifest again. The [regression tests](https://github.com/KingEmma7/momo-lens/blob/927b184d18cf045e0cbc46bfc676ab3f1bce6612/scripts/deployment.test.mjs) also cover a pre-existing cache, modified files and a commit that stops being current mid-check.

## What I could verify

On 29 December 2026 I matched the commit and run ID in each public build marker with the default branch and its successful deployment job. I also checked a user journey on each live site in Chrome at 360 and 1440 pixels. MoMo Lens showed 72 sample transactions, the GRA E‑VAT playground produced a mock receipt, and I could finish VAT Check GH’s eligibility questions by keyboard.

| Product | Commit | Deploy job | Current marker |
| --- | --- | --- | --- |
| MoMo Lens | [6aa1191](https://github.com/KingEmma7/momo-lens/commit/6aa1191e61248b51f1afeaa43df7c383686a1c9b) | [Passed](https://github.com/KingEmma7/momo-lens/actions/runs/52439439403/job/162220134041) | [Live](https://momo-lens.etagbor.workers.dev/__deployment.json) |
| GRA E‑VAT | [7cf19a9](https://github.com/KingEmma7/gra-evat/commit/7cf19a98d92b6815b6a9371a1a1aa7741b55d773) | [Passed](https://github.com/KingEmma7/gra-evat/actions/runs/52437404781/job/162212964691) | [Live](https://gra-evat.etagbor.workers.dev/__deployment.json) |
| VAT Check GH | [f88c9b8](https://github.com/KingEmma7/vat-check-gh/commit/f88c9b83ec8b2914187c8d1be08d104d68c73a8f) | [Passed](https://github.com/KingEmma7/vat-check-gh/actions/runs/52438474724/job/162218568969) | [Live](https://vat-check-gh.etagbor.workers.dev/__deployment.json) |

The live links change with each deployment. These checks show what was running at that moment. The gap between the last check and publication still matters. A newer commit could land in that interval.

## Where this check falls short

I maintain all three sites. Each has its own copy of the [release check and tests](https://github.com/KingEmma7/momo-lens/tree/927b184d18cf045e0cbc46bfc676ab3f1bce6612/scripts). I checked that the copies matched after these releases. A change in one repo still needs to reach the other two.

I also tried the same check locally against three public build records from another project. I simulated the branch moving between reads. The check skipped the older build as intended, but it would also block a deliberate rollback. A documentation sync had no matching merged pull request, so it couldn’t ship either.

I’d give rollbacks a separate approval step and check how the team publishes automated changes before using this elsewhere.

## Try two overlapping builds

From [this GRA E‑VAT revision](https://github.com/KingEmma7/gra-evat/tree/2079d1182c53d2abf9f19dbb43b585058bf954a3), run these tests with Node 22. They simulate GitHub responses and need no credentials or package install.

```sh
node --test --test-name-pattern='exact current main|older successful runs' scripts/deployment.test.mjs
```

The current build should pass. The older build should be skipped even if the branch moves between the two checks.

If you try this on your own release process, [tell me which build would ship](https://www.linkedin.com/in/emmanuel-tagbor-dev) and whether a rollback needs an exception. A made-up example is fine.

[More engineering notes](https://github.com/KingEmma7)
