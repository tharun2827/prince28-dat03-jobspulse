# Ingestion report

<!-- generated:start -->
_Generated 29 Nov 2026 11:46 from the database._

| What | Count |
|---|---|
| Documents in the database | 19 |
| Pages | 5258 |
| Tokens of text (characters ÷ 4) | 4,641,626 |
| Files the parser gave up on | 1 |
| Documents with an extracted record | 19 |
| Documents whose extraction failed | 0 |

| Queue | Count |
|---|---|
| Ingest jobs started | 8 |
| Items finished (done or skipped) | 27 |
| Items that needed more than one try | 14 |
| Items in the dead-letter list | 5 |

Model calls for extraction: 48 · tokens in 51,888 · tokens out 18,838 · cost at list price Rs 0.68

Last job `1fce60cea04240d9a746b2a3c2cdba9c`: 1 requested, 1 ok, 0 failed, 0.1 minutes.

Dead-letter list by stage: gave up 4, gave up after 3 tries 1
<!-- generated:end -->

## What I learnt

- I learnt how to run the ingestion worker as a Docker Compose service.
- I learnt how jobs recover after a worker crash and how failed items can be retried.
- I learnt how duplicate documents are safely skipped when they already exist in the database.
