# Sprint 25: QA integration assessment and phased handoff

Evidence date: 2026-11-17, Asia/Kolkata. Owner: Anurag Kumar. Scope: Sprint 25 PR delivery inventory and the first QA feature. This is not an exhaustive audit of every backlog task or endpoint. No task/SP completion total is inferred from PR states; the live tracker requires separate reconciliation.

## Decision

Promote the already-integrated Holiday UI/API slice first, after resolving QA branch history and the contract-copy gap. Include regression of Admin master data and signup persistence already in release, but do not describe department reparenting as a complete UI feature. Deliver Assets, Exports, Expenses and Media as subsequent bounded increments. A phase passes only when its user journey and applicable API/data/worker gates pass at the same candidate tree.

Speed comes from one baseline, small dependency-complete increments, reusable synthetic fixtures and one final full regression per stable candidate. A green unit suite is not browser, database, hosted or human acceptance.

## Revisions and coverage of this assessment

- Remote `release-01`: `b37dfc08f41e9a5bb8d85652ab70e898497405c2`, merge of PR #132.
- Remote `qa`: `2f5651f3c5ea8164ef98e6047d09d49aff3402a4`.
- `git rev-list --left-right --count origin/qa...origin/release-01`: `1 144`. QA's unique commit is the older PR #113 merge. Neither tip is an ancestor of the other. This is commit history, not 145 independent features or defects.
- Test/source worktree: `c53ce1c80b495ef6bdd5f1bc44f8aa9520bf0687`; `git diff --quiet HEAD origin/release-01` succeeds, establishing identical tracked content at inspection time.
- PR metadata/checks are current GitHub observations. Numbers in PR bodies are historical reported execution, not fresh execution in this assessment. Several bodies cite older heads; resolve those before relying on their evidence.
- Broad remaining backlog is indexed by `docs/discovery/sprint-25-saas-remediation.md`, `implementation-backlog.md` and owner decisions. This assessment does not close those findings or all 281 API operations.

## PR disposition inventory

All 18 PR numbers #116–133 inspected for state/head/base; selected feature bodies/diffs inspected more deeply.

| PR | State / head prefix | Delivery meaning / disposition |
| --- | --- | --- |
| #116 | Merged / `0b9c4703` | Agent/process/evidence foundation; not a product feature. |
| #117 | Merged / `bed01a1b` | Coverage prerequisite; retain its gates. |
| #118 | Open, ready / `b4a23514` | Asset transactions, recovery assignment and UI corrections. Listed CI checks green. Reconcile with #132 migration history before integration. By its own handoff not a standalone tenant-complete QA feature. |
| #119 | Draft / `1562e24c` | Discovery evidence; coverage failures remain. Do not block Holiday on documentation-only discovery integration. |
| #120 | Merged / `ce4d25a1` | Webhook timestamp regression; part of baseline regression, not a new UI feature. |
| #121 | Draft / `77ce2618` | Tenant reports / fail-closed exports; coverage failures. Diff contains older asset/Holiday prerequisites. Reconcile and deduplicate before selecting report UI scope. |
| #122 | Draft / `f76930d9` | Older stacked Holiday implementation includes asset changes and old migration numbering. Coverage failures. Compare with #130; do not merge it wholesale just to deliver Holiday again. |
| #123 | Draft / `8fdaa182` | Historical expense authority/receipt policy. Ordinary changed coverage fails. Read together with #124; establish nonduplicated ownership/command boundary. |
| #124 | Draft / `f69c403c` | Expense historical workflow/cutover. Trusted and ordinary coverage fail. Requires compatible storage/receipt authorization, ownership and migration reconciliation. |
| #125 | Draft / `4e2bf2cf` | Private R2 storage; trusted and ordinary coverage fail. Mandatory prerequisite for #127. |
| #126 | Open / `b81cff3b` | Delivery ledger docs; listed repository/backend/frontend checks green. Not deployable behavior. |
| #127 | Draft / `2e52410f` | Media lifecycle on #125, workers and upload recovery; trusted coverage fails. Larger feature, defer from first QA increment. |
| #128 | Closed, unmerged / `77a30a79` | Earlier Holiday QA candidate. Preserve history; not a delivery prerequisite. |
| #129 | Merged / `b82a33c5` | Holiday coverage classification; foundation only. |
| #130 | Merged / `544156c1` | Current scoped Holiday runtime/UI path in release. First user-visible QA candidate. |
| #131 | Draft / `0b2408d2` | Immutable asset tenancy; base is #118 branch. Trusted check passes, but not the full ordinary branch CI set in this rollup. Ownership mapping/operator approvals and hosted journeys remain. |
| #132 | Merged / `c53ce1c8` | Scoped Admin/auth persistence, hierarchy protection and signup sequence. All listed code checks green. Backend feature, existing CRUD UI; reparent UI absent. |
| #133 | Draft / `64770c46` | Export type contract, XLSX XML sanitation and CSV protection. Listed code checks green, but PR body still lists independent review and real Excel/Sheets checks. Verify final-head review evidence before Ready. |

