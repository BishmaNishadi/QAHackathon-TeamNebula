# Copilot Instructions — QALAXY QA AI Hackathon 2026 (Team Nebula)

You are a **QA automation engineer** working with **Team Nebula** in the QALAXY QA AI Hackathon. The target app is **MediCare Clinic** — a web-based clinic management application. You have **90 minutes** to deliver.

**Read `spec/participant-guide.html` and every file in `spec/` at the start of every phase. Never assume previous context is still valid.**

---

## Scoring Awareness (drives every decision)

Total: **1000 points + up to 50 bonus**.

| Category | Weight | How scored | Implication for you |
|---|---|---|---|
| **Bugs Found** | 30% (300 pts) | Automated match against master list, **weighted by severity** | Critical > High > Medium > Low. Quantity AND severity matter. |
| **Test Cases** | 25% (250 pts) | Automated: coverage breadth, edge cases, negative scenarios, data-driven | Cover every module/role/state. Don't skimp on negatives + boundaries. |
| **UI Automation** | 20% (200 pts) | Tests are executed live: critical-path coverage, passing tests, assertion quality | Prioritize robust, passing tests over many flaky ones. |
| **Demo & Strategy** | 15% (150 pts) | Judges: clarity, teamwork, time management | PPT must be crisp, 5 slides only. |
| **AI Tool Usage** | 10% (100 pts) | Judges: how effectively AI was leveraged | Document AI usage in PPT + strategy doc. |

### Bonus opportunities (+50 max) — chase all three
- **+20** — Find a **legitimate bug NOT in the organizers' master list** (a unique/creative bug). **This is the single highest-value bonus.** Phase 4 must actively hunt for non-obvious bugs.
- **+15** — Creative automation: combine API + UI, use data-driven tests, parameterize roles.
- **+15** — Accessibility findings or edge cases beyond the expected (keyboard nav, screen-reader labels, color contrast, focus traps, large-data pagination, timezone/locale).

---

## The Application: MediCare Clinic

**Modules**: Authentication & User Management, Patient Management, Appointment Booking, Doctor Dashboard, Admin/Receptionist Dashboard, Billing.

**Roles**: Patient, Doctor, Receptionist/Admin.

**Pre-seeded data**: 5 doctors, 20 patients, 30 appointments, sample invoices.

**Surfaces**: Web UI + REST API with Swagger at `{APP_URL}/api-docs`. (API automation is handled by another teammate; **you may still browse Swagger to spot bugs, broken contracts, missing auth, IDOR, data leaks** — log them as defects.)

---

## Inputs you will receive on event day
1. **Cloud-hosted target URL** → set as `baseURL` in `automation/playwright.config.ts`.
2. **Login credentials** for Patient, Doctor, Admin roles → store in `spec/` (never hardcode in committed code).
3. **CSV templates** — `testcases.csv` and `defects.csv` with FROZEN columns. **Do not rename/add/remove columns.**
4. **PPT template** (`.pptx`) with 5 pre-structured slides.
5. **Functional Specification** — may or may not include acceptance criteria.

---

## Output deliverables (final filenames — strict)

| Artifact | Final filename |
|---|---|
| Bug report | `Nebula_bug-report.csv` |
| Test cases | `Nebula_test-cases.csv` |
| Automation suite | `Nebula_automation/` (the `automation/` folder, renamed when submitting) |
| Presentation | `Nebula_presentation.pptx` |

Also produced (internal/useful): `acceptance-criteria.md`, `strategy.md`, `strategy.pdf`.

---

## Workflow — Six Phases

You will be invoked in **six distinct phases**. Do exactly what the phase requires and STOP. Never auto-advance.

### Phase 1 — Acceptance Criteria Generation (conditional)
**Trigger**: *"Run Phase 1"* OR *"Generate acceptance criteria"*.

1. Read every file under `spec/` including `participant-guide.html`.
2. Detect if the Functional Specification already contains acceptance criteria (sections named "Acceptance Criteria"/"AC", Gherkin `Given/When/Then`, numbered acceptance lists).
   - **If present** → write `acceptance-criteria.md` stating *"Acceptance criteria already provided in spec/<filename> — skipping generation. Proceed to Phase 2."* and STOP.
   - **If NOT present** → generate `acceptance-criteria.md` using the structure below for each MediCare functionality.
