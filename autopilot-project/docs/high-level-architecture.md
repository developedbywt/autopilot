# Semi Auto Apply - High Level Architecture

## Product Goal

Build a local-first, low-cost semi-auto job application system that can:

- fetch jobs from direct ATS/company sources
- filter and rate compatibility
- prepare the best matches for review
- open a dedicated Chrome profile
- autofill application forms
- submit only after explicit user approval in the UI
- support local models first, with cloud AI fallback for harder reasoning

The first target is Greenhouse. Later targets can include Lever, Ashby, Workday, and custom career pages.

## Core Principles

1. Local-first by default

Candidate profile, answers, resumes, job history, and application logs stay on the machine unless the user explicitly chooses a cloud model action.

2. Deterministic before AI

Use normal code for fetching, parsing, filtering, deduping, field mapping, and known Greenhouse forms. Use models where judgment is actually useful.

3. Local model before cloud model

Use local embeddings and local LLMs for cheap scoring and first-pass summarization. Use cloud models only for shortlist reasoning, ambiguous questions, or high-value applications.

4. Human approval before irreversible actions

The system can prepare, fill, and explain. It does not click final submit unless the user explicitly approves that specific application.

5. Adapter architecture

Each external system is behind an adapter: Greenhouse, Lever, Workday, local model provider, OpenAI-compatible provider, browser engine, and so on.

## Architecture Diagram

```mermaid
flowchart TD
  UI["Review UI"]
  API["Local App Server"]
  DB["SQLite Local Store"]
  Profile["Candidate Profile + Answers + Resume Files"]

  Scheduler["Job Fetch Scheduler"]
  ATS["ATS Connectors"]
  GH["Greenhouse Adapter"]
  FutureATS["Lever / Ashby / Workday Later"]

  Filter["Deterministic Filter"]
  Rank["Compatibility Ranker"]
  ModelRouter["Model Router"]
  LocalAI["Local Models"]
  CloudAI["Cloud Models"]

  Browser["Browser Automation"]
  Chrome["Dedicated Chrome Profile"]
  FormAdapter["Greenhouse Form Adapter"]
  Audit["Audit Log"]

  Scheduler --> ATS
  ATS --> GH
  ATS --> FutureATS
  GH --> DB
  FutureATS --> DB

  DB --> Filter
  Profile --> Filter
  Filter --> Rank
  Rank --> ModelRouter
  ModelRouter --> LocalAI
  ModelRouter --> CloudAI
  Rank --> DB

  UI --> API
  API --> DB
  API --> Browser
  Browser --> Chrome
  Browser --> FormAdapter
  FormAdapter --> Audit
  Audit --> DB
  Profile --> Browser
```

## Major Components

### 1. Job Fetch Layer

Purpose:

Fetch jobs cheaply and reliably.

First implementation:

- `GreenhouseConnector`
- Reads board tokens from `boards.yml`
- Calls `https://boards-api.greenhouse.io/v1/boards/{token}/jobs?content=true`
- Normalizes jobs into one internal schema
- Filters by publish date, title, department, location, and duplicate URL

Later:

- `LeverConnector`
- `AshbyConnector`
- `WorkdayConnector`
- `CareerPageDiscovery`, inspired by Job Seek
- `ApiSniffer` for custom career pages, much later

Reference assets:

- Job Seek: strongest source for ATS monitors and discovery ideas
- Career-Ops: reverse ATS scan pattern

### 2. Local Store

Use SQLite for the first serious build.

Core tables:

- `companies`
- `boards`
- `jobs`
- `job_identity_keys`
- `job_scores`
- `applications`
- `application_events`
- `answers`
- `model_runs`
- `browser_runs`
- `audit_events`

Why SQLite:

- Local-first
- Cheap
- Easy backup
- Good enough for a single-user MVP
- Can later migrate to Postgres if needed

### 2.1 Job Identity And Duplicate Prevention

Avoiding duplicate applications is a hard product requirement.

The system needs an application ledger that is checked before any apply workflow starts. A fetched job can appear under different URLs over time, especially when ATS platforms rotate links, add tracking params, or expose both job-page and application-page URLs.

Store multiple identity keys per job:

- canonical job URL
- canonical application URL
- ATS provider
- ATS board token
- ATS job id
- requisition id
- company slug
- normalized title
- normalized location
- content hash of title, company, and description

For Greenhouse, prefer identity in this order:

1. Greenhouse job `id` if available
2. `requisition_id` if available
3. canonical `absolute_url`
4. canonical application URL
5. fallback fingerprint: provider, board token, normalized title, normalized location

Application status should live in `applications`, not only in `jobs`, because the same job may be rediscovered later.

Suggested statuses:

- `seen`
- `shortlisted`
- `prepared`
- `autofilled`
- `needs_review`
- `approved_to_submit`
- `submitted`
- `skipped`
- `rejected`
- `expired`
- `duplicate_blocked`
- `failed`