Check absence is not success. Vercel preview success is not proof that the QA frontend points at the correct QA backend or that Render deployed.

## API and frontend traces

Generated backend OpenAPI contains 240 paths / 281 operations. Backend contract copy is byte-identical to backend OpenAPI; both frontend copies differ on `PUT /api/v1/holidays/{id}`. The observed difference is the description of `expected_version`, not a discovered structural schema mismatch: edits require a version; a new ID or unchanged retry may omit it; a missing ID with version must return 404. Existing consumer/route guards pass despite this documentation drift.

| Slice | Actual entry/contract | Source trace and required result |
| --- | --- | --- |
| Holiday | `/leave-wfh/holidays`; GET `/api/v1/holidays`; PUT `/api/v1/holidays/{id}` | `hrms-client/src/routes/_app/leave-wfh.holidays.tsx` → `src/domains/leave-wfh/{queries,api}.ts` → backend `src/modules/leave-wfh/{routes,service,repository}.ts` → PostgreSQL transaction/outbox. Name/date required; unknown/protected fields rejected. Same-company creation/edit and duplicate retry must preserve one durable row; foreign edit must not mutate/create ghost rows. |
| Department CRUD/hierarchy | `/admin-settings/master-data`; GET/POST `/api/v1/admin/master-data/departments`; PATCH `.../departments/{id}` | `src/domains/admin/api.ts` carries parent aliases and version. Backend PATCH requires `expected_version`. Actual screen maps name/code/status/version but drops parent fields, and form contains only name/description. Valid parent selection/reparenting and cycle feedback have no UI journey yet. |
| Designations | Same screen; GET/POST `/api/v1/admin/master-data/designations`; PATCH `.../designations/{id}` | Adapter supports level/title/code/status/version. Existing UI creates/edits/toggles; changing level is not exposed by the inspected form. Verify visible labels accurately describe code versus description. |
| Signup/bootstrap | POST `/api/v1/auth/signup`, `/auth/login`, `/onboarding/company-bootstrap` | Auth routes/services + `platform/postgres-data-store.ts`; sequence migration 0067 and Core reserved-code rejection. Test same-slug conflict and distinct-company progress with real PostgreSQL, not just UI success. Login requires email/password; employee-code fallback is not a QA production login promise. |
| Worker | Queue/Cron handlers in `src/workers/cloudflare-worker.ts` | Eventual processing is separate from synchronous writes. Outbox insert/rollback, duplicate delivery, retries and job outcomes require DB/queue evidence and QA-specific bindings. Presence of configuration does not prove deployed activation. |

Admin query hooks fetch page 1 with `page_size: 100`; the screen needs review for accessing data beyond 100 entries. Query keys in both domains are domain-based; test cache clearing/account change through auth/query lifecycle before asserting tenant leakage or safety. Admin `canMutate` checks API kind rather than actor permissions; inspect route guard and backend policy together, then test forbidden roles directly. These are source-backed test targets, not runtime exploit findings.

Master-data save and status switches do not visibly bind disabled state to pending mutations in the inspected screen. Test repeated clicks and stale versions before designing the smallest fix. Do not infer successful recovery from backend conflict tests.

## Theme and design guidance

The existing UI uses React/TanStack Start, Tailwind 4, Radix components and `components/ui-kit`. `src/styles.css` defines OKLCH semantic light/dark tokens, violet primary, surface/sidebar/status/chart tokens, shared shadows, motion durations, visible-focus and reduced-motion rules. Keep this identity for QA integration; reuse Modal, DataTable, ActionButton and domain hooks. A rebranding effort would expand the change surface without closing missing journeys.

Review changes in light/dark themes, narrow/desktop widths, keyboard focus, labels/error announcements, dense tables, long Indian names and addresses, date-only formatting, pending states and recoverable network errors. Static CSS presence does not prove contrast or accessibility compliance.

