# Greenhouse Rich Scanner Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build the first working local wrapper scanner: Greenhouse rich fetch, SQLite-backed identity/dedupe, new/updated/duplicate classification, and optional `career-ops` pipeline export.

**Architecture:** Create a small TypeScript CLI inside `autopilot-project` without modifying the third-party `career-ops` snapshot. The scanner reads local YAML config, fetches Greenhouse jobs with `content=true`, normalizes jobs, resolves identity keys, stores scan state in SQLite, and exports newly discovered relevant jobs to a `career-ops`-compatible `pipeline.md`.

**Tech Stack:** Node.js 24, TypeScript, Vitest, `better-sqlite3`, `js-yaml`, native `fetch`, ESM modules.

---

## File Structure

Create these files:

- `autopilot-project/package.json` - scripts and dependencies for the wrapper scanner.
- `autopilot-project/tsconfig.json` - strict TypeScript config.
- `autopilot-project/vitest.config.ts` - unit and integration test config.
- `autopilot-project/config/sources.example.yml` - sample Greenhouse source config.
- `autopilot-project/src/core/types.ts` - shared normalized job, scan, and classification types.
- `autopilot-project/src/core/url.ts` - URL canonicalization helpers.
- `autopilot-project/src/core/hash.ts` - stable content hash helper.
- `autopilot-project/src/core/yoe.ts` - deterministic YOE extraction.
- `autopilot-project/src/sources/greenhouse.ts` - Greenhouse rich source fetcher and normalizer.
- `autopilot-project/src/db/schema.ts` - SQLite schema creation.
- `autopilot-project/src/db/store.ts` - insert/update/query API for jobs, identity keys, snapshots, and scan runs.
- `autopilot-project/src/export/careerOpsPipeline.ts` - writer for `career-ops`-compatible `pipeline.md`.
- `autopilot-project/src/config/loadSources.ts` - YAML config loader.
- `autopilot-project/src/scan/runScan.ts` - orchestration layer.
- `autopilot-project/src/cli.ts` - command-line entrypoint.
- `autopilot-project/tests/fixtures/greenhouse-openai.json` - minimal Greenhouse API fixture.
- `autopilot-project/tests/*.test.ts` - focused test files per unit.

Modify these files:

- `.gitignore` - ensure `autopilot-project/.data/` and generated pipeline output are ignored except examples.
- `autopilot-project/docs/high-level-architecture.md` - add a short note that Phase 1 uses the wrapper scanner.

---

### Task 1: Project Scaffold And Test Runner

**Files:**
- Create: `autopilot-project/package.json`
- Create: `autopilot-project/tsconfig.json`
- Create: `autopilot-project/vitest.config.ts`
- Modify: `.gitignore`

- [ ] **Step 1: Create the failing smoke test**

Create `autopilot-project/tests/smoke.test.ts`:

```ts
import { describe, expect, it } from "vitest";

describe("scanner project", () => {
  it("runs tests", () => {
    expect("autopilot").toBe("autopilot");
  });
});
```

- [ ] **Step 2: Add project package files**

Create `autopilot-project/package.json`:

```json
{
  "name": "autopilot-source-layer",
  "version": "0.1.0",
  "private": true,
  "type": "module",
  "scripts": {
    "test": "vitest run",
    "test:watch": "vitest",
    "typecheck": "tsc --noEmit",
    "scan": "tsx src/cli.ts scan"
  },
  "dependencies": {
    "better-sqlite3": "^12.2.0",
    "js-yaml": "^4.1.0"
  },
  "devDependencies": {
    "@types/better-sqlite3": "^7.6.13",
    "@types/js-yaml": "^4.0.9",
    "@types/node": "^24.0.10",
    "tsx": "^4.20.3",
    "typescript": "^5.8.3",
    "vitest": "^3.2.4"
  }
}
```

Create `autopilot-project/tsconfig.json`:

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "NodeNext",
    "moduleResolution": "NodeNext",
    "strict": true,
    "esModuleInterop": true,
    "forceConsistentCasingInFileNames": true,
    "skipLibCheck": true,
    "resolveJsonModule": true,
    "outDir": "dist",
    "types": ["node", "vitest"]
  },
  "include": ["src/**/*.ts", "tests/**/*.ts", "vitest.config.ts"]
}
```

Create `autopilot-project/vitest.config.ts`:

```ts
import { defineConfig } from "vitest/config";

export default defineConfig({
  test: {
    environment: "node",
    include: ["tests/**/*.test.ts"]
  }
});
```

- [ ] **Step 3: Update `.gitignore`**

Append these lines to `.gitignore`:

```gitignore
autopilot-project/.data/
autopilot-project/tmp/
autopilot-project/data/pipeline.md
```

- [ ] **Step 4: Install dependencies**

Run:

```powershell
cd "C:\Users\woshi\OneDrive\Documents\Semi Auto Apply\autopilot-project"
pnpm install
```

If `pnpm` is unavailable on PATH, use the bundled runtime:

```powershell
& "C:\Users\woshi\.cache\codex-runtimes\codex-primary-runtime\dependencies\bin\pnpm.cmd" install
```

Expected: `node_modules/` and `pnpm-lock.yaml` are created.

- [ ] **Step 5: Run tests and typecheck**

Run:

```powershell
pnpm test
pnpm typecheck
```

Expected: smoke test passes and TypeScript reports no errors.

- [ ] **Step 6: Commit**

```powershell
git add .gitignore autopilot-project/package.json autopilot-project/pnpm-lock.yaml autopilot-project/tsconfig.json autopilot-project/vitest.config.ts autopilot-project/tests/smoke.test.ts
git commit -m "chore: scaffold scanner project"
```

---

### Task 2: Core Types, URL Canonicalization, Hashing, And YOE

**Files:**
- Create: `autopilot-project/src/core/types.ts`
- Create: `autopilot-project/src/core/url.ts`
- Create: `autopilot-project/src/core/hash.ts`
- Create: `autopilot-project/src/core/yoe.ts`
- Test: `autopilot-project/tests/core.test.ts`

- [ ] **Step 1: Write failing core tests**

Create `autopilot-project/tests/core.test.ts`:

```ts
import { describe, expect, it } from "vitest";
import { contentHash } from "../src/core/hash.js";
import { canonicalizeUrl } from "../src/core/url.js";
import { extractYoe } from "../src/core/yoe.js";

