# Pyrite returned the right rows but read too much

A search could return exactly the right tasks and still look up work in unrelated knowledge bases.

I found this in three of Pyrite’s four search paths. The final filter respected the requested knowledge bases. An earlier step that worked out which tasks were complete didn’t.

## Where the filter belongs

[SQLite](https://github.com/pyrite-wiki/pyrite/issues/2905) and [PostgreSQL](https://github.com/pyrite-wiki/pyrite/issues/2904) each supported keyword and semantic search. Each path built its own filters.

I gave the two search paths in each database one filter builder to share. That kept PostgreSQL’s parameter names intact and let SQLite reuse its existing helper. Both builders now pass the requested knowledge bases into the completion lookup. An empty list skips that lookup.

## How I checked it

A test that checked only the returned rows would have passed before the fix. I also checked which tasks reached the completion calculation.

| Same 118 test searches | Before | After |
| --- | ---: | ---: |
| Searches that read outside the requested knowledge bases for task completion | 22 | 0 |

Result IDs, order, field names and expected errors matched across both runs. These were test cases. Production latency is a separate question.

[Patch and test results](https://github.com/pyrite-wiki/pyrite/pull/3020) · [More engineering notes](https://github.com/KingEmma7)
