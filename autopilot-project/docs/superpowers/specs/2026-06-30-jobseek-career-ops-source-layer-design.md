# Jobseek-Inspired Source Layer For Career-Ops

## Summary

We will use `career-ops` as the near-term job-search operating workflow and borrow `jobseek`'s scraping architecture for a stronger source layer. The goal is not to port `jobseek`'s full production crawler. The goal is to add the durable pieces we need: source adapters, stable job identity, new-job detection, detail enrichment, and scan history.

This design keeps the first implementation small enough to help the user today, while making the later personal AI browser assistant easier to build.

## Problem

The user needs a broader, higher-quality job funnel without repeatedly reviewing stale, duplicated, already-applied, or too-senior jobs. `career-ops` already has a useful workflow for scanning, evaluating, generating documents, and tracking applications. `jobseek` has a more mature way to discover and scrape jobs from career websites.

The missing layer is a clean bridge:

- define what counts as a new job
- track seen, updated, reposted, and applied jobs
- enrich job details only when useful
- avoid high-volume or fragile scraping behavior
- output into `career-ops` pipeline/tracker formats now
- leave room for our own SQLite-backed UI later

## Definitions

### New To Us

A job is new to us when no existing identity key matches it in the local store or scan history.

Identity keys are checked in this order:

1. `source + external_job_id`
2. `source + requisition_id`
3. canonical job URL
4. canonical application URL
5. fallback fingerprint: normalized company, title, location, and source

### Updated Job

A job is updated when one identity key matches an existing job, but one of the tracked content fields changed. We detect this using a `content_hash` over normalized title, locations, description, salary, requirements, and YOE-related text.

### Reposted Or Reopened Job

A job is reposted or reopened when it previously became inactive, disappeared, or expired, then appears again with the same identity or near-identity. This should not be treated as a fully fresh opportunity without a flag, because repeated reposts can be a quality signal.

### Newly Relevant Job

A job can be newly relevant even if it is not newly posted. Examples:

- the user changed target keywords
- location filter changed
- visa/H1B policy changed
- YOE classifier was improved
- job details were enriched and now show it is entry-level or 0-3 YOE

The UI should separate "newly found" from "newly relevant."

## Source Architecture

We will use a `jobseek`-inspired source model inside or alongside `career-ops`.

```text
Source config
  -> monitor/provider discovers current jobs
  -> identity resolver normalizes keys
  -> dedupe + application ledger check
  -> optional detail scraper/enricher for new or promising jobs
  -> filters and scoring
  -> career-ops pipeline.md today
  -> SQLite jobs table later
```

## What To Borrow From Jobseek

### Monitor And Scraper Split

Monitor:

- discovers which jobs exist on a board
- should be cheap and repeatable
- should avoid per-job detail requests during every scan

Scraper:

- extracts details from specific job URLs
- runs only for new jobs, promising jobs, or stale jobs that need refresh

This avoids the N+1 pattern where every scan fetches every detail page.

### Rich Versus URL-Only Sources

Rich sources return enough data in one call:

- Greenhouse
- Lever
- Ashby
- some RSS/JSON boards
- configured `api_sniffer` sources such as TikTok

URL-only sources require detail enrichment:

- Workday-like boards
- sitemap monitors
- generic DOM monitors
- some custom career pages

### Configurable Field Mapping

For custom APIs, use `fields` mappings rather than hard-coded one-off parsers when possible.

Example:

```yaml
fields:
  title: title
  locations:
    path: city_info.en_name
  description:
    - "=<h3>Responsibilities</h3>"
    - description
    - "=<h3>Qualifications</h3>"
    - requirement
  metadata.external_id: id
```

### API Sniffer Pattern

For sites like TikTok Careers, the browser can reveal public JSON APIs that are more stable than DOM scraping. Once discovered, we save a reusable source config and fetch via API.

The source config should include:

- page URL
- API URL
- method
- headers policy
- post body template
- JSON path to item list
- pagination rules
- field mapping
- detail endpoint when needed