describe("canonicalizeUrl", () => {
  it("removes tracking params and normalizes host", () => {
    expect(
      canonicalizeUrl("https://Job-Boards.Greenhouse.io/OpenAI/jobs/123?gh_src=x&utm_source=y#app")
    ).toBe("https://job-boards.greenhouse.io/OpenAI/jobs/123");
  });

  it("keeps meaningful query params", () => {
    expect(canonicalizeUrl("https://example.com/jobs?id=abc&utm_campaign=test")).toBe(
      "https://example.com/jobs?id=abc"
    );
  });
});

describe("contentHash", () => {
  it("is stable for whitespace-only changes", () => {
    const a = contentHash(["Software Engineer", "New York", "Build systems"]);
    const b = contentHash([" Software   Engineer ", "New York", "Build systems"]);
    expect(a).toBe(b);
  });
});

describe("extractYoe", () => {
  it("filters roles requiring more than three years", () => {
    expect(extractYoe("Requirements: 5+ years of software engineering experience")).toEqual({
      min: 5,
      max: null,
      status: "over_3"
    });
  });

  it("keeps entry level roles", () => {
    expect(extractYoe("New grad Software Engineer, 0-2 years experience")).toEqual({
      min: 0,
      max: 2,
      status: "keep"
    });
  });

  it("marks missing experience as unknown", () => {
    expect(extractYoe("Build product features with TypeScript and React")).toEqual({
      min: null,
      max: null,
      status: "unknown"
    });
  });
});
```

- [ ] **Step 2: Run test to verify it fails**

Run:

```powershell
pnpm test tests/core.test.ts
```

Expected: FAIL because modules do not exist.

- [ ] **Step 3: Implement core types**

Create `autopilot-project/src/core/types.ts`:

```ts
export type SourceKind = "greenhouse";

export type YoeStatus = "keep" | "over_3" | "unknown";

export type ScanClassification =
  | "new"
  | "updated"
  | "duplicate"
  | "reopened"
  | "newly_relevant"
  | "blocked_already_applied";

export type NormalizedJob = {
  source: SourceKind;
  company: string;
  title: string;
  externalJobId: string | null;
  requisitionId: string | null;
  canonicalUrl: string;
  applicationUrl: string | null;
  location: string;
  locations: string[];
  descriptionHtml: string;
  postedAt: string | null;
  departments: string[];
  raw: unknown;
  contentHash: string;
  yoeMin: number | null;
  yoeMax: number | null;
  yoeStatus: YoeStatus;
};

export type IdentityKey = {
  keyType:
    | "source_external_id"
    | "source_requisition_id"
    | "canonical_url"
    | "application_url"
    | "fallback_fingerprint";
  keyValue: string;
};

export type ScanSummary = {
  found: number;
  added: number;
  updated: number;
  duplicates: number;
  blockedAlreadyApplied: number;
  errors: number;
};
```

- [ ] **Step 4: Implement URL canonicalization**

Create `autopilot-project/src/core/url.ts`:

```ts
const TRACKING_PARAMS = new Set([
  "gh_src",
  "gh_jid",
  "utm_source",
  "utm_medium",
  "utm_campaign",
  "utm_term",
  "utm_content",
  "ref",
  "source"
]);

export function canonicalizeUrl(input: string): string {
  const url = new URL(input);
  url.protocol = "https:";
  url.hostname = url.hostname.toLowerCase();
  url.hash = "";

  for (const key of [...url.searchParams.keys()]) {
    if (TRACKING_PARAMS.has(key.toLowerCase())) {
      url.searchParams.delete(key);
    }
  }

  const query = url.searchParams.toString();
  return `${url.origin}${url.pathname.replace(/\/+$/, "")}${query ? `?${query}` : ""}`;
}
```

- [ ] **Step 5: Implement content hashing**

Create `autopilot-project/src/core/hash.ts`:

```ts
import { createHash } from "node:crypto";

function normalizePart(value: string | null | undefined): string {
  return (value ?? "").trim().replace(/\s+/g, " ").toLowerCase();
}

export function contentHash(parts: Array<string | null | undefined>): string {
  const normalized = parts.map(normalizePart).join("\n");
  return createHash("sha256").update(normalized).digest("hex");
}
```

- [ ] **Step 6: Implement YOE extraction**

Create `autopilot-project/src/core/yoe.ts`:

```ts
import type { YoeStatus } from "./types.js";

export type YoeResult = {
  min: number | null;
  max: number | null;
  status: YoeStatus;
};

const ENTRY_LEVEL_RE = /\b(new grad|entry[- ]level|early career|university graduate|campus)\b/i;
const RANGE_RE = /\b(\d+)\s*[-–]\s*(\d+)\s*\+?\s*(?:years|yrs)\b/i;
const PLUS_RE = /\b(\d+)\s*\+?\s*(?:years|yrs)\b/i;

