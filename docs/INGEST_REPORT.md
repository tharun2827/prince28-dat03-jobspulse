# Ingestion report

<!-- generated:start -->
_Generated 30 Nov 2026 20:17 from the database._

| What | Count |
|---|---|
| Documents in the database | 20 |
| Pages | 5312 |
| Tokens of text (characters ÷ 4) | 4,669,373 |
| Files the parser gave up on | 1 |
| Documents with an extracted record | 20 |
| Documents whose extraction failed | 0 |

| Queue | Count |
|---|---|
| Ingest jobs started | 15 |
| Items finished (done or skipped) | 128 |
| Items that needed more than one try | 27 |
| Items in the dead-letter list | 5 |

Model calls for extraction: 214 · tokens in 228,273 · tokens out 75,924 · cost at list price Rs 2.91

Last job `dc06269756ba47479a8880a08f7c49cb`: 1 requested, 1 ok, 0 failed, 0.3 minutes.

Dead-letter list by stage: gave up 4, gave up after 3 tries 1
<!-- generated:end -->

## What I learnt

- I learnt how to run the ingestion worker as a Docker Compose service.
- I learnt how jobs recover after a worker crash and how failed items can be retried.
- I learnt how duplicate documents are safely skipped when they already exist in the database.