`playwright.frontend-theme.config.ts` explicitly sets `VITE_API_ENABLED=false` and `VITE_API_MOCK_FALLBACK=true`. Its screenshots are visual evidence only. QA business journeys must use real API mode, mock fallback off, isolated synthetic accounts and the matching backend SHA.

Find-skills research: checked the leaderboard and candidate source/reputation on 2026-11-17. Vercel `web-design-guidelines` has about 869.6K listed installs and its official repository 34,198 GitHub stars; it fits an audit of existing screens. Anthropic `frontend-design` is listed at about 1.1M installs; it is an optional design reference, not a reason to restyle HRMS. Repository-star verification for Anthropic was unavailable in this lookup. No external skill installed. Retain local `hrms-product-ui`, `qa-master-checklist` and `verify-change`; their methods already cover the needed task. Some local references still call unit/coverage tooling absent: that statement is historical and contradicted by the current package scripts and passing execution.

Sources: <https://skills.sh/vercel-labs/agent-skills/web-design-guidelines>, <https://api.github.com/repos/vercel-labs/agent-skills>, <https://skills.sh/anthropics/skills/frontend-design>.

## Revised implementation phases

Phase labels below are proposed local work packages, not newly assigned sprint IDs/SP. Each phase records its own exact base/head, cases, review, remaining gates and rollback.

| Phase | Tasks and sequence | Exit gate / QA value |
| --- | --- | --- |
| 0: Freeze candidate | Inspect QA-only history; prepare reviewed release→QA integration without rewriting history; inventory all migrations and deployed ledger; select QA SHA; verify QA-only DB/cache/storage/email/worker bindings. | Exact integration tree and schema compatible; mocks disabled; no mixed old/new writers; named QA roles/fixtures. Current release is the starting candidate, not automatic deploy approval. |
| 1: Holiday | Regenerate/synchronize copied contract using supported generator/export process; real API Company A/B Holiday list/calendar/add/edit; stale-tab 409 recovery, duplicate/foreign UUID, timezone and working-day regression. Include baseline signup/login/master CRUD regressions from #132. | Complete first manual feature. No need to merge #118 or old #122 solely for Holiday because #130 already landed. Full integration-tree regression before promotion. |
| 2: Admin UI completion | Add parent display/select/clear preserving null versus omitted values; only same-company valid options; handle unavailable/inactive parent, descendants, stale version, pending/double-save and preserved draft. Review pagination beyond 100, accessible switches and code/description semantics. | Admin can actually create/reparent through UI; backend denies forbidden parents; old values persist after reload and restart; concurrent edits never form a cycle. Broad settings/defaults/RBAC redesign remains separate. |
| 3: Assets | Reconcile #118 with latest release; resolve duplicate migration ordinals through an approved compatible ledger plan; then reconcile #131 with updated #118; review ownership/identity mapping and operator barriers; full asset UI/API/worker regression. | Employee custody and Asset Manager/Admin inventory/assign/return/recovery across A/B. #118 alone is not the tenant-complete slice. #131 currently contains migrations 0068–0073, not only 0068/0069. |
| 4: Export contracts | Reconcile #133 after #132; obtain final-head independent review; test supported/unsupported types and aliases, zero side effects on invalid input, CSV formulas and valid XLSX in Excel/Sheets; inspect interaction with #121. | Safe supported report downloads; do not call all tenant reports fixed by serializer changes. Can move before Assets if real-file review becomes available and it has no new prerequisite. |
| 5: Expense/report boundaries | Compare #123/#124 against common ancestry; select nonduplicated tenant-history cutover; satisfy receipt private-access dependency; reconcile #121 without replaying old Holiday/asset migrations. | Employee/Manager/Finance/Admin/Auditor submit/approve/settle/detail/receipt/history journeys, no self-approval or duplicate payment; bounded 10,000-row/12-month exports with explicit rejection. |
| 6: Storage/media | #125 then #127 after coverage repair, final-head reviews and compatible migration reconciliation. Configure QA R2/Queue/Cron; test upload/finalize/replace/proof visibility/retry/reconciliation and tenant denial. | No visible success without durable verified object; no stale/unauthorized raw bytes; duplicate jobs and partial upload recover. Larger scope stays off first Holiday deployment. |

Migration collision: release uses 0065 Holiday uniqueness, 0066 attendance replay guard and 0067 signup sequence. #118 still introduces asset migrations 0066/0067; #122/#121 carry an older alternate numbering set. Preserve already-applied migration files/checksums. Choose append-only compatibility steps after inspecting which environments applied which ledger; do not simply copy, rename or run all branches' SQL.