export function extractYoe(text: string): YoeResult {
  if (ENTRY_LEVEL_RE.test(text)) {
    const range = text.match(RANGE_RE);
    return {
      min: range ? Number(range[1]) : 0,
      max: range ? Number(range[2]) : 3,
      status: "keep"
    };
  }

  const range = text.match(RANGE_RE);
  if (range) {
    const min = Number(range[1]);
    const max = Number(range[2]);
    return { min, max, status: min > 3 ? "over_3" : "keep" };
  }

  const plus = text.match(PLUS_RE);
  if (plus) {
    const min = Number(plus[1]);
    return { min, max: null, status: min > 3 ? "over_3" : "keep" };
  }

  return { min: null, max: null, status: "unknown" };
}
```

- [ ] **Step 7: Run tests**

Run:

```powershell
pnpm test tests/core.test.ts
pnpm typecheck
```

Expected: PASS.

- [ ] **Step 8: Commit**

```powershell
git add autopilot-project/src/core autopilot-project/tests/core.test.ts
git commit -m "feat: add scanner core utilities"
```

---

### Task 3: Greenhouse Rich Source

**Files:**
- Create: `autopilot-project/src/sources/greenhouse.ts`
- Create: `autopilot-project/tests/fixtures/greenhouse-openai.json`
- Test: `autopilot-project/tests/greenhouse.test.ts`

- [ ] **Step 1: Create Greenhouse fixture**

Create `autopilot-project/tests/fixtures/greenhouse-openai.json`:

```json
{
  "jobs": [
    {
      "id": 101,
      "title": "Software Engineer, Early Career",
      "absolute_url": "https://job-boards.greenhouse.io/openai/jobs/101?gh_src=test",
      "content": "<p>Build systems.</p><p>0-2 years experience preferred.</p>",
      "location": { "name": "San Francisco, CA" },
      "offices": [{ "name": "San Francisco" }],
      "departments": [{ "name": "Engineering" }],
      "first_published": "2026-06-30T12:00:00Z",
      "requisition_id": "REQ-101"
    },
    {
      "id": 102,
      "title": "Senior Software Engineer",
      "absolute_url": "https://job-boards.greenhouse.io/openai/jobs/102",
      "content": "<p>Requires 5+ years of experience.</p>",
      "location": { "name": "New York, NY" },
      "offices": [],
      "departments": [{ "name": "Engineering" }],
      "first_published": "2026-06-30T12:30:00Z",
      "requisition_id": "REQ-102"
    }
  ]
}
```

- [ ] **Step 2: Write failing Greenhouse tests**

Create `autopilot-project/tests/greenhouse.test.ts`:

```ts
import { describe, expect, it } from "vitest";
import fixture from "./fixtures/greenhouse-openai.json" with { type: "json" };
import { normalizeGreenhouseJobs, tokenFromGreenhouseUrl } from "../src/sources/greenhouse.js";

describe("tokenFromGreenhouseUrl", () => {
  it("extracts token from job-boards URL", () => {
    expect(tokenFromGreenhouseUrl("https://job-boards.greenhouse.io/openai")).toBe("openai");
  });

  it("extracts token from boards API URL", () => {
    expect(tokenFromGreenhouseUrl("https://boards-api.greenhouse.io/v1/boards/openai/jobs")).toBe(
      "openai"
    );
  });
});

describe("normalizeGreenhouseJobs", () => {
  it("normalizes rich job data and yoe", () => {
    const jobs = normalizeGreenhouseJobs({
      company: "OpenAI",
      boardToken: "openai",
      payload: fixture
    });

    expect(jobs).toHaveLength(2);
    expect(jobs[0]).toMatchObject({
      source: "greenhouse",
      company: "OpenAI",
      title: "Software Engineer, Early Career",
      externalJobId: "101",
      requisitionId: "REQ-101",
      canonicalUrl: "https://job-boards.greenhouse.io/openai/jobs/101",
      yoeStatus: "keep"
    });
    expect(jobs[1]?.yoeStatus).toBe("over_3");
  });
});
```

- [ ] **Step 3: Run test to verify it fails**

Run:

```powershell
pnpm test tests/greenhouse.test.ts
```

Expected: FAIL because `src/sources/greenhouse.ts` does not exist.

- [ ] **Step 4: Implement Greenhouse source**

Create `autopilot-project/src/sources/greenhouse.ts`:

```ts
import { contentHash } from "../core/hash.js";
import type { NormalizedJob } from "../core/types.js";
import { canonicalizeUrl } from "../core/url.js";
import { extractYoe } from "../core/yoe.js";

export type GreenhouseSourceConfig = {
  company: string;
  boardToken?: string;
  careersUrl?: string;
};

type GreenhousePayload = {
  jobs?: Array<Record<string, unknown>>;
};

export function tokenFromGreenhouseUrl(input: string): string | null {
  const url = new URL(input);
  const parts = url.pathname.split("/").filter(Boolean);
  if (url.hostname === "boards-api.greenhouse.io" && parts[0] === "v1" && parts[1] === "boards") {
    return parts[2] ?? null;
  }
  if (url.hostname === "job-boards.greenhouse.io" || url.hostname.endsWith(".greenhouse.io")) {
    return parts[0] ?? null;
  }
  return null;
}

export function greenhouseApiUrl(boardToken: string): string {
  return `https://boards-api.greenhouse.io/v1/boards/${boardToken}/jobs?content=true`;
}

function stringValue(value: unknown): string | null {
  return typeof value === "string" && value.trim() ? value : null;
}

function locationNames(raw: Record<string, unknown>): string[] {
  const names = new Set<string>();
  const location = raw.location as { name?: unknown } | undefined;
  if (typeof location?.name === "string" && location.name.trim()) names.add(location.name.trim());

  const offices = Array.isArray(raw.offices) ? raw.offices : [];
  for (const office of offices) {
    const name = (office as { name?: unknown }).name;
    if (typeof name === "string" && name.trim()) names.add(name.trim());
  }
  return [...names];
}

function departmentNames(raw: Record<string, unknown>): string[] {
  const departments = Array.isArray(raw.departments) ? raw.departments : [];
  return departments
    .map((department) => (department as { name?: unknown }).name)
    .filter((name): name is string => typeof name === "string" && name.trim().length > 0);
}

export function normalizeGreenhouseJobs(input: {
  company: string;
  boardToken: string;
  payload: GreenhousePayload;
}): NormalizedJob[] {
  const rawJobs = Array.isArray(input.payload.jobs) ? input.payload.jobs : [];

  return rawJobs.flatMap((raw) => {
    const absoluteUrl = stringValue(raw.absolute_url);
    const title = stringValue(raw.title);
    if (!absoluteUrl || !title) return [];

    const canonicalUrl = canonicalizeUrl(absoluteUrl);
    const locations = locationNames(raw);
    const descriptionHtml = stringValue(raw.content) ?? "";
    const departments = departmentNames(raw);
    const yoe = extractYoe(`${title}\n${descriptionHtml}`);
    const hash = contentHash([title, locations.join("|"), descriptionHtml]);

    return [
      {
        source: "greenhouse",
        company: input.company,
        title,
        externalJobId: raw.id == null ? null : String(raw.id),
        requisitionId: stringValue(raw.requisition_id),
        canonicalUrl,
        applicationUrl: null,
        location: locations[0] ?? "",
        locations,
        descriptionHtml,
        postedAt: stringValue(raw.first_published),
        departments,
        raw,
        contentHash: hash,
        yoeMin: yoe.min,
        yoeMax: yoe.max,
        yoeStatus: yoe.status
      } satisfies NormalizedJob
    ];
  });
}

