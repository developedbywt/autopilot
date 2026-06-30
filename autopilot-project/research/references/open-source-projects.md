# Open Source References

This workspace keeps reference projects separate from any code we design or build.

## Local Research Snapshot

- Source snapshots: `autopilot-project/research/repos/as-of-2026-06-30`
- Analysis report: `autopilot-project/research/analysis/2026-06-30-reference-project-analysis.md`
- Note: These local copies were created from GitHub source archives before Git was installed. Git is now available for future clone/update work.

## ApplyPilot

- Repository: https://github.com/Pickle-Pixel/ApplyPilot
- License: AGPL-3.0
- Useful to study: autonomous application pipeline, browser-driven form filling, staged discovery/scoring/tailoring/apply flow.
- Caution: do not copy code into our project without an explicit license decision.

## Career-Ops

- Repository: https://github.com/santifer/career-ops
- License: MIT
- Useful to study: local-first architecture, human-in-the-loop workflow, data contract separating system files from user files, Codex-friendly agent instructions, tracker/dashboard patterns.
- Caution: broad scope; we should avoid inheriting more complexity than we need for a first version.

## BrowserOS

- Repository: https://github.com/browseros-ai/BrowserOS
- License: AGPL-3.0
- Useful to study or use: agent-friendly browser runtime, local browser automation, MCP integration, persistent sessions for real application portals.
- Caution: likely a runtime/tooling dependency candidate, not a codebase to clone into our app. Do not copy code without an explicit license decision.

## Browser Use

- Repository: https://github.com/browser-use/browser-use
- License: MIT
- Useful to study or use: Python AI browser-agent layer, persistent browser automation, real-browser profiles, job-application form-filling examples.
- Caution: powerful high-level agents can be less predictable than deterministic Playwright flows; keep approval gates around sensitive actions. Its cloud/captcha/stealth posture is not a fit for our compliance-first product posture.

## Workday Auto

- Repository: https://github.com/Amgenene/workday_auto
- License: no license detected in GitHub metadata or local clone.
- Useful to study: Workday-specific Selenium selectors, account/signup flow handling, resume upload flow, sentence-embedding question matching, and a learning loop for fields the user fixes manually.
- Caution: do not copy code without a license decision. It submits automatically, guesses unknown dropdowns, hardcodes candidate answers, and is more prototype than platform.

## Stagehand

- Repository: https://github.com/browserbase/stagehand
- License: MIT
- Useful to study or use: TypeScript browser-agent SDK that mixes deterministic code with natural-language actions, previews AI actions, and caches repeatable actions.
- Caution: best fit if we choose a Node/TypeScript stack; Browserbase cloud features are optional but may influence examples.

## Playwright MCP

- Repository: https://github.com/microsoft/playwright-mcp
- License: Apache-2.0
- Useful to study or use: MCP browser automation via Playwright accessibility snapshots, Codex-compatible setup, minimal extra product surface.
- Caution: lower-level than agent frameworks; we still need our own workflow, safety gates, and data model.

## Chrome DevTools MCP

- Repository: https://github.com/ChromeDevTools/chrome-devtools-mcp
- License: Apache-2.0
- Useful to study or use: official Chrome DevTools-powered MCP server for controlling and inspecting a live Chrome browser, including existing browser sessions.
- Caution: exposes browser content to the MCP client; sensitive fields need strict consent and review gates.

## Skyvern

- Repository: https://github.com/Skyvern-AI/skyvern
- License: AGPL-3.0
- Useful to study or use: AI browser workflow automation, Playwright-compatible SDK, visual workflow builder, existing Chrome control.
- Caution: AGPL license and larger platform scope make it a reference or optional service candidate, not a first project base.

## AIHawk

- Repository: https://github.com/feder-cr/Jobs_Applier_AI_Agent_AIHawk
- License: AGPL-3.0
- Useful to study: older LinkedIn-focused auto-apply patterns and history of job-application automation.
- Caution: archived on May 17, 2026, provider plugins removed, AGPL license; not a good base for new work.

## Job Seek

- Repository: https://github.com/colophon-group/jobseek
- License: MIT code; job-posting dataset under CC BY-NC 4.0
- Useful to study or use: direct company-career-page monitoring, per-ATS monitors, API sniffing for custom career sites, career-page discovery from homepages, large board registry patterns.
- Caution: do not treat the collected job data as commercially reusable. The architecture is larger than our MVP; borrow the discovery ideas, not the whole platform.
