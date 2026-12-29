# Why changing a quiz result took a code review

At Kinship, I noticed that changing a sentence in a quiz result took the same route as changing how the quiz worked. An editor knew what the result should say. An engineer still had to open a pull request because the text lived in the application.

I wanted editors to be able to change what readers saw while keeping the logic that interpreted their answers in code.

## What changes between readers?

Two readers can get different results from the same quiz. That made it tempting to fetch the content when someone finished. But the set of possible results was the same for both readers. Only their answers changed.

I chose to load the quiz configuration from Contentful when Gatsby built the site. I walked the team through the decision and the delay it introduced, then implemented the change from the content model through the React interface.

| When | What happens |
| --- | --- |
| An editor publishes a change | Contentful holds the revised wording. |
| Gatsby builds the site | The build collects the quiz configuration and its possible results. |
| A reader finishes the quiz | The application uses the answers to choose a result from the data it already has. |

The quiz could show a result without waiting for a separate request to Contentful. The trade-off was freshness. If an editor corrected a sentence right after a build, readers would still see the old wording until a new build went live.

## What changed for the team

Editors used this workflow in production. They could revise a result in Contentful without asking an engineer to edit the application. Changing how the quiz interpreted answers still went through engineering review.

The question I’d ask before using this design again is how long a correction can wait. For content that has to change immediately, I’d revisit when the application reads it.
