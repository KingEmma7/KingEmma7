# How I check that the build I tested is the one people get

[MoMo Lens](https://github.com/KingEmma7/momo-lens/pull/4), [GRA E‑VAT](https://github.com/KingEmma7/gra-evat/pull/6) and [VAT Check GH](https://github.com/KingEmma7/vat-check-gh/pull/6) used to need a manual upload after a merge. I wanted to remove that step without giving a slow, older build a chance to replace a newer one.

## A passing build can be out of date

Suppose A merges first. B lands a minute later, but finishes testing first. If every successful build publishes immediately, A can overwrite B. A queue orders jobs as they arrive. It can't establish which commit still belongs on the live site.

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

On 29 December 2026 before the next round of updates, each site's public build marker matched its repository's latest main commit and the recorded deployment run.

| Product | Commit | Deploy job | Current marker |
| --- | --- | --- | --- |
| MoMo Lens | [927b184](https://github.com/KingEmma7/momo-lens/commit/927b184d18cf045e0cbc46bfc676ab3f1bce6612) | [Passed](https://github.com/KingEmma7/momo-lens/actions/runs/49034660695/job/150827710764) | [Live](https://momo-lens.etagbor.workers.dev/__deployment.json) |
| GRA E‑VAT | [2079d11](https://github.com/KingEmma7/gra-evat/commit/2079d1182c53d2abf9f19dbb43b585058bf954a3) | [Passed](https://github.com/KingEmma7/gra-evat/actions/runs/40251980912/job/121346287845) | [Live](https://gra-evat.etagbor.workers.dev/__deployment.json) |
| VAT Check GH | [124eac6](https://github.com/KingEmma7/vat-check-gh/commit/124eac6477768dec27a562a39bd0e04a0f3d90ba) | [Passed](https://github.com/KingEmma7/vat-check-gh/actions/runs/40252461630/job/121348706574) | [Live](https://vat-check-gh.etagbor.workers.dev/__deployment.json) |

The live links will change with the next deployment. This check establishes build identity at one point in time. It doesn't measure uptime, time saved or the number of incidents avoided. A new merge could still arrive after the last check and before publication.

## The next trade-off

At the time of the check, the three repositories carried identical copies of the [deployment script](https://github.com/KingEmma7/momo-lens/blob/927b184d18cf045e0cbc46bfc676ab3f1bce6612/scripts/deployment.mjs) and its tests. Each product can ship independently, but a fix can drift between copies. I'd start by checking the three copies for differences. If the policy keeps changing together, I'd version the shared checks and let each product choose when to upgrade. Deployment credentials and rollback procedures would stay with the product.

[More engineering notes](https://github.com/KingEmma7)
