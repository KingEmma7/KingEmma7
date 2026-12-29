# Emmanuel Tagbor

I build frontend platforms and developer tools in Accra, Ghana. I’m the [Yarn area maintainer for DiffCI Core](https://diffci.com/contributors), where I work on deciding which tests to run when a dependency changes.

Previously, I worked remotely with Kinship’s San Francisco team on web products including The Wildest and Adopt a Pet.

## Engineering notes

### [Both tests passed. We’d skipped the one that failed.](https://github.com/KingEmma7/KingEmma7/blob/main/notes/diffci.md)

A Yarn update changed a command that only a nested dependency provided. I [reproduced the missed failure](https://github.com/DiffCI/core/pull/562#issuecomment-8095551626) and added regression coverage. I also built [`diffci check-plan`](https://github.com/DiffCI/core/pull/74), which the project [uses nightly](https://github.com/DiffCI/core/pull/74#issuecomment-6873942542) to compare test selections against a full run.

### [How I check that the build I tested is the one people get](https://github.com/KingEmma7/KingEmma7/blob/main/notes/verified-releases.md)

What happens when an older build finishes last? I replaced manual uploads across [MoMo Lens](https://github.com/KingEmma7/momo-lens/pull/4), [GRA E‑VAT](https://github.com/KingEmma7/gra-evat/pull/6) and [VAT Check GH](https://github.com/KingEmma7/vat-check-gh/pull/6) with a release process that checks the commit, the files and the live site.

### [Why changing a quiz result took a code review](https://github.com/KingEmma7/KingEmma7/blob/main/notes/kinship.md)

At Kinship, I moved quiz results into Contentful so editors could update the wording themselves. The decision I had to make was how long a correction could wait. Editors used the new workflow in production.

## Interfaces and accessibility

I [fixed a Mantine popover](https://github.com/mantinedev/mantine/pull/9617) that needed to recalculate its position when its trigger scrolled into view. I also [reviewed keyboard navigation](https://github.com/mantinedev/mantine/pull/9616#pullrequestreview-6309389376) in the menu component.

[Try MoMo Lens](https://momo-lens.etagbor.workers.dev/) to explore 72 synthetic mobile money transactions. Choose **Try sample data**. [How statement data stays in the browser](https://github.com/KingEmma7/momo-lens/blob/main/docs/PRIVACY.md)

[LinkedIn](https://www.linkedin.com/in/emmanuel-tagbor-dev) · [Kemma Technologies](https://www.kemmatechnologies.com)