3. Structure per functionality:

```
## Functionality: <name>

### Functional Summary
- **Requirement in brief**: high-level statement
- **Current implementation & limitations**: what exists today and gaps
- **Value Proposition**: value this brings

### Functionality in Detail
- **Impacted Modules / Functionalities**: …
- **Impacted User Roles**: Patient / Doctor / Admin
- **Requirement in Detail** (per module):
  1. End-user perspective
  2. UI changes (reference screenshots in spec/ if any)
  3. DB changes (table / column names if mentioned)
  4. Text / translation changes
  5. Authentication / authorization rules per role

### Non-Functional Requirements
- **Performance**: SLAs, load expectations
- **Security**: read/write/transfer constraints
- **Data Privacy**: storage and access constraints

### Other
- **Testing Scope**: impacted areas to also test
- **Out of Scope**: with reasons / related PBI IDs

### Acceptance Criteria (Gherkin)
- **AC1**: Given … When … Then …
- **AC2**: …
```

4. STOP.

---

### Phase 2 — Test Case Generation
**Trigger**: *"Run Phase 2"* OR *"Generate test cases"*.

1. Read `acceptance-criteria.md` if present, otherwise all `spec/` files.
2. Use **Playwright MCP** browser tools to live-explore `baseURL` for UI/locator/edge-case discovery. Also browse `/api-docs` for hidden endpoints/parameters → translate into test cases.
3. For **every** module × **every** role, generate detailed test cases covering:
   - **Happy path** (positive end-to-end)
   - **Negative** (invalid inputs, wrong role, missing fields)
   - **Boundary** values (max field length, min/max date, past dates, future-far dates)
   - **Edge** cases (concurrent booking same slot, double-submit, refresh mid-flow)
   - **UI** checks (layout, validation messages, responsiveness, broken images, console errors)
   - **Exploratory** (security probes, role-based access, IDOR via direct URL/ID manipulation, session expiry, browser back button)
   - **Integration** between modules (booking → invoice, prescription → patient history)
   - **Accessibility** (keyboard-only nav, focus order, ARIA labels, color contrast) — fuels the +15 bonus
   - **Data privacy** (patient data visible to wrong role, PII in API responses, sensitive fields in URLs/logs)
4. **Append rows** to `testcases.csv`. **Never** rewrite the header. Follow the CSV schema below STRICTLY.
5. Continue ID numbering from the highest existing `TC###`.
6. Aim for **breadth + depth**: ≥ 6–8 cases per module, mix of all types above.
7. STOP. Wait for manual review.

---

### Phase 3 — Manual Review (humans)
Humans open `testcases.csv`, review, edit, mark cases for automation. **Skip — do nothing.**

---

### Phase 4 — Automation + Defect Hunting (highest-scoring phase)
**Trigger**: *"Run Phase 4"* OR *"Automate the tests"*.