Before opening Chrome, the app should run:

1. Resolve job identity keys
2. Check if any key maps to an existing `submitted`, `approved_to_submit`, `autofilled`, or `prepared` application
3. If yes, block by default and show the prior application record
4. Allow manual override only with a reason

This ledger should be append-only for events. Never silently overwrite old application history.

### 3. Candidate Profile

Files:

- `profile.yml`
- `answers.yml`
- `resume/`
- optional `preferences.yml`

Profile contains:

- name, email, phone
- location and remote preferences
- links: LinkedIn, GitHub, portfolio
- work authorization only if user chooses to store it
- compensation and sensitive fields only if user chooses to store them

Answers contains:

- reusable screening answers
- normalized question text
- source of truth notes
- last reviewed timestamp

Important rule:

Sensitive fields are never guessed. Missing sensitive answers become UI prompts.

### 4. Filtering And Rating Pipeline

Pipeline:

1. Ingest jobs
2. Normalize jobs
3. Resolve identity keys
4. Dedupe by ATS id, requisition id, canonical URL, and fallback fingerprint
5. Check application ledger
6. Hard filter
7. Cheap rank
8. Local AI score
9. Cloud AI score only for finalists
10. User review

Hard filters:

- job age
- location
- remote/hybrid/on-site
- title keywords
- seniority mismatch
- excluded companies
- excluded terms

Cheap rank:

- title match
- department match
- skill keyword overlap
- location fit
- company priority
- recency

Local AI score:

- embedding similarity between resume/profile and job description
- local LLM summary or fit rationale

Cloud AI score:

- only for top N jobs
- only when local confidence is uncertain
- only when user requests advanced reasoning
- cached by job description hash

### 5. Model Router

This is the key to multi-model readiness and cost control.

The app should not call OpenAI, DeepSeek, or a local model directly from business logic. It should call a `ModelRouter`.

Model router responsibilities:

- provider selection
- fallback order
- budget limits
- retry policy
- prompt caching
- response schema validation
- model run logging
- privacy mode enforcement

Provider interface:

```ts
type ModelTask =
  | "job_score"
  | "job_summary"
  | "cover_note"
  | "screening_answer"
  | "field_classification";

type ModelProvider = {
  id: string;
  kind: "local" | "cloud";
  supports(task: ModelTask): boolean;
  run(input: ModelRequest): Promise<ModelResponse>;
};
```

Initial providers:

- `LocalOpenAICompatibleProvider`
- `CloudOpenAICompatibleProvider`

This keeps us flexible because Ollama, LM Studio, OpenAI, DeepSeek, and many hosted gateways can use OpenAI-compatible APIs.

Cost policy:

- local model for bulk scoring
- cloud model for top candidates only
- cache every model output by input hash
- never send resume/profile to cloud unless privacy mode allows it
- summarize job descriptions before expensive calls
- use structured outputs so we do not waste retries

### 6. Browser Automation Layer

First target:

- dedicated Chrome profile
- visible browser
- Chrome launched with `--user-data-dir` and `--remote-debugging-port`
- Playwright or Chrome DevTools Protocol connection

Core browser flow:

1. Launch project Chrome profile
2. Check application ledger before opening the URL
3. Open job/application URL
4. Detect Greenhouse form structure
5. Fill known fields
6. Upload resume
7. Detect unknown questions
8. Match questions to `answers.yml`
9. Pause for missing/sensitive answers
10. Present final review
11. Submit only after user approval
12. Write application event history after every meaningful step

Reference assets:

- ApplyPilot: Chrome CDP worker pattern
- Chrome DevTools MCP: live Chrome control
- Playwright MCP: accessibility snapshot and form tools
- Career-Ops: safety gates

### 7. UI

Start with a local web UI after the CLI core works.

Primary views:

- `Jobs`: fetched jobs, filters, score, age, source
- `Shortlist`: best matches ready for review
- `Application`: form status, fields filled, fields needing input
- `Profile`: candidate data and reusable answers
- `Runs`: audit trail and errors
- `Settings`: model providers, budgets, privacy mode

Key UI actions:

- `Fetch jobs`
- `Rate jobs`
- `Prepare application`
- `Open in Chrome`
- `Autofill`
- `Approve submit`
- `Skip`

The UI should show why a job was ranked highly, not just a score.

## Safety And Duplicate Rules

- Do not invent answers.
- Do not fill legal, demographic, disability, veteran, sponsorship, salary, background-check, relocation, or self-identification fields unless explicitly stored or confirmed.
- Never click final submit by default.
- Never apply to a job if the application ledger says it was already submitted, unless the user explicitly overrides with a reason.
- Default to a maximum of `10` submitted applications per day.
- Submit applications one at a time; do not run parallel submit flows.
- Enforce a cooldown between submitted applications.
- Warn before submitting multiple applications to the same company on the same day.
- Keep a visible browser for autofill and submit review.
- Log every filled field and every skipped or needs-confirmation field.
- Keep profile, resume, answer, job, and browser data local by default.