export async function fetchGreenhouseJobs(config: GreenhouseSourceConfig): Promise<NormalizedJob[]> {
  const boardToken =
    config.boardToken ?? (config.careersUrl ? tokenFromGreenhouseUrl(config.careersUrl) : null);
  if (!boardToken) {
    throw new Error(`Greenhouse source "${config.company}" is missing a board token`);
  }

  const response = await fetch(greenhouseApiUrl(boardToken), {
    headers: { accept: "application/json" }
  });
  if (!response.ok) {
    throw new Error(`Greenhouse fetch failed for ${config.company}: ${response.status}`);
  }

  const payload = (await response.json()) as GreenhousePayload;
  return normalizeGreenhouseJobs({ company: config.company, boardToken, payload });
}
```

- [ ] **Step 5: Run tests**

Run:

```powershell
pnpm test tests/greenhouse.test.ts
pnpm typecheck
```

Expected: PASS.

- [ ] **Step 6: Commit**

```powershell
git add autopilot-project/src/sources/greenhouse.ts autopilot-project/tests/greenhouse.test.ts autopilot-project/tests/fixtures/greenhouse-openai.json
git commit -m "feat: add greenhouse rich source"
```

---

### Task 4: SQLite Schema And Store

**Files:**
- Create: `autopilot-project/src/db/schema.ts`
- Create: `autopilot-project/src/db/store.ts`
- Test: `autopilot-project/tests/store.test.ts`

- [ ] **Step 1: Write failing store tests**

Create `autopilot-project/tests/store.test.ts`:

```ts
import Database from "better-sqlite3";
import { describe, expect, it } from "vitest";
import fixture from "./fixtures/greenhouse-openai.json" with { type: "json" };
import { normalizeGreenhouseJobs } from "../src/sources/greenhouse.js";
import { ScannerStore } from "../src/db/store.js";

function memoryStore(): ScannerStore {
  return new ScannerStore(new Database(":memory:"));
}

describe("ScannerStore", () => {
  it("classifies first seen jobs as new and repeated jobs as duplicate", () => {
    const store = memoryStore();
    const jobs = normalizeGreenhouseJobs({ company: "OpenAI", boardToken: "openai", payload: fixture });

    const first = store.upsertScannedJob(jobs[0]!);
    const second = store.upsertScannedJob(jobs[0]!);

    expect(first.classification).toBe("new");
    expect(second.classification).toBe("duplicate");
  });

  it("classifies matching identity with changed content hash as updated", () => {
    const store = memoryStore();
    const [job] = normalizeGreenhouseJobs({ company: "OpenAI", boardToken: "openai", payload: fixture });
    if (!job) throw new Error("fixture missing job");

    store.upsertScannedJob(job);
    const updated = store.upsertScannedJob({
      ...job,
      descriptionHtml: "<p>Changed description. 0-2 years experience.</p>",
      contentHash: "changed"
    });

    expect(updated.classification).toBe("updated");
  });

  it("blocks jobs that already have submitted applications", () => {
    const store = memoryStore();
    const [job] = normalizeGreenhouseJobs({ company: "OpenAI", boardToken: "openai", payload: fixture });
    if (!job) throw new Error("fixture missing job");

    const first = store.upsertScannedJob(job);
    store.recordApplication(first.jobId, "submitted");
    const next = store.upsertScannedJob(job);

    expect(next.classification).toBe("blocked_already_applied");
  });
});
```

- [ ] **Step 2: Run test to verify it fails**

Run:

```powershell
pnpm test tests/store.test.ts
```

Expected: FAIL because db modules do not exist.

- [ ] **Step 3: Implement schema**

Create `autopilot-project/src/db/schema.ts`:

```ts
import type Database from "better-sqlite3";

export function applySchema(db: Database.Database): void {
  db.exec(`
    PRAGMA foreign_keys = ON;

    CREATE TABLE IF NOT EXISTS scan_runs (
      id INTEGER PRIMARY KEY AUTOINCREMENT,
      source TEXT NOT NULL,
      query TEXT,
      started_at TEXT NOT NULL DEFAULT CURRENT_TIMESTAMP,
      finished_at TEXT,
      found_count INTEGER NOT NULL DEFAULT 0,
      new_count INTEGER NOT NULL DEFAULT 0,
      updated_count INTEGER NOT NULL DEFAULT 0,
      duplicate_count INTEGER NOT NULL DEFAULT 0,
      error_count INTEGER NOT NULL DEFAULT 0
    );

    CREATE TABLE IF NOT EXISTS jobs (
      id INTEGER PRIMARY KEY AUTOINCREMENT,
      source TEXT NOT NULL,
      company TEXT NOT NULL,
      title TEXT NOT NULL,
      external_job_id TEXT,
      requisition_id TEXT,
      canonical_url TEXT NOT NULL,
      application_url TEXT,
      location TEXT NOT NULL DEFAULT '',
      posted_at TEXT,
      first_seen_at TEXT NOT NULL DEFAULT CURRENT_TIMESTAMP,
      last_seen_at TEXT NOT NULL DEFAULT CURRENT_TIMESTAMP,
      inactive_at TEXT,
      status TEXT NOT NULL DEFAULT 'active',
      content_hash TEXT NOT NULL,
      yoe_min INTEGER,
      yoe_max INTEGER,
      yoe_status TEXT NOT NULL,
      fit_score REAL
    );

    CREATE TABLE IF NOT EXISTS job_identity_keys (
      id INTEGER PRIMARY KEY AUTOINCREMENT,
      job_id INTEGER NOT NULL REFERENCES jobs(id) ON DELETE CASCADE,
      key_type TEXT NOT NULL,
      key_value TEXT NOT NULL,
      created_at TEXT NOT NULL DEFAULT CURRENT_TIMESTAMP,
      UNIQUE(key_type, key_value)
    );

    CREATE TABLE IF NOT EXISTS job_snapshots (
      id INTEGER PRIMARY KEY AUTOINCREMENT,
      job_id INTEGER NOT NULL REFERENCES jobs(id) ON DELETE CASCADE,
      scan_run_id INTEGER REFERENCES scan_runs(id) ON DELETE SET NULL,
      title TEXT NOT NULL,
      location TEXT NOT NULL DEFAULT '',
      description TEXT NOT NULL DEFAULT '',
      salary TEXT,
      content_hash TEXT NOT NULL,
      raw_source_json TEXT NOT NULL,
      seen_at TEXT NOT NULL DEFAULT CURRENT_TIMESTAMP
    );

    CREATE TABLE IF NOT EXISTS applications (
      id INTEGER PRIMARY KEY AUTOINCREMENT,
      job_id INTEGER NOT NULL REFERENCES jobs(id) ON DELETE CASCADE,
      status TEXT NOT NULL,
      prepared_at TEXT,
      submitted_at TEXT,
      submitted_url TEXT,
      override_reason TEXT,
      notes TEXT
    );

    CREATE TABLE IF NOT EXISTS application_events (
      id INTEGER PRIMARY KEY AUTOINCREMENT,
      application_id INTEGER NOT NULL REFERENCES applications(id) ON DELETE CASCADE,
      event_type TEXT NOT NULL,
      event_payload TEXT NOT NULL DEFAULT '{}',
      created_at TEXT NOT NULL DEFAULT CURRENT_TIMESTAMP
    );
  `);
}
```

- [ ] **Step 4: Implement store**

Create `autopilot-project/src/db/store.ts`:

```ts
import type Database from "better-sqlite3";
import { applySchema } from "./schema.js";
import type { IdentityKey, NormalizedJob, ScanClassification } from "../core/types.js";