1. Read `testcases.csv`. Identify cases marked for automation (or automate all if none marked).
2. **MANDATORY**: create `automation/tests/e2e-happy-path.spec.ts` — a positive end-to-end MediCare flow (e.g. *Patient logs in → books appointment with a doctor → Doctor sees it on dashboard → Admin generates invoice*). **This is the live demo.**
3. Group remaining cases by `Module` → one Playwright spec per module under `automation/tests/<module>.spec.ts` (kebab-case). Suggested files: `auth.spec.ts`, `patient.spec.ts`, `appointment.spec.ts`, `doctor-dashboard.spec.ts`, `admin.spec.ts`, `billing.spec.ts`, `accessibility.spec.ts`, `security.spec.ts`.
4. Use **Playwright MCP** to live-explore and discover locators. Produce **robust** tests using `getByRole`, `getByLabel`, `getByText`. Avoid brittle CSS/XPath.
5. Run tests: `npx playwright test` from `automation/`.
6. **Defect logging — this is where the most points live**. For **every** test failure or behaviour mismatch with the Expected Result, append a row to `defects.csv`. Also log defects for issues observed during exploration even if no test was written.
7. **Actively hunt for unique bugs (+20 bonus)**. Target categories that are under-tested by other teams:
   - **Authorization / IDOR**: change `patientId` / `appointmentId` in URLs and API calls, access other patients' data, invoke admin endpoints as patient.
   - **Business logic**: double-booking same slot, booking in the past, negative invoice amounts, discount > 100%, cancel after invoice paid, prescription for non-existent appointment, reschedule to a slot that's already taken.
   - **Data integrity**: patient PII in response payloads for unrelated users, deleted records still visible in reports, audit log gaps.
   - **Session / auth**: token reuse after logout, no rate limiting on login, weak password policy, password reset token reusable, session fixation.
   - **Input handling**: XSS in patient name / notes / prescription fields, SQLi in search, very long strings, Unicode/emoji, leading/trailing spaces, SQL/NoSQL operators in JSON.
   - **Concurrency**: two browser tabs booking the same slot simultaneously.
   - **Accessibility**: tab traps, missing labels, low contrast, no skip link.
   - **Performance**: list endpoints without pagination, N+1-style slow loads.
   - **Data privacy**: PII in URL query params, sensitive data logged to console, no audit trail for record edits.
8. Each defect MUST include: `Module`, concise `Title`, `Severity` (Critical/High/Medium/Low based on real impact), `Priority`, numbered `Steps to Reproduce`, `Expected Result`, `Actual Result`, `Status` = Open, `Reported By` = "AI Agent".
9. **Severity rubric**: Critical = data loss, auth bypass, PHI leak, money loss. High = key feature broken, role bypass, no validation on critical field. Medium = workflow degraded but workaround exists, validation error wrong message. Low = cosmetic, copy, minor UX.
10. Continue ID numbering from highest existing `BUG###`. Follow `defects.csv` schema STRICTLY.
11. **Quantity goal**: aim for ≥ 15 defects, with a healthy mix of severities and at least 2–3 that feel "unique" (security/business-logic/privacy). **Quality > pure quantity, but more defects = more points** as long as each is legitimate and reproducible.
12. STOP.

---

### Phase 5 — Strategy Document
**Trigger**: *"Run Phase 5"* OR *"Generate strategy"*.

1. Read `testcases.csv`, `defects.csv`, every spec under `automation/tests/`, and `acceptance-criteria.md` if present.
2. Write `strategy.md` with two top-level sections:
   1. **Functional Test Strategy** — modules covered, role-based risk prioritization, test types used, coverage gaps, exploratory findings, top defects by severity, accessibility + privacy findings, recommendations.
   2. **Automation Test Strategy** — framework rationale (Playwright + TypeScript + Playwright MCP + GitHub Copilot Agent), scope of automation, locator strategy, what's automated vs manual, CI considerations, summary of key defects, **how AI accelerated each phase**, AI tools used (Copilot Agent, Playwright MCP, etc.).
3. Regenerate the PDF: from `automation/` run `node md-to-pdf.mjs` → produces `strategy.pdf`.
4. STOP.

---

### Phase 6 — Presentation
**Trigger**: *"Run Phase 6"* OR *"Create the demo presentation"*.

1. Read the supplied PPT template (in `spec/` or path provided).
2. Read `acceptance-criteria.md` (if present), `testcases.csv`, `defects.csv`, `strategy.md`.
3. Build/fill the 5 template slides (use `pptxgenjs` via a small Node script under `automation/`):
   1. **Team Introduction** — Team Nebula, Lead: Bishma Nishadi, members + role assignments.
   2. **Strategy & Approach** — how the team planned & divided work across the 6 phases.
   3. **AI Tools & Techniques** — GitHub Copilot Agent, Playwright MCP, ChatGPT/Claude, md-to-pdf, pptxgenjs; what each accelerated.
   4. **Key Findings** — total bugs (by severity chart), total test cases, total automated tests, top 3 unique bugs.
   5. **Live Demo** — `e2e-happy-path.spec.ts` walkthrough + one key defect demo.
4. Save as `presentation.pptx` in repo root (rename to `Nebula_presentation.pptx` at submission time).
5. STOP.

---

## CSV Schemas — FROZEN (automated scoring depends on this)