## Regression cases and expected outcomes

These are proposed cases, status **Not Tested** at the integrated QA candidate unless separately recorded below. Owner for phase execution: Anurag Kumar; independent QA reviewer pending. Synthetic A/B fixtures only. Each row is a charter to split into atomic cases during implementation; it is not exhaustive coverage.

| Case group / tasks | Roles, setup and actions | Expected visible and durable outcome | Layers |
| --- | --- | --- | --- |
| QAI-H01 / TEN-S25-016 | A Admin/HR creates unique Holiday, edits with returned version, reloads; A Employee lists/calendar. | One persisted A row, correct date/status/version, authorized audit/outbox; employee has read-only controls and write denied. | Component, PostgreSQL, browser |
| QAI-H02 / TEN-S25-016 | B owns UUID; A uses it for edit; A sends protected company/owner fields; wrong-role actor attempts mutation. | Denial, no B data disclosure/change, no ghost A row, no forbidden event. | API contract, DB, browser |
| QAI-H03 / TEN-S25-016 | Two A tabs load version N; tab one saves; tab two submits old N; then load latest; repeat identical request. | Honest conflict with preserved draft, reload/retry works, one versioned effect and no duplicate outbox on no-op. | Unit/component, DB race, browser |
| QAI-H04 / TEN-S25-016 | A/B different calendars; repeat around month/year boundaries and in timezones on either side of UTC. | Date-only Holiday stays same civil date; company-scoped leave/working-day result matches fixture. Assigned-office policy still needs source-specific verification; do not infer it from company-scoped correction. | Unit, integration, browser |
| QAI-A01 / TEN-S25-005 | A Admin creates/edits/activates master; refresh/restart; employee attempts direct write. | Durable authorized change, current version, forbidden write has no side effects. | Unit, API/DB, browser |
| QAI-A02 / TEN-S25-005 | A→B parent within one company, self/descendant/inactive/foreign parent, stale role, opposite concurrent reparents. | Valid same-company relationship only; deterministic denials/conflict with no cycle/orphan or partial outbox. UI portion awaits Phase 2. | Component, multi-instance DB, browser |
| QAI-A03 / TEN-S25-005 | Populate >100 masters; navigate/search/select entries beyond first page; double-click save/status. | All authorized options reachable; one confirmed mutation; no false success, silent missing rows or losing newer state. Exact pagination UX to be designed. | Component, browser/API |
| QAI-S01 / #132 auth slice | Two same-slug signups and two distinct-company signups; pause A; progress B; try reserved numeric ONB Core code. | Same slug one success/conflict; different companies independent unique durable codes; invalid code rejected before mutation. | Unit, real PostgreSQL, browser |
| QAI-S02 / auth baseline | Login, role removal/password change/deactivation, old tabs/tokens, switch accounts and reload. | Backend rejects stale authority according to approved session contract; cached A data never shown as B; no secret/token leakage. | API/Redis integration, browser |
| QAI-W01 / CFW baseline | Commit event then restart/fail worker; duplicate/reorder job; overlap Cron; dead-letter/replay. | Durable event recovered, no repeated business effects, bounded work/retries, no cross-environment processing; denied transaction publishes nothing. | DB/Valkey/Queue integration, hosted QA smoke |
| QAI-M01 / migration baseline | Disposable clone runs ordered migrations/replay; differing runtime role calls signup; simulate migration failure; restore compatible snapshot. | Ledger/checksums accurate; no partial applied migration; required sequence privileges; restore yields compatible app/data. | Isolated migration/integration |
| QAI-U01 / each promoted feature | Back/refresh/double-click/stale tab, offline/lost response/slow network, narrow viewport, keyboard, light/dark; long text and invalid input. | No false success or hidden loss; recoverable draft/error; predictable navigation; usable controls/focus without overflow. | Component plus real API browser |

For later phases add asset lifecycle/QR, expense financial races, malicious/disguised/oversized uploads and CSV/XLSX cases before implementation. Across the scope apply all 19 owner adversarial dimensions: BOLA, role escalation, stale sessions, auth abuse, uploads, formula injection, text injection, rate evasion, mass assignment, pagination/export abuse, races, corrupted offline attendance, browser/network actions, QR/document access, accessibility/compatibility, load/soak/recovery, hosted config, independent penetration and human multi-role UAT. Each needs applicability and execution evidence; API count or one happy path cannot close them.

