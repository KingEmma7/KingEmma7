# Why a quiz correction needed a code review

At Kinship, I noticed that fixing a sentence in a quiz result took a pull request. The editor knew what to change, but the wording lived in React.

I moved the wording into Contentful and kept the logic for choosing a result in code. The decision was when to fetch the results.

Two readers could get different results, but the set of possible results was the same. Gatsby could load them all at build time. When someone finished a quiz, the browser could choose the result without waiting for another request.

The trade-off was how long a correction could wait. Readers would see the old wording until the next build went live. I walked the team through that delay and implemented the change from the Contentful model through to the React interface.

## What changed for editors

In one test, 13 minutes passed between QA flagging a wording issue and a teammate reporting the correction in Contentful. QA verified it later that day. Those messages tell us when the edit was reported, but they don’t establish when it went live or how much time it saved.

Editors used this workflow in production. They could update the wording themselves. Changes to how the quiz interpreted answers still went through code review.

[More engineering notes](https://github.com/KingEmma7)