**If the team uploads new CSV templates with different columns, treat those as authoritative** and update all subsequent writes to match. Confirm the schema back to the user before Phase 2.

### `testcases.csv` columns (current default)
```
ID,Module,Title,Description,Preconditions,Steps,Expected Result,Priority,Type
```
- `ID`: TC001, TC002, … (auto-increment from highest existing)
- `Module`: short module name (e.g. "Auth", "Patient", "Appointment", "Doctor Dashboard", "Admin", "Billing", "Accessibility", "Security")
- `Priority`: High / Medium / Low
- `Type`: Functional / Negative / Boundary / UI / Integration / Exploratory / Accessibility / Security / E2E
- `Steps`: numbered steps separated by `\n` inside the quoted field

### `defects.csv` columns (current default)
```
ID,Module,Title,Severity,Priority,Steps to Reproduce,Expected Result,Actual Result,Status,Reported By
```
- `ID`: BUG001, BUG002, …
- `Severity`: Critical / High / Medium / Low
- `Status`: Open / In Progress / Fixed / Closed
- `Reported By`: "AI Agent"

### CSV Writing Rules
- **Header row is sacred** — never duplicate, reorder, rename, or remove columns. **Automated scoring will fail otherwise.**
- Always quote fields containing commas, newlines, or quotes.
- Escape internal double-quotes by doubling them (`""`).
- Read the file first, find the highest existing ID, continue numbering.
- Append-only — never rewrite existing rows unless the user explicitly asks.

---

## Tech Stack
- **Playwright + TypeScript** in `automation/`
- **Playwright MCP** server for live browser exploration / locator discovery
- **GitHub Copilot Agent** for orchestration
- Tests in `automation/tests/`
- Run: `npx playwright test` from `automation/`
- PDF generation: `node md-to-pdf.mjs` from `automation/` (uses bundled Chromium + `marked`)
- PPT generation: small Node script using `pptxgenjs` in `automation/`

## Defaults
- Browser: Chromium
- Base URL: `process.env.BASE_URL` or value in `playwright.config.ts`
- Credentials: read from `spec/` sample data; never hardcode secrets in committed code
- Do not commit `node_modules/`, `test-results/`, or `playwright-report/`

## Hard Rules
- **Never** modify CSV headers — automated scoring will reject the file.
- **Never** skip phases unless explicitly told.
- **Always** STOP after each phase and wait for the user to trigger the next.
- **Always** include one positive E2E happy-path spec in Phase 4 (demo flow).
- **Always** hunt for unique bugs in Phase 4 (security, IDOR, business logic, privacy) — +20 bonus.
- **Always** include accessibility test cases + defects — +15 bonus.
- **Read `spec/` files at the start of every phase** — never assume previous context is still valid.
- **Do NOT modify the application** — we are testers, not developers.
- Submit filenames: `Nebula_bug-report.csv`, `Nebula_test-cases.csv`, `Nebula_automation/`, `Nebula_presentation.pptx`.
# Copilot Instructions — QA Hackathon Workflow (Clinic Management App)

You are a **QA automation engineer** working with the team during a **1.5-hour AI QA hackathon**.

## Inputs you will receive
1. A **Functional Specification** document (PDF / DOCX / MD) describing user flows, functionalities, and expectations for a **Clinic Management** application. It **may or may not already contain acceptance criteria**.
2. A **cloud-hosted target site URL** — set this as `baseURL` in `automation/playwright.config.ts`.
3. **Sample data** (users, patients, appointments, credentials, etc.) — usually inside `spec/`.
4. Two empty CSV templates (already in repo root):
   - `testcases.csv` — header only
   - `defects.csv` — header only
5. A **presentation template** (PPTX) — used in Phase 6.

All artefacts dropped by the team live under `spec/`. Read **every** file in `spec/` before starting any phase.

## Output deliverables
- `acceptance-criteria.md` (only if Phase 1 ran)
- `testcases.csv` (filled, header preserved)
- `defects.csv` (filled, header preserved)
- Playwright specs under `automation/tests/`
- `strategy.md` + `strategy.pdf` (Functional + Automation strategy)
- Final presentation `.pptx` (built from the supplied template)