## What Not To Borrow

We will not bring over `jobseek`'s full production infrastructure in the MVP:

- Redis queues
- continuous worker fleet
- local Postgres plus Supabase export
- R2 description storage
- Typesense indexing
- full Python crawler deployment

Those solve production-scale monitoring. Our immediate need is a single-user local system.

## Career-Ops Role

`career-ops` remains the short-term operator:

- scan public sources
- write `data/pipeline.md`
- dedupe with `data/scan-history.tsv`
- evaluate jobs
- generate tailored materials
- assist with application answers
- update `data/applications.md`

The integration should initially preserve `career-ops` output formats so the user can use it today.

## Proposed Integration Options

### Option A: Fast Provider Patch

Add or improve a few `career-ops` providers directly:

- richer Greenhouse provider using `content=true`
- TikTok provider based on `jobseek`'s API sniffer findings
- maybe Next.js/JSON-LD provider

Pros:

- fastest path to practical results
- low complexity
- fits current `career-ops` provider contract

Cons:

- each source still needs code
- monitor/scraper separation remains limited

### Option B: Jobseek-Style Source Layer

Add a small source engine that supports:

- `monitor_type`
- `monitor_config`
- `scraper_type`
- `scraper_config`
- rich versus URL-only result handling
- field mapping
- enrich-only fields

Pros:

- scalable way to add career sites by config
- directly serves our later product
- avoids repeated detail scraping

Cons:

- more design and testing work
- needs a slightly richer local store than plain `scan-history.tsv`

### Option C: Run Jobseek Separately And Export

Run `jobseek` as an external crawler and export jobs into `career-ops`.

Pros:

- most powerful crawling model

Cons:

- operationally heavy
- Python crawler infra is more than we need
- dataset licensing requires care
- not the right first move

## Recommendation

Use a wrapper-first version of Option B, with the small scope of Option A.

Phase 1 should create our own source layer that reads focused source config, scans jobs, tracks identity, and writes `career-ops`-compatible outputs. It should not patch the local `career-ops` snapshot directly. This gives the user immediate compatibility with `career-ops` while keeping our product architecture independent.

Phase 2 should grow the wrapper into the scanner for our own SQLite-backed app.

## Data Model

For `career-ops` compatibility today:

- continue writing `data/pipeline.md`
- continue writing `data/scan-history.tsv`
- continue using `data/applications.md`

For our own MVP store:

```text
scan_runs
- id
- source
- query
- started_at
- finished_at
- found_count
- new_count
- updated_count
- duplicate_count
- error_count

jobs
- id
- source
- company
- title
- external_job_id
- requisition_id
- canonical_url
- application_url
- location
- posted_at
- first_seen_at
- last_seen_at
- inactive_at
- status
- content_hash
- yoe_min
- yoe_max
- yoe_status
- fit_score

job_identity_keys
- id
- job_id
- key_type
- key_value
- created_at

job_snapshots
- id
- job_id
- scan_run_id
- title
- location
- description
- salary
- content_hash
- raw_source_json
- seen_at

applications
- id
- job_id
- status
- prepared_at
- submitted_at
- submitted_url
- override_reason
- notes

application_events
- id
- application_id
- event_type
- event_payload
- created_at
```

## New-Job Tracking Rules

1. During each scan, canonicalize URLs by stripping tracking params and normalizing host/path.
2. Resolve provider IDs where available, such as Greenhouse job ID or requisition ID.
3. Insert identity keys before writing a job to the shortlist.
4. If an identity key already maps to a submitted or prepared application, block by default.
5. If the job exists but `content_hash` changed, add a snapshot and mark it `updated`.
6. If the job was inactive and appears again, mark it `reopened`.
7. If the job exists but newly passes filters, mark it `newly_relevant`.
8. If only fallback fingerprint matches, show lower confidence in the UI and avoid auto-apply.

## Application Dedup Rules

Before any browser/application flow starts:

1. resolve all known job identity keys
2. search `applications`
3. block if status is `prepared`, `autofilled`, `needs_review`, `approved_to_submit`, or `submitted`
4. allow override only with explicit user reason
5. log the override as an application event

This prevents applying twice to the same job even if the ATS URL changes.

## Source Types To Implement First

### Greenhouse Rich Provider

Use:

```text
GET https://boards-api.greenhouse.io/v1/boards/{token}/jobs?content=true
```

Normalize:

- `id` or `absolute_url`
- `requisition_id`
- `title`
- `absolute_url`
- `content`
- `location.name`
- `offices[].name`
- `departments[].name`
- `first_published`

### TikTok API Source

Use `jobseek`'s API-sniffer discovery as a config reference:

- list endpoint: `https://api.lifeattiktok.com/api/v1/public/supplier/search/job/posts`
- detail endpoint: `https://api.lifeattiktok.com/api/v1/public/supplier/job/posts/detail`
- pagination by POST body offset/limit
- extract description and requirement
- keep missing YOE as `yoe_unknown`

### Lever And Ashby Rich Providers

Keep current `career-ops` providers, but align fields with the richer internal schema:

- external ID
- location
- description when available
- salary when available
- posted date when available
- metadata department/team

## Filtering And Enrichment

Filtering order:

1. source health and liveness
2. duplicate/application ledger
3. title filter
4. location filter
5. YOE hard filter
6. content filter
7. salary/visa/H1B signals when available
8. fit scoring

YOE behavior:

- `>3 years required`: filter out
- `0-3 years`, `new grad`, `early career`, `entry level`: keep
- missing or ambiguous YOE: keep and mark `yoe_unknown`

Detail enrichment should run only for:

- new jobs
- jobs that pass title/location filters
- jobs that need YOE or salary extraction
- jobs selected for application review

## Rate Limits And Safety

The scanner should behave like a careful human assistant:

- per-domain concurrency limit of 1 by default
- jittered delay for browser verification
- back off on 403, 429, CAPTCHA, or repeated timeouts
- cache stable source responses during a run
- do not perform authenticated scraping without explicit user setup
- do not use hidden application submission APIs
- keep browser-based apply flows visible

## Testing Strategy

Unit tests:

- URL canonicalization
- identity-key resolution
- content hash changes
- new/updated/reopened/newly-relevant classification
- YOE extraction
- provider normalization

Fixture tests:

- Greenhouse sample response
- TikTok list response
- TikTok detail response
- duplicate URL with tracking params
- reposted job scenario

Integration checks:

- dry-run scan writes no files
- scan appends only new jobs
- duplicate scan produces zero new jobs
- application ledger blocks already-submitted jobs

## Implementation Sequence

1. Make a small local wrapper scanner in our project, separate from the `career-ops` snapshot.
2. Read a focused source config for US software engineering roles.
3. Implement Greenhouse rich source using `content=true`.
4. Implement identity-key and classification logic in SQLite.
5. Write new jobs to SQLite and optionally to `career-ops` `data/pipeline.md` format.
6. Add TikTok API source based on `jobseek`'s API-sniffer config.
7. Add YOE extraction and `yoe_unknown` handling.
8. Build a simple UI over SQLite.
9. Use `career-ops` evaluation/apply workflow on selected URLs while our own browser assistant is still immature.

## Fixed Defaults For The First Implementation

1. Do not patch `career-ops` directly in Phase 1.
2. Build our own wrapper/source layer in the `autopilot-project` workspace.
3. Start with Greenhouse rich scanning first.
4. Add TikTok immediately after Greenhouse identity and dedupe are working.
5. Keep `career-ops` as a compatible downstream workflow, not the owner of our scanner.

## Decision

Proceed with a wrapper-first design. Patching the local `career-ops` snapshot directly is out of scope for the first implementation.

Reason:

- avoids modifying a third-party snapshot prematurely
- lets us design SQLite and UI around our product needs
- still allows writing into `career-ops` pipeline files for immediate workflow use
- keeps the architecture small, local-first, and easy to replace