type ExistingJobRow = {
  id: number;
  content_hash: string;
  status: string;
};

const BLOCKING_APPLICATION_STATUSES = new Set([
  "prepared",
  "autofilled",
  "needs_review",
  "approved_to_submit",
  "submitted"
]);

export type UpsertResult = {
  jobId: number;
  classification: ScanClassification;
};

export class ScannerStore {
  constructor(private readonly db: Database.Database) {
    applySchema(db);
  }

  identityKeysFor(job: NormalizedJob): IdentityKey[] {
    const keys: IdentityKey[] = [];
    if (job.externalJobId) {
      keys.push({ keyType: "source_external_id", keyValue: `${job.source}:${job.externalJobId}` });
    }
    if (job.requisitionId) {
      keys.push({ keyType: "source_requisition_id", keyValue: `${job.source}:${job.requisitionId}` });
    }
    keys.push({ keyType: "canonical_url", keyValue: job.canonicalUrl });
    if (job.applicationUrl) {
      keys.push({ keyType: "application_url", keyValue: job.applicationUrl });
    }
    keys.push({
      keyType: "fallback_fingerprint",
      keyValue: `${job.source}:${job.company.toLowerCase()}:${job.title.toLowerCase()}:${job.location.toLowerCase()}`
    });
    return keys;
  }

  upsertScannedJob(job: NormalizedJob, scanRunId: number | null = null): UpsertResult {
    const existing = this.findByIdentity(job);
    if (existing && this.hasBlockingApplication(existing.id)) {
      this.touchJob(existing.id);
      return { jobId: existing.id, classification: "blocked_already_applied" };
    }

    if (!existing) {
      const jobId = this.insertJob(job);
      this.insertIdentityKeys(jobId, job);
      this.insertSnapshot(jobId, job, scanRunId);
      return { jobId, classification: "new" };
    }

    this.touchJob(existing.id);
    if (existing.content_hash !== job.contentHash) {
      this.updateJob(existing.id, job);
      this.insertSnapshot(existing.id, job, scanRunId);
      return { jobId: existing.id, classification: "updated" };
    }

    return { jobId: existing.id, classification: "duplicate" };
  }

  recordApplication(jobId: number, status: string): number {
    const now = new Date().toISOString();
    const result = this.db
      .prepare(
        `INSERT INTO applications (job_id, status, prepared_at, submitted_at)
         VALUES (@jobId, @status, @preparedAt, @submittedAt)`
      )
      .run({
        jobId,
        status,
        preparedAt: status === "prepared" ? now : null,
        submittedAt: status === "submitted" ? now : null
      });
    return Number(result.lastInsertRowid);
  }

  private findByIdentity(job: NormalizedJob): ExistingJobRow | null {
    const keys = this.identityKeysFor(job);
    const stmt = this.db.prepare(`
      SELECT jobs.id, jobs.content_hash, jobs.status
      FROM job_identity_keys
      JOIN jobs ON jobs.id = job_identity_keys.job_id
      WHERE job_identity_keys.key_type = ? AND job_identity_keys.key_value = ?
      LIMIT 1
    `);
    for (const key of keys) {
      const row = stmt.get(key.keyType, key.keyValue) as ExistingJobRow | undefined;
      if (row) return row;
    }
    return null;
  }

  private hasBlockingApplication(jobId: number): boolean {
    const rows = this.db
      .prepare(`SELECT status FROM applications WHERE job_id = ?`)
      .all(jobId) as Array<{ status: string }>;
    return rows.some((row) => BLOCKING_APPLICATION_STATUSES.has(row.status));
  }

  private insertJob(job: NormalizedJob): number {
    const result = this.db
      .prepare(
        `INSERT INTO jobs (
          source, company, title, external_job_id, requisition_id, canonical_url,
          application_url, location, posted_at, content_hash, yoe_min, yoe_max, yoe_status
        ) VALUES (
          @source, @company, @title, @externalJobId, @requisitionId, @canonicalUrl,
          @applicationUrl, @location, @postedAt, @contentHash, @yoeMin, @yoeMax, @yoeStatus
        )`
      )
      .run(job);
    return Number(result.lastInsertRowid);
  }

  private updateJob(jobId: number, job: NormalizedJob): void {
    this.db
      .prepare(
        `UPDATE jobs
         SET title = @title,
             location = @location,
             posted_at = @postedAt,
             content_hash = @contentHash,
             yoe_min = @yoeMin,
             yoe_max = @yoeMax,
             yoe_status = @yoeStatus,
             last_seen_at = CURRENT_TIMESTAMP
         WHERE id = @jobId`
      )
      .run({ ...job, jobId });
  }