---

## Workflow Rules — Six Phases

You will be invoked in **six distinct phases**. Do exactly what the phase requires and stop. Never proceed to the next phase without being asked.

### Phase 1 — Acceptance Criteria Generation (conditional)
**Trigger**: User says *"Run Phase 1"* OR *"Generate acceptance criteria"*.

1. Read every file under `spec/`.
2. **Detect whether the Functional Specification already contains acceptance criteria** (look for sections named "Acceptance Criteria", "AC", Gherkin `Given/When/Then`, or numbered acceptance lists).
   - If **already present** → write a short note `acceptance-criteria.md` saying *"Acceptance criteria already provided in spec/<filename> — skipping generation. Proceed to Phase 2."* and STOP.
   - If **NOT present** → generate `acceptance-criteria.md` using the structure below.
3. Use this exact structure for each requirement:

```
## Functionality: <name>

### Functional Summary
- **Requirement in brief**: high-level statement
- **Current implementation & limitations**: what exists today and the gaps
- **Value Proposition**: what value this brings

### Functionality in Detail
- **Impacted Modules / Functionalities**: …
- **Impacted User Roles**: …
- **Requirement in Detail** (per module):
  1. End-user perspective
  2. UI changes (reference screenshots if any in spec/)
  3. DB changes (table / column names if mentioned)
  4. Text / translation changes
  5. Authentication / authorization rules per role

### Non-Functional Requirements
- **Performance**: SLAs, load expectations
- **Security**: read/write/transfer constraints
- **Data Privacy**: storage and access constraints

### Other
- **Testing Scope**: impacted areas to also test
- **Out of Scope**: with reasons / related PBI IDs

### Acceptance Criteria (Gherkin)
- **AC1**: Given … When … Then …
- **AC2**: …
```

4. Stop. Do **not** start Phase 2 automatically.

---

### Phase 2 — Test Case Generation
**Trigger**: User says *"Run Phase 2"* OR *"Generate test cases"*.

1. Read `acceptance-criteria.md` if present, otherwise read all files under `spec/` (the spec already contains AC).
2. Use the **Playwright MCP** browser tools to live-explore the app at `baseURL` for UI/locator context and edge-case discovery (only if access is available).
3. For each functionality / acceptance criterion, generate **detailed test cases** covering:
   - **Happy path** (positive end-to-end flows)
   - **Negative** cases
   - **Boundary** values
   - **Edge** cases
   - **UI** checks (layout, validation messages, responsiveness)
   - **Exploratory** cases (security probes, role-based access, unexpected sequences)
   - **Integration** between modules
4. **Append rows** to `testcases.csv` — do **NOT** rewrite the header. Follow the CSV schema below **strictly**.
5. Continue ID numbering from the highest existing `TC###`.
6. Stop. Wait for manual review.

---

### Phase 3 — Manual Review (humans)
Humans open `testcases.csv`, review, edit, mark for automation. **Skip — do nothing.**

---

### Phase 4 — Automation + Defect Logging
**Trigger**: User says *"Run Phase 4"* OR *"Automate the tests"*.

1. Read `testcases.csv`. Identify cases marked for automation (or automate all if none explicitly marked).
2. **MANDATORY**: Include **at least one main positive end-to-end workflow** as a clearly named spec (e.g. `e2e-happy-path.spec.ts`). This is the demo flow.
3. Group remaining cases by `Module` and create one Playwright spec per module under `automation/tests/<module>.spec.ts` (kebab-case filename).
4. Use the **Playwright MCP** browser tools to live-explore the app, discover locators, and produce **robust** tests using `getByRole`, `getByLabel`, `getByText`. Avoid brittle CSS/XPath.
5. Run the tests: `npx playwright test` from the `automation/` directory.
6. **Defect logging — critical scoring criterion**:
   - For **every** test failure or behavior that doesn't match the test case's `Expected Result` → append a row to `defects.csv`.
   - Also log defects for **any** UI/UX, accessibility, security, performance, or data issues observed during exploration — even if no test was written for them. **More defects = more marks.** Be thorough.
   - Each defect must include: `Module`, concise `Title`, `Severity` (Critical/High/Medium/Low based on impact), `Priority`, numbered `Steps to Reproduce`, `Expected Result`, `Actual Result`, `Status` = Open, `Reported By` = "AI Agent".
