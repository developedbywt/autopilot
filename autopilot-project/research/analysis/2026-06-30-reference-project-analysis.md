# Reference Project Analysis, As Of 2026-06-30

## Scope

We reviewed the open source projects discussed for a semi-auto job application assistant whose first MVP is:

- open a local Chrome profile
- visit given Greenhouse job/application URLs
- autofill known fields from a candidate profile
- pause for unknown/sensitive questions
- stop before final submit unless explicitly enabled later

At the time this research pass was created, the local copies were GitHub source archive snapshots rather than `git clone` worktrees. Git has since been installed and is available for future clone/update work.

Local snapshot root:

`autopilot-project/research/repos/as-of-2026-06-30`

## Live Repository Metadata

Pulled from the GitHub repository API on 2026-06-30.

| Repo | License | Pushed at UTC | Archived | Local snapshot |
| --- | --- | --- | --- | --- |
| [Pickle-Pixel/ApplyPilot](https://github.com/Pickle-Pixel/ApplyPilot) | AGPL-3.0 | 2026-03-08T19:12:34Z | false | `repos/as-of-2026-06-30/applypilot/ApplyPilot-main` |
| [santifer/career-ops](https://github.com/santifer/career-ops) | MIT | 2026-06-29T19:27:45Z | false | `repos/as-of-2026-06-30/career-ops/career-ops-main` |
| [browseros-ai/BrowserOS](https://github.com/browseros-ai/BrowserOS) | AGPL-3.0 | 2026-06-30T01:56:59Z | false | `repos/as-of-2026-06-30/browseros/BrowserOS-main` |
| [browser-use/browser-use](https://github.com/browser-use/browser-use) | MIT | 2026-06-29T07:24:50Z | false | `repos/as-of-2026-06-30/browser-use/browser-use-main` |
| [browserbase/stagehand](https://github.com/browserbase/stagehand) | MIT | 2026-06-29T23:53:11Z | false | `repos/as-of-2026-06-30/stagehand/stagehand-main` |
| [microsoft/playwright-mcp](https://github.com/microsoft/playwright-mcp) | Apache-2.0 | 2026-06-29T23:06:50Z | false | `repos/as-of-2026-06-30/playwright-mcp/playwright-mcp-main` |
| [ChromeDevTools/chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp) | Apache-2.0 | 2026-06-29T14:53:02Z | false | `repos/as-of-2026-06-30/chrome-devtools-mcp/chrome-devtools-mcp-main` |
| [Skyvern-AI/skyvern](https://github.com/Skyvern-AI/skyvern) | AGPL-3.0 | 2026-06-30T03:30:16Z | false | `repos/as-of-2026-06-30/skyvern/skyvern-main` |
| [feder-cr/Jobs_Applier_AI_Agent_AIHawk](https://github.com/feder-cr/Jobs_Applier_AI_Agent_AIHawk) | AGPL-3.0 | 2026-05-17T00:16:40Z | true | `repos/as-of-2026-06-30/aihawk/Jobs_Applier_AI_Agent_AIHawk-main` |
| [colophon-group/jobseek](https://github.com/colophon-group/jobseek) | MIT code, CC BY-NC 4.0 job data | 2026-06-22T13:01:50Z | false | `repos/as-of-2026-06-30/jobseek/jobseek-main` |
| [Amgenene/workday_auto](https://github.com/Amgenene/workday_auto) | None detected | 2025-03-20T20:27:53Z | false | `repos/as-of-2026-06-30/workday-auto/workday_auto` |

## High-Level Recommendation

Do not adopt any one repo as the base app.

For our MVP, the clean path is a small local tool built from primitives:

1. Greenhouse scanner using the public per-company board API.
2. Dedicated Chrome profile launched with a remote debugging port.
3. Deterministic Greenhouse form autofill first.
4. Human confirmation for sensitive or unknown fields.
5. Stop-before-submit by default.

This gives us the shortest route to your stated MVP without importing a large AGPL codebase, a full RPA platform, or a broad job-search operating system.

## Best Borrowable Ideas

| Need | Best reference | What to borrow conceptually |
| --- | --- | --- |
| Greenhouse job discovery | Job Seek, Career-Ops | Token extraction, `boards-api.greenhouse.io`, `first_published` filtering, dedupe/history |
| Chrome profile control | ApplyPilot, Chrome DevTools MCP, Skyvern | Launch Chrome with `--user-data-dir` and `--remote-debugging-port`, then connect over CDP |
| Human-in-the-loop application safety | Career-Ops | Never invent legal/demographic/visa/salary answers; review before final submit |
| Repeatable browser automation | Playwright MCP, Chrome DevTools MCP, Stagehand | Accessibility snapshots, `fill_form`, file upload, CDP connection to running Chrome |
| Future generic sites beyond Greenhouse | Stagehand, Browser Use, Skyvern | Natural-language actions for unknown forms after deterministic Greenhouse flow is stable |
| Future Workday support | Workday Auto | Workday-specific selectors, account-flow edge cases, question matching, manual-repair learning loop |
| Large-scale career site discovery | Job Seek | Board registry, monitor/scraper split, API sniffing, career page discovery |

## Greenhouse Scanning

Greenhouse does not provide a global search API for "all software engineer jobs." It does provide a public board API per company board token:

`https://boards-api.greenhouse.io/v1/boards/{token}/jobs?content=true`

Useful fields seen in the local references:

- `absolute_url`
- `title`
- `location`
- `offices`
- `departments`
- `content`
- `first_published`
- `updated_at`

Job Seek's Greenhouse monitor is the cleanest local reference. It derives board tokens from `boards.greenhouse.io`, `job-boards.*.greenhouse.io`, embedded board URLs, page HTML patterns, and slug probes. It maps `first_published` to a `date_posted` field.

Career-Ops has a useful reverse ATS scanner pattern: it loads public ATS company directory datasets, constructs Greenhouse/Lever/Ashby/Workday board URLs, filters by publish date, title, location, and seen history. Before relying on any external dataset in our product, we should verify that dataset's license and durability.

MVP implication:

- For "last 6 hours," use known Greenhouse tokens first.
- Filter `first_published >= now - 6 hours`.
- Filter title/department/content for software engineering terms.
- Store seen URLs to avoid reopening the same jobs.
- Add broader company discovery later.

## Autofill And Browser Control

ApplyPilot's browser launcher is the most directly relevant implementation shape. It launches Chrome with:

- `--remote-debugging-port={port}`
- `--user-data-dir={profile_dir}`
- `--profile-directory=Default`
- first-run and crash-restore suppression flags

Then it configures Playwright MCP to connect to the running Chrome CDP endpoint.

For our MVP, I would not copy ApplyPilot code because it is AGPL. But the architecture is sound:

1. Start a dedicated Chrome profile for this project.
2. Let the user sign in or configure the profile manually once.
3. Connect our automation through CDP.
4. Navigate to each Greenhouse job/application URL.
5. Fill deterministic fields.
6. Pause on unknown custom questions.
7. Leave the browser visible for review.

I would prefer a dedicated project profile over cloning the user's real Chrome profile. It reduces privacy blast radius and avoids copying cookies/password stores around.

## Project Notes

### ApplyPilot

Approach:

- End-to-end autonomous pipeline: discover, enrich, score, tailor resume, cover letter, auto-apply.
- Uses a database queue of jobs and marks apply status.
- Launches Chrome workers with CDP ports.
- Uses Claude Code plus Playwright MCP for the apply step.
- Supports dry-run mode, but normal path is submit-capable.

Useful:

- Chrome lifecycle and remote-debugging shape.
- Queue/status model for applications.
- Dry-run concept.

Caution:

- AGPL-3.0.
- More autonomous than we want.
- Submitting automatically is risky for legal, quality, and anti-spam reasons.

### Career-Ops

Approach:

- Local-first job-search command center.
- Human-in-the-loop by design.
- It evaluates jobs, drafts materials, scans portals, tracks applications, and supports a dashboard.
- Apply mode reads active Chrome/screenshot/form context and produces copy-paste answers.
- Explicitly refuses to submit without user review.

Useful:

- Safety policy and candidate-data separation.
- Tracker and scan-history ideas.
- Reverse ATS scanner.
- Liveness checks before wasting time on dead postings.

Caution:

- Broad scope. We should not inherit the whole system for a focused MVP.

### Job Seek

Approach:

- Monitors 4,400+ direct company career pages.
- Uses `companies.csv` and `boards.csv`.
- Splits the crawler into monitors and scrapers.
- Rich monitors, such as Greenhouse, return full job data and skip separate scraping.
- Includes API sniffing and career-page discovery for non-standard sites.

Useful:

- Best reference for "how did it find/cloak career websites?"
- It does not clone websites. It builds board configs, detects ATS APIs, sniffs dynamic API responses, and falls back to DOM/job-link scraping.
- Strong Greenhouse monitor.

Caution:

- Job-posting dataset is CC BY-NC 4.0.
- Bigger than MVP.

### BrowserOS

Approach:

- Chromium fork with AI agent features, MCP server, browser extension UI, CLI, and CDP-backed tools.
- Browser build requires roughly 100 GB for Chromium source/build artifacts.

Useful:

- Interesting runtime/reference for agent-native browsing and MCP.

Caution:

- AGPL-3.0.
- Too heavy as an MVP base.
- Better evaluated later as an optional runtime, not our core.

### Browser Use

Approach:

- Python AI browser-agent framework.
- Has a job-application example that fills and submits an application.
- Supports real Chrome profiles, CDP connections, allowed/prohibited domains, sensitive-data placeholders, local models, and multiple cloud model providers.
- Its README and agent docs strongly promote cloud browsers, stealth, proxies, and captcha handling.

Useful:

- Useful later as an optional agent layer for unknown forms, especially if we choose or tolerate a Python sidecar.
- The real-browser-profile, allowed-domain, and sensitive-data ideas are directly relevant to our product design.

Caution:

- The example tells the agent to submit and "best guess" unknown fields. We should not use that behavior. Our system should require confirmation for unknown or sensitive answers.
- The cloud profile sync and captcha/stealth positioning are a poor fit for our privacy-first, compliance-first product.
- For the Greenhouse MVP, it is too high-level and less predictable than deterministic Playwright/CDP code.

Decision:

- Do not make Browser Use the MVP base.
- Keep it as a later optional fallback for non-Greenhouse sites after we have our ledger, approval gates, and field policy working.

### Workday Auto

Approach:

- Small Python/Selenium Workday automation prototype.
- Reads job URLs from `config/jobs.txt` and profile data from `config/profile.yaml`.
- Opens each Workday URL, clicks Apply, signs up or signs in, uploads resume, fills forms, and advances through pages.
- Uses hardcoded `questionsToActions` plus sentence-transformer matching for common questions.
- Includes an interaction learner that observes manual fixes and records mappings for later runs.

Useful:

- Best narrow reference so far for Workday-specific page flow.
- The "learn from manual correction" loop is a strong product idea: when our autofill pauses and the user fixes a field, we can save the normalized question, element type, answer, and company/ATS context for next time.
- Its closed-job checks and "already applied" detection are worth copying conceptually, not literally.

Caution:

- No license detected, so do not copy code into our product.
- It clicks the final submit button automatically.
- It guesses unknown dropdowns and fallback values.
- It hardcodes sensitive/legal/demographic-style answers directly in code.
- It launches a fresh Selenium ChromeDriver per job instead of using our controlled project profile and CDP workflow.
- Several modules appear incomplete or prototype-grade.

Decision:

- Clone and study only. Do not depend on it and do not import its code.
- Use it later when we design a Workday adapter, after the Greenhouse MVP and duplicate ledger are stable.

### Stagehand

Approach:

- TypeScript framework mixing deterministic browser code with natural-language actions.
- Has `act`, `agent`, and `extract` primitives, plus caching/self-healing concepts.

Useful:

- Strong fit if we choose Node/TypeScript and want to graduate from deterministic Greenhouse selectors to more flexible automation.

Caution:

- Adds another abstraction. For the Greenhouse MVP, direct Playwright/CDP may be simpler.

### Playwright MCP

Approach:

- MCP interface over Playwright.
- Uses accessibility snapshots and browser tools such as navigate, click, type, fill form, upload file, screenshot, and storage state.
- Can connect to a running Chrome/Edge instance through CDP.

Useful:

- Good browser-control layer for agent-driven runs.
- Apache-2.0.

Caution:

- Still needs our workflow, profile data model, and safety gates.

### Chrome DevTools MCP

Approach:

- Official Chrome DevTools-powered MCP server.
- Can control and inspect a live Chrome browser.
- Supports connecting to `http://127.0.0.1:9222`, custom user data dirs, isolated mode, headless mode, and network allow/block lists.

Useful:

- Strong match for "open a Chrome profile."
- Apache-2.0.

Caution:

- Browser content is exposed to the MCP client. We need clear consent and sensitive-data handling.
- Usage statistics are on by default unless opted out.

### Skyvern

Approach:

- Full AI browser workflow/RPA platform using LLMs, computer vision, Playwright, UI/workflow builder, and cloud/local options.
- Can control an existing Chrome browser over remote debugging.
- Has human interaction workflow nodes.

Useful:

- Good reference for generic browser automation and human pauses.

Caution:

- AGPL-3.0.
- Platform-sized. Too much for a simple Greenhouse autofill MVP.

### AIHawk

Approach:

- Older job applier agent, LinkedIn-oriented history.
- GitHub repository is archived as of this analysis.
- Provider plugins have been removed from the repo.

Useful:

- Historical reference only.

Caution:

- Archived.
- AGPL-3.0.
- Not a good base.

## Recommended MVP Architecture

### 1. Data Files

- `profile.json` or `profile.yml`: name, email, phone, location, LinkedIn, GitHub, website, work authorization answers if the user chooses to store them.
- `answers.yml`: reusable custom answers, keyed by normalized question text.
- `boards.yml`: Greenhouse board tokens and company names.
- `jobs.jsonl` or SQLite: discovered jobs, seen URLs, status, timestamps.
- `resume/`: resume file path(s).

### 2. Scanner

Start Greenhouse-only:

- Read board tokens from `boards.yml`.
- Fetch `https://boards-api.greenhouse.io/v1/boards/{token}/jobs?content=true`.
- Filter by `first_published` window, title keywords, departments, and location.
- Dedupe by `absolute_url`.
- Emit a reviewable queue.

Later:

- Add company discovery from Job Seek-style career-page detection.
- Add Lever/Ashby/Workday after Greenhouse is stable.
- Add liveness verification for application URLs.

### 3. Browser Runner

Start visible Chrome:

- dedicated `data/chrome-profile`
- `--remote-debugging-port=9222`
- `--user-data-dir=<project profile>`
- connect with Playwright or Chrome DevTools

Then:

- navigate to the job/application URL
- detect Greenhouse form fields
- fill known personal fields
- upload resume
- detect custom questions
- answer only from `answers.yml` or explicit profile fields
- pause for user input otherwise
- stop before submit

### 4. Safety Rules

- Do not invent answers.
- Do not fill legal, demographic, disability, veteran, sponsorship, salary, background-check, relocation, or self-identification fields unless explicitly stored or confirmed.
- Never click final submit by default.
- Keep a visible browser.
- Log every filled field and every skipped/needs-confirmation field.
- Keep profile/browser data local.

## Stack Choice

My current preference for this MVP is Node/TypeScript with Playwright or Chrome DevTools CDP.

Reason:

- Career-Ops, Stagehand, Playwright MCP, and Chrome DevTools MCP all line up naturally with Node/TypeScript.
- Greenhouse scanning is simple HTTP + JSON.
- Browser control and file upload are straightforward.
- We can later add Stagehand for flexible form handling without rewriting the scanner.

Python remains viable if we want Browser Use or Skyvern-style agents early. I would choose Python only if the first MVP requires high-level AI navigation across many unknown application systems. It does not; Greenhouse is predictable enough to start deterministic.

## Concrete Next Step

Before building product code, decide one thing:

Use a dedicated project Chrome profile, or attach to an already-running user Chrome profile.

I recommend the dedicated project profile. It is safer, easier to automate, and still persistent across runs.