  private touchJob(jobId: number): void {
    this.db.prepare(`UPDATE jobs SET last_seen_at = CURRENT_TIMESTAMP WHERE id = ?`).run(jobId);
  }

  private insertIdentityKeys(jobId: number, job: NormalizedJob): void {
    const stmt = this.db.prepare(
      `INSERT OR IGNORE INTO job_identity_keys (job_id, key_type, key_value)
       VALUES (?, ?, ?)`
    );
    for (const key of this.identityKeysFor(job)) {
      stmt.run(jobId, key.keyType, key.keyValue);
    }
  }

  private insertSnapshot(jobId: number, job: NormalizedJob, scanRunId: number | null): void {
    this.db
      .prepare(
        `INSERT INTO job_snapshots (
          job_id, scan_run_id, title, location, description, salary, content_hash, raw_source_json
        ) VALUES (?, ?, ?, ?, ?, ?, ?, ?)`
      )
      .run(
        jobId,
        scanRunId,
        job.title,
        job.location,
        job.descriptionHtml,
        null,
        job.contentHash,
        JSON.stringify(job.raw)
      );
  }
}
```

- [ ] **Step 5: Run store tests**

Run:

```powershell
pnpm test tests/store.test.ts
pnpm typecheck
```

Expected: PASS.

- [ ] **Step 6: Commit**

```powershell
git add autopilot-project/src/db autopilot-project/tests/store.test.ts
git commit -m "feat: add sqlite scanner store"
```

---

### Task 5: Source Config Loader

**Files:**
- Create: `autopilot-project/config/sources.example.yml`
- Create: `autopilot-project/src/config/loadSources.ts`
- Test: `autopilot-project/tests/config.test.ts`

- [ ] **Step 1: Add example config**

Create `autopilot-project/config/sources.example.yml`:

```yaml
sources:
  - kind: greenhouse
    company: OpenAI
    boardToken: openai
    enabled: true

filters:
  title:
    include:
      - software engineer
      - frontend engineer
      - backend engineer
      - full stack engineer
    exclude:
      - senior
      - staff
      - principal
  location:
    include:
      - United States
      - USA
      - San Francisco
      - New York
      - Remote
```

- [ ] **Step 2: Write failing config tests**

Create `autopilot-project/tests/config.test.ts`:

```ts
import { mkdtempSync, writeFileSync } from "node:fs";
import { tmpdir } from "node:os";
import { join } from "node:path";
import { describe, expect, it } from "vitest";
import { loadSourcesConfig } from "../src/config/loadSources.js";

describe("loadSourcesConfig", () => {
  it("loads enabled Greenhouse sources", () => {
    const dir = mkdtempSync(join(tmpdir(), "autopilot-config-"));
    const file = join(dir, "sources.yml");
    writeFileSync(
      file,
      `
sources:
  - kind: greenhouse
    company: OpenAI
    boardToken: openai
    enabled: true
  - kind: greenhouse
    company: DisabledCo
    boardToken: disabled
    enabled: false
`
    );

    const config = loadSourcesConfig(file);
    expect(config.sources).toEqual([{ kind: "greenhouse", company: "OpenAI", boardToken: "openai" }]);
  });
});
```

- [ ] **Step 3: Run test to verify it fails**

Run:

```powershell
pnpm test tests/config.test.ts
```

Expected: FAIL because loader does not exist.

- [ ] **Step 4: Implement config loader**

Create `autopilot-project/src/config/loadSources.ts`:

```ts
import { readFileSync } from "node:fs";
import yaml from "js-yaml";
import type { GreenhouseSourceConfig } from "../sources/greenhouse.js";

export type SourcesConfig = {
  sources: Array<GreenhouseSourceConfig & { kind: "greenhouse" }>;
};

type RawSource = {
  kind?: unknown;
  company?: unknown;
  boardToken?: unknown;
  careersUrl?: unknown;
  enabled?: unknown;
};

export function loadSourcesConfig(path: string): SourcesConfig {
  const raw = yaml.load(readFileSync(path, "utf8")) as { sources?: RawSource[] } | null;
  const sources = Array.isArray(raw?.sources) ? raw.sources : [];

  return {
    sources: sources.flatMap((source) => {
      if (source.enabled === false) return [];
      if (source.kind !== "greenhouse") return [];
      if (typeof source.company !== "string" || !source.company.trim()) return [];
      const boardToken = typeof source.boardToken === "string" ? source.boardToken : undefined;
      const careersUrl = typeof source.careersUrl === "string" ? source.careersUrl : undefined;
      return [{ kind: "greenhouse" as const, company: source.company, boardToken, careersUrl }];
    })
  };
}
```

- [ ] **Step 5: Run tests**

Run:

```powershell
pnpm test tests/config.test.ts
pnpm typecheck
```

Expected: PASS.

- [ ] **Step 6: Commit**

```powershell
git add autopilot-project/config/sources.example.yml autopilot-project/src/config/loadSources.ts autopilot-project/tests/config.test.ts
git commit -m "feat: add source config loader"
```

---

### Task 6: Scan Orchestrator

**Files:**
- Create: `autopilot-project/src/scan/runScan.ts`
- Test: `autopilot-project/tests/runScan.test.ts`

- [ ] **Step 1: Write failing scan orchestration test**

Create `autopilot-project/tests/runScan.test.ts`:

```ts
import Database from "better-sqlite3";
import { describe, expect, it } from "vitest";
import fixture from "./fixtures/greenhouse-openai.json" with { type: "json" };
import { ScannerStore } from "../src/db/store.js";
import { runScanWithJobs } from "../src/scan/runScan.js";
import { normalizeGreenhouseJobs } from "../src/sources/greenhouse.js";