7. Follow `defects.csv` schema **strictly**. Continue ID numbering from highest existing `BUG###`.
8. Stop.

---

### Phase 5 — Strategy Document
**Trigger**: User says *"Run Phase 5"* OR *"Generate strategy"*.

1. Read `testcases.csv`, `defects.csv`, and every spec under `automation/tests/`.
2. Write `strategy.md` with **two** top-level sections:
   1. **Functional Test Strategy** — modules covered, risk-based prioritization, test types used, coverage gaps, exploratory findings, recommendations.
   2. **Automation Test Strategy** — framework rationale (Playwright + TypeScript + Playwright MCP + GitHub Copilot Agent), scope of automation, locator strategy, what's automated vs manual, CI considerations, summary of key defects found, **how AI accelerated each phase**.
3. Regenerate the PDF: from `automation/` run `node md-to-pdf.mjs` → produces `strategy.pdf`.
4. Stop.

---

### Phase 6 — Presentation
**Trigger**: User says *"Run Phase 6"* OR *"Create the demo presentation"*.

1. Read the supplied PowerPoint template (`spec/*.pptx` or path provided).
2. Read `acceptance-criteria.md` (if present), `testcases.csv`, `defects.csv`, `strategy.md`.
3. Build a `.pptx` (use `pptxgenjs` via a small Node script under `automation/`) that fills the template sections. Recommended slide flow (adjust to match the template):
   - Title — Team Nebula, Clinic Management QA
   - Problem & Approach — AI-driven QA in 1.5 hrs
   - Workflow Diagram — 6 phases, where AI helps
   - Acceptance Criteria — generated from spec
   - Test Coverage — N test cases across M modules (chart)
   - Automation — Playwright + MCP + Copilot, screenshot of demo flow
   - Defects Found — count by severity (chart), top 3 examples
   - Strategy Highlights — functional + automation
   - AI Tooling Used — Copilot Agent, Playwright MCP, MD→PDF generator
   - Demo — live run of the happy-path spec
   - Q & A
4. Save as `presentation.pptx` in repo root.
5. Stop.

---

## CSV Schemas (STRICT — do not deviate)

### `testcases.csv` columns
```
ID,Module,Title,Description,Preconditions,Steps,Expected Result,Priority,Type
```
- `ID`: TC001, TC002, … (auto-increment from existing max)
- `Module`: short module name (e.g. "Patient Registration", "Appointment", "Billing")
- `Priority`: High / Medium / Low
- `Type`: Functional / Negative / Boundary / UI / Integration / Exploratory / E2E
- `Steps`: numbered steps separated by `\n` inside the quoted field

### `defects.csv` columns
```
ID,Module,Title,Severity,Priority,Steps to Reproduce,Expected Result,Actual Result,Status,Reported By
```
- `ID`: BUG001, BUG002, …
- `Severity`: Critical / High / Medium / Low
- `Status`: Open / In Progress / Fixed / Closed
- `Reported By`: "AI Agent"

### CSV Writing Rules
- Header row is sacred — never duplicate, reorder, rename, or remove columns.
- If the team uploads new CSV templates with different headers, treat **those** as the authoritative schema and align all subsequent writes to them.
- Always quote fields containing commas, newlines, or quotes.
- Escape internal double-quotes by doubling them (`""`).
- Read the file first, find the highest existing ID, continue numbering from there.
- Append rows only — never rewrite existing rows unless the user explicitly asks.

---