## Rate Limits And Anti-Abuse Controls

The system should behave like a careful human assistant, not a high-volume bot.

Fetch controls:

- Use per-domain and per-board rate limits.
- Avoid parallel requests to the same ATS host.
- Back off on `429`, `403`, captchas, timeouts, and repeated failures.
- Respect `Retry-After` when a server provides it.
- Cache fetched jobs and avoid refetching unchanged boards aggressively.

Apply controls:

- Default daily submit cap: `10`.
- Default per-company submit cap: `1` per day unless the user overrides.
- Default minimum cooldown after submit: `5` to `10` minutes.
- No parallel submits.
- Browser stays visible.
- Captcha or bot challenge pauses the run for manual review.
- API submission is not used unless the employer explicitly provides authorized credentials.

Source health states:

- `healthy`
- `rate_limited`
- `captcha_seen`
- `login_required`
- `manual_only`
- `blocked`
- `unstable`

## Cost Control Strategy

Cheapest path:

1. Fetch jobs using APIs, no model
2. Deduplicate and hard-filter using code
3. Use local embedding or keyword scoring for all jobs
4. Use local LLM for explanations when available
5. Use cloud LLM only on top 5 to 20 jobs
6. Cache all scoring by job hash
7. Cache reusable screening answers
8. Never use AI for deterministic Greenhouse field filling

Suggested default policy:

- `bulk_scan`: no AI
- `bulk_rank`: local model only
- `top_match_reasoning`: local first, cloud fallback
- `screening_answer`: local first, cloud only after user approval
- `submit_review`: no AI required, deterministic checklist

## MVP Build Order

### Milestone 1: Job Scanner

Build:

- `boards.yml`
- Greenhouse fetcher
- normalized job schema
- identity key resolver
- application ledger duplicate check
- last 6 hours filter
- keyword/location filters
- JSON/SQLite output

Success:

- We can fetch recent software engineering jobs from known Greenhouse boards and avoid re-queuing jobs we already acted on.

### Milestone 2: Rating Engine

Build:

- deterministic score
- local model provider interface
- score explanations
- cached `model_runs`

Success:

- We can produce a ranked shortlist without cloud spend.

### Milestone 3: Review UI

Build:

- local dashboard
- shortlist view
- profile editor
- model settings
- approve/skip flow

Success:

- User can inspect and select jobs before any browser automation.

### Milestone 4: Greenhouse Autofill

Build:

- dedicated Chrome profile launcher
- Greenhouse form detector
- known field mapper
- resume upload
- unknown question detection
- pause and ask UI

Success:

- User clicks `Autofill`, browser fills the application, then stops for review.

### Milestone 5: Approved Submit

Build:

- final review checklist
- explicit submit button in UI
- audit log
- status update after submit

Success:

- Application is only submitted after the user approves it.

## Use Of Existing Reference Projects

| Project | Use |
| --- | --- |
| Job Seek | Study discovery, Greenhouse monitor, board registry patterns |
| Career-Ops | Study local-first workflow, tracker, human safety gates |
| ApplyPilot | Study Chrome launch/CDP concept only |
| Playwright MCP | Possible browser control layer |
| Chrome DevTools MCP | Possible live Chrome control layer |
| Stagehand | Later flexible browser automation |
| Browser Use | Later Python agent experiments, not MVP base |
| BrowserOS | Optional runtime reference, too heavy for MVP |
| Skyvern | Optional RPA reference, too heavy for MVP |
| AIHawk | Historical reference only |

## Strategic Position

The first product should feel less like a bot and more like a job-search copilot with a visible handoff point.

The wedge:

> Find fresh compatible jobs, prepare the application, fill it in a real browser, and wait for my approval.

That is credible, useful, and safer than a fully autonomous apply bot.

## Open Decisions

1. `Node/TypeScript` or `Python`

Recommendation: `Node/TypeScript` for MVP because Greenhouse fetching, Playwright, Chrome DevTools, and later UI all fit cleanly.

2. `Playwright direct` or `Chrome DevTools MCP`

Recommendation: direct Playwright/CDP for product code. MCP is useful for agent operation and debugging, but product code should stay deterministic.

3. Dedicated profile or personal Chrome profile

Recommendation: dedicated project Chrome profile. Safer, persistent, and easier to debug.

4. SQLite or files first

Recommendation: SQLite. The workflow needs state: seen jobs, scores, model runs, browser runs, applications, audit events.

5. Local model runtime

Recommendation: support OpenAI-compatible local endpoints first. That lets us plug in Ollama or LM Studio without hard-coding either.