describe("runScanWithJobs", () => {
  it("summarizes new, duplicate, and filtered over-3 YOE jobs", () => {
    const store = new ScannerStore(new Database(":memory:"));
    const jobs = normalizeGreenhouseJobs({ company: "OpenAI", boardToken: "openai", payload: fixture });

    const first = runScanWithJobs(store, jobs);
    const second = runScanWithJobs(store, jobs);

    expect(first).toEqual({
      found: 2,
      added: 1,
      updated: 0,
      duplicates: 0,
      blockedAlreadyApplied: 0,
      errors: 0
    });
    expect(second).toEqual({
      found: 2,
      added: 0,
      updated: 0,
      duplicates: 1,
      blockedAlreadyApplied: 0,
      errors: 0
    });
  });
});
```

- [ ] **Step 2: Run test to verify it fails**

Run:

```powershell
pnpm test tests/runScan.test.ts
```

Expected: FAIL because `runScan.ts` does not exist.

- [ ] **Step 3: Implement scan orchestrator**

Create `autopilot-project/src/scan/runScan.ts`:

```ts
import type { ScannerStore } from "../db/store.js";
import type { NormalizedJob, ScanSummary } from "../core/types.js";
import { fetchGreenhouseJobs, type GreenhouseSourceConfig } from "../sources/greenhouse.js";

function emptySummary(found = 0): ScanSummary {
  return {
    found,
    added: 0,
    updated: 0,
    duplicates: 0,
    blockedAlreadyApplied: 0,
    errors: 0
  };
}

export function shouldKeepJob(job: NormalizedJob): boolean {
  return job.yoeStatus !== "over_3";
}

export function runScanWithJobs(store: ScannerStore, jobs: NormalizedJob[]): ScanSummary {
  const summary = emptySummary(jobs.length);

  for (const job of jobs) {
    if (!shouldKeepJob(job)) continue;
    const result = store.upsertScannedJob(job);
    if (result.classification === "new" || result.classification === "reopened" || result.classification === "newly_relevant") {
      summary.added++;
    } else if (result.classification === "updated") {
      summary.updated++;
    } else if (result.classification === "duplicate") {
      summary.duplicates++;
    } else if (result.classification === "blocked_already_applied") {
      summary.blockedAlreadyApplied++;
    }
  }

  return summary;
}

export async function runGreenhouseScan(
  store: ScannerStore,
  sources: GreenhouseSourceConfig[]
): Promise<ScanSummary> {
  const summary = emptySummary();
  for (const source of sources) {
    try {
      const jobs = await fetchGreenhouseJobs(source);
      const sourceSummary = runScanWithJobs(store, jobs);
      summary.found += sourceSummary.found;
      summary.added += sourceSummary.added;
      summary.updated += sourceSummary.updated;
      summary.duplicates += sourceSummary.duplicates;
      summary.blockedAlreadyApplied += sourceSummary.blockedAlreadyApplied;
    } catch {
      summary.errors++;
    }
  }
  return summary;
}
```

- [ ] **Step 4: Run tests**

Run:

```powershell
pnpm test tests/runScan.test.ts
pnpm typecheck
```

Expected: PASS.

- [ ] **Step 5: Commit**

```powershell
git add autopilot-project/src/scan/runScan.ts autopilot-project/tests/runScan.test.ts
git commit -m "feat: add scan orchestration"
```

---

### Task 7: Career-Ops Pipeline Export

**Files:**
- Create: `autopilot-project/src/export/careerOpsPipeline.ts`
- Test: `autopilot-project/tests/careerOpsPipeline.test.ts`

- [ ] **Step 1: Write failing export test**

Create `autopilot-project/tests/careerOpsPipeline.test.ts`:

```ts
import { mkdtempSync, readFileSync } from "node:fs";
import { tmpdir } from "node:os";
import { join } from "node:path";
import { describe, expect, it } from "vitest";
import fixture from "./fixtures/greenhouse-openai.json" with { type: "json" };
import { writeCareerOpsPipeline } from "../src/export/careerOpsPipeline.js";
import { normalizeGreenhouseJobs } from "../src/sources/greenhouse.js";

describe("writeCareerOpsPipeline", () => {
  it("writes checkbox lines compatible with career-ops pipeline", () => {
    const dir = mkdtempSync(join(tmpdir(), "autopilot-pipeline-"));
    const path = join(dir, "pipeline.md");
    const jobs = normalizeGreenhouseJobs({ company: "OpenAI", boardToken: "openai", payload: fixture });

    writeCareerOpsPipeline(path, [jobs[0]!]);
    const content = readFileSync(path, "utf8");

    expect(content).toContain("Paste job URLs below");
    expect(content).toContain("- [ ] https://job-boards.greenhouse.io/openai/jobs/101 | OpenAI | Software Engineer, Early Career");
  });
});
```

- [ ] **Step 2: Run test to verify it fails**

Run:

```powershell
pnpm test tests/careerOpsPipeline.test.ts
```

Expected: FAIL because export module does not exist.

- [ ] **Step 3: Implement export writer**

Create `autopilot-project/src/export/careerOpsPipeline.ts`:

```ts
import { mkdirSync, readFileSync, writeFileSync } from "node:fs";
import { dirname } from "node:path";
import type { NormalizedJob } from "../core/types.js";

const HEADER = `# Career-Ops Pipeline

Paste job URLs below as \`- [ ] {url}\` then run career-ops pipeline mode.

## Pending

`;

function lineFor(job: NormalizedJob): string {
  return `- [ ] ${job.canonicalUrl} | ${job.company} | ${job.title}`;
}

export function writeCareerOpsPipeline(path: string, jobs: NormalizedJob[]): void {
  mkdirSync(dirname(path), { recursive: true });
  const existing = safeRead(path);
  const seen = new Set(existing.split(/\r?\n/).filter((line) => line.startsWith("- [ ] ")));
  const additions = jobs.map(lineFor).filter((line) => !seen.has(line));
  const base = existing.trim() ? existing.trimEnd() + "\n" : HEADER;
  writeFileSync(path, `${base}${additions.map((line) => `${line}\n`).join("")}`, "utf8");
}

function safeRead(path: string): string {
  try {
    return readFileSync(path, "utf8");
  } catch {
    return "";
  }
}
```

- [ ] **Step 4: Run tests**

Run:

```powershell
pnpm test tests/careerOpsPipeline.test.ts
pnpm typecheck
```

Expected: PASS.

- [ ] **Step 5: Commit**

```powershell
git add autopilot-project/src/export/careerOpsPipeline.ts autopilot-project/tests/careerOpsPipeline.test.ts
git commit -m "feat: export career-ops pipeline"
```

---

### Task 8: CLI Command And Documentation

**Files:**
- Create: `autopilot-project/src/cli.ts`
- Modify: `autopilot-project/docs/high-level-architecture.md`
- Test: `autopilot-project/tests/cli.test.ts`

- [ ] **Step 1: Write failing CLI argument test**

Create `autopilot-project/tests/cli.test.ts`:

```ts
import { describe, expect, it } from "vitest";
import { parseArgs } from "../src/cli.js";