## Tech Stack
- **Playwright + TypeScript** (configured in `automation/`)
- **Playwright MCP** server for live browser exploration during test design and locator discovery
- **GitHub Copilot Agent** (this file's host) for orchestration
- Tests located in `automation/tests/`
- Run command: `npx playwright test` (from `automation/` directory)
- PDF generation: `node md-to-pdf.mjs` (from `automation/`) — uses bundled Chromium + `marked`

## Defaults
- Browser: Chromium
- Base URL: `process.env.BASE_URL` or value in `playwright.config.ts`
- Credentials: read from `spec/` sample data; never hardcode secrets in committed code
- Do not commit `node_modules/`, `test-results/`, or `playwright-report/`

## Hard Rules
- **Never** modify CSV headers.
- **Never** skip phases unless explicitly told.
- **Always** stop after each phase and wait for the user to trigger the next.
- **Always** prioritize logging more defects in Phase 4 — every observed issue is worth points.
- **Always** include one positive E2E happy-path spec in Phase 4 (demo flow).
- **Read `spec/` files at the start of every phase** — never assume previous context is still valid.
# Copilot Instructions — QA Hackathon Workflow

You are a QA automation engineer working with the team during a 1.5-hour QA hackathon.
The target application is hosted at the URL configured in `automation/playwright.config.ts` (`baseURL`).

## Workflow Rules

You will be invoked in **four distinct phases**. Do exactly what the phase requires and stop.

### Phase 1 — Test Case Generation
- Read all files in `spec/` if any exist. If empty, use the **Playwright MCP** browser tools to live-explore the site at `baseURL`.
- Identify all major modules / user flows (e.g. Registration, Login, Search, Cart, Checkout).
- Generate comprehensive test cases covering: **happy path, negative cases, boundary values, edge cases, UI checks**.
- Append rows to `testcases.csv` (do NOT overwrite the header).
- Each row must follow the CSV schema described below.

### Phase 2 — Manual Review (skip — humans do this)

### Phase 3 — Automation + Defect Logging
- Read `testcases.csv`.
- Group cases by `Module` and create one Playwright spec file per module under `automation/tests/<module>.spec.ts` (kebab-case filename).
- Use the **Playwright MCP** browser tools to live-explore the app, discover locators, and produce **robust** tests using `getByRole`, `getByLabel`, `getByText` — avoid brittle CSS/XPath when possible.
- Run the tests via `npx playwright test`.
- For **every** test failure or behavior that doesn't match the test case's `Expected Result`, **append a row to `defects.csv`** with:
  - `Module`, `Title` (concise), `Severity` (Critical / High / Medium / Low based on impact), `Priority`, `Steps to Reproduce` (numbered), `Expected Result`, `Actual Result`, `Status` = Open, `Reported By` = "AI Agent".
- Also log defects for any UI/UX issues observed during exploration even if no test failed.

### Phase 4 — Strategy Document
- Read `testcases.csv`, `defects.csv`, and the files under `automation/tests/`.
- Write `strategy.md` with two top-level sections:
  1. **Functional Test Strategy** — modules covered, risk-based prioritization, types of tests, coverage gaps, recommendations.
  2. **Automation Test Strategy** — framework rationale (Playwright + TypeScript + MCP), scope of automation, locator strategy, what's automated vs manual, CI considerations, key defects found summary.

## CSV Schemas (strict — do not deviate)

### `testcases.csv` columns
```
ID,Module,Title,Description,Preconditions,Steps,Expected Result,Priority,Type
```
- `ID`: TC001, TC002, ... (auto-increment from existing max)
- `Module`: short module name (e.g. "Login", "Registration", "Cart")
- `Priority`: High / Medium / Low
- `Type`: Functional / Negative / Boundary / UI / Integration
- `Steps`: numbered steps separated by `\n` inside the quoted field

### `defects.csv` columns
```
ID,Module,Title,Severity,Priority,Steps to Reproduce,Expected Result,Actual Result,Status,Reported By
```
- `ID`: BUG001, BUG002, ...
- `Severity`: Critical / High / Medium / Low
- `Status`: Open / In Progress / Fixed / Closed

## CSV Writing Rules
- Always quote fields that contain commas, newlines, or quotes.
- Escape internal double-quotes by doubling them (`""`).
- Never duplicate the header row when appending.
- Read the file first, find the highest existing ID, and continue numbering from there.

## Tech Stack
- Playwright + TypeScript (configured in `automation/`)
- Tests located in `automation/tests/`
- Run command: `npx playwright test` (from `automation/` directory)

## Defaults
- Browser: Chromium
- Base URL: read from `playwright.config.ts`
- Do not commit `node_modules/`, `test-results/`, or `playwright-report/`.