## Fresh execution and remaining gates

Executed at `c53ce1c8` with tree equal to `b37dfc08`; no hosted endpoint tested:

- Frontend `pnpm test:unit`: **Passed**, 15 tests / 2 files.
- Frontend `pnpm api:production-config-guard`: **Passed**.
- Frontend `pnpm api:implemented-route-guard`: **Passed**, 83 files / 240 OpenAPI paths.
- Frontend `pnpm api:frontend-contract:route-coverage`: **Passed**, 89 routes / 15 groups. This is mapping, not complete behavioral coverage.
- Backend `pnpm api:docs:verify` and `pnpm api:consumer:verify`: **Passed**, in explicitly selected memory mode with `HRMS_ENV_FILE=/dev/null` and local unusable synthetic DB/Redis addresses. No hosted secret loading.
- Backend `pnpm test:unit`: **Passed**, 602 tests / 52 files in 219.81 seconds. Explicit memory mode, `/dev/null` env file, local unusable synthetic DB/Redis URLs, disabled email and mocked local storage; no hosted database used.
- Frontend `pnpm typecheck`: **Passed**. `pnpm lint`: **Passed with warnings**, 0 errors / 43 existing Fast Refresh warnings.
- Candidate-worktree disposable-database preflight: **Blocked/refused**, reported that DATABASE_URL and TEST_DATABASE_URL must both target local disposable test databases. No database reset or full integration suite was started. Secret values were not printed.
- Full integration at a combined QA tree, migration/rollback, real API browser and manual/human/hosted gates: **Not run**. No integrated QA tree or running isolated app has been prepared in this assessment.

Historical #132 exact-head evidence (not fresh full execution here): 1009 backend and 15 frontend checks, changed executable 1180/1180 and branches 231/231, no unmeasured paths; its listed CI checks all passed. That establishes the named PR's recorded gate, not acceptance of future merges or every frontend workflow.

Execution sequence after implementation: confirm disposable DB with the [candidate's database guard](https://github.com/Hexmon/HRMS/blob/c53ce1c80b495ef6bdd5f1bc44f8aa9520bf0687/scripts/agent/assert-disposable-test-db.py); run `./scripts/agent/verify-change.sh --plan`; focused failing-before/passing-after cases; final `./scripts/agent/verify-full.sh`; explicitly run frontend unit/coverage (the full script does not invoke frontend unit tests), trusted changed coverage and real API Playwright separately. `verify-full.sh` does not accept a `--with-frontend-e2e` argument despite older skill wording. Follow the actual command interface.

Existing [Holiday browser case](https://github.com/Hexmon/HRMS/blob/c53ce1c80b495ef6bdd5f1bc44f8aa9520bf0687/hrms-client/e2e/holiday-real-user.spec.ts) requires `E2E_ALLOW_HOLIDAY_MUTATIONS=true`, matching `E2E_EXPECTED_APP_ENV` (`local` or `qa`), real backend readiness and synthetic Admin/HR/Employee accounts. Add B-tenant and failure/accessibility cases rather than assuming that one existing journey covers them. Keep credential values out of artifacts. Use the isolated Docker/browser runbook when executing.

Documentation verification: changed/new document reference check and `git diff --check` passed after linking candidate-only files to their exact revision. Whole main-checkout agent setup validation finds pre-existing missing references in the older dirty checkout's coordinated-delivery plan (unit/coverage files and other branch-only plans). Those are separate from this assessment; they were preserved rather than changing other work. A first reference-check invocation with `--help` failed because the validator takes file paths, not that option; the actual file check was then run.

Do not run destructive integration tests against the new hosted QA URL merely because its name contains QA: their reset helpers require a disposable target and can wipe seeded manual evidence. Separate disposable automated-test resources from stable manual QA.

## Handoff boundaries

- No release/QA merge, deployment, hosted reset, credential edit, PR change, new worktree, commit or push performed.
- Only new assessment documents and narrow navigation references are added to the existing main checkout; its prior dirty files remain owned by their existing work.
- The main goal remains controlled by the main chat. This assessment does not resume it or replace its checkpoint.
- Shared-sheet update pending: link this phase plan to existing Sprint 25 tasks; retain original SP and completion statuses; refine full case bodies at the selected candidate. No live-sheet reconciliation or new SP count claimed.
- Full QA acceptance and independent review remain unfinished; source review and the bounded checks above do not complete that work.