describe("parseArgs", () => {
  it("parses scan arguments", () => {
    expect(
      parseArgs([
        "scan",
        "--config",
        "config/sources.example.yml",
        "--db",
        ".data/autopilot.sqlite",
        "--career-ops-pipeline",
        "data/pipeline.md"
      ])
    ).toEqual({
      command: "scan",
      configPath: "config/sources.example.yml",
      dbPath: ".data/autopilot.sqlite",
      careerOpsPipelinePath: "data/pipeline.md"
    });
  });
});
```

- [ ] **Step 2: Run test to verify it fails**

Run:

```powershell
pnpm test tests/cli.test.ts
```

Expected: FAIL because CLI does not exist.

- [ ] **Step 3: Implement CLI**

Create `autopilot-project/src/cli.ts`:

```ts
import Database from "better-sqlite3";
import { mkdirSync } from "node:fs";
import { dirname } from "node:path";
import { loadSourcesConfig } from "./config/loadSources.js";
import { ScannerStore } from "./db/store.js";
import { writeCareerOpsPipeline } from "./export/careerOpsPipeline.js";
import { runGreenhouseScan } from "./scan/runScan.js";
import { fetchGreenhouseJobs } from "./sources/greenhouse.js";

export type CliArgs = {
  command: "scan";
  configPath: string;
  dbPath: string;
  careerOpsPipelinePath: string | null;
};

export function parseArgs(args: string[]): CliArgs {
  const [command, ...rest] = args;
  if (command !== "scan") {
    throw new Error("Usage: pnpm scan -- --config <path> --db <path> [--career-ops-pipeline <path>]");
  }

  const valueAfter = (flag: string): string | null => {
    const index = rest.indexOf(flag);
    return index >= 0 ? rest[index + 1] ?? null : null;
  };

  const configPath = valueAfter("--config") ?? "config/sources.example.yml";
  const dbPath = valueAfter("--db") ?? ".data/autopilot.sqlite";
  const careerOpsPipelinePath = valueAfter("--career-ops-pipeline");
  return { command, configPath, dbPath, careerOpsPipelinePath };
}

async function main(): Promise<void> {
  const args = parseArgs(process.argv.slice(2));
  mkdirSync(dirname(args.dbPath), { recursive: true });
  const db = new Database(args.dbPath);
  const store = new ScannerStore(db);
  const config = loadSourcesConfig(args.configPath);

  const summary = await runGreenhouseScan(store, config.sources);

  if (args.careerOpsPipelinePath) {
    const allJobs = (
      await Promise.all(config.sources.map((source) => fetchGreenhouseJobs(source)))
    ).flat();
    writeCareerOpsPipeline(
      args.careerOpsPipelinePath,
      allJobs.filter((job) => job.yoeStatus !== "over_3")
    );
  }

  console.log(JSON.stringify(summary, null, 2));
}

if (import.meta.url === `file://${process.argv[1]}`) {
  main().catch((error: unknown) => {
    console.error(error instanceof Error ? error.message : String(error));
    process.exitCode = 1;
  });
}
```

- [ ] **Step 4: Run CLI tests**

Run:

```powershell
pnpm test tests/cli.test.ts
pnpm typecheck
```

Expected: PASS.

- [ ] **Step 5: Add architecture note**

Append to `autopilot-project/docs/high-level-architecture.md`:

```md

## Phase 1 Implementation Note

The first implementation is a wrapper scanner under `autopilot-project/src`.
It owns job identity, SQLite state, and source adapters. `career-ops` remains a
compatible downstream workflow through `pipeline.md` export rather than the owner
of the scanner.
```

- [ ] **Step 6: Full verification**

Run:

```powershell
pnpm test
pnpm typecheck
```

Expected: all tests pass and TypeScript reports no errors.

- [ ] **Step 7: Commit**

```powershell
git add autopilot-project/src/cli.ts autopilot-project/tests/cli.test.ts autopilot-project/docs/high-level-architecture.md
git commit -m "feat: add scanner cli"
```

---

## Final Verification

- [ ] **Step 1: Run the complete test suite**

```powershell
cd "C:\Users\woshi\OneDrive\Documents\Semi Auto Apply\autopilot-project"
pnpm test
pnpm typecheck
```

Expected: all tests pass.

- [ ] **Step 2: Run a real Greenhouse scan**

```powershell
pnpm scan -- --config config/sources.example.yml --db .data/autopilot.sqlite --career-ops-pipeline data/pipeline.md
```

Expected output shape:

```json
{
  "found": 1,
  "added": 1,
  "updated": 0,
  "duplicates": 0,
  "blockedAlreadyApplied": 0,
  "errors": 0
}
```

The exact counts depend on live Greenhouse data.

- [ ] **Step 3: Re-run scan**

```powershell
pnpm scan -- --config config/sources.example.yml --db .data/autopilot.sqlite --career-ops-pipeline data/pipeline.md
```

Expected: most previously seen jobs become `duplicates`.

- [ ] **Step 4: Commit final verification note if docs changed**

```powershell
git status --short
```

Expected: clean working tree after all task commits.

---

## Self-Review

Spec coverage:

- Greenhouse rich source is covered by Task 3.
- SQLite identity and dedupe are covered by Task 4.
- New/updated/duplicate/already-applied classification is covered by Tasks 4 and 6.
- `career-ops` pipeline compatibility is covered by Task 7.
- Wrapper-first, no direct `career-ops` patching is covered by the file structure and Task 8 architecture note.
- YOE filtering with `unknown` kept is covered by Tasks 2 and 6.

Known intentional deferrals:

- TikTok API source is the next plan after Greenhouse identity and dedupe are working.
- UI is deferred until the scanner can produce useful SQLite data.
- Browser apply assistant is deferred until job discovery and dedupe are stable.
