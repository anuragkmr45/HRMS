# TEN-S25-005 Admin Tenant Control And Durability

## Objective And Success Criteria

- Make every successful SQL-backed Admin mutation durable with its matching audit/outbox effect in one SQL transaction. A second API process and a restart must read the same result as the first response. Company-logo upload is an external-storage saga owned by R2 M11/TEN-S25-021/022.
- Resolve Admin settings, extended master data and role definitions for the authenticated company from versioned platform defaults plus company overrides. No company may weaken the platform security floor or see another company's settings, staffing counts or audit rows.
- Keep role assignment and runtime permission evaluation aligned with the approved assigned-role union. The fixed-role limitation and effective custom-role authority require coordination with TEN-S25-016; saving a custom role alone is not completion.

## Scope

- In scope: Admin settings/workflows/templates/channels, extended master data, RBAC role/permission administration, department/designation durability and hierarchy validation, Admin audit scoping, affected effective-setting readers and migration/compatibility design.
- Out of scope: company-logo storage ordering (R2 M11/TEN-S25-021/022), other module's transaction cutovers, hosted rollout and tenant ownership backfills outside Admin. Those remain explicit dependencies.
- Roles/tenants: independent company A and B Admins, affected HR/Finance/Manager/Employee permission consumers and Auditor audit reader; disposable local PostgreSQL/Valkey only during implementation and QA.

## Evidence And Decisions

- Independent local QA at source `87618f88` reproduced `200` for role/permission, department and designation creates and updates while the corresponding `core` SQL rows were absent or stale. Outbox/Admin audit nevertheless showed the changes, and a fresh API process loaded the old state. Exact methods, setup, SQL counts and cleanup are in `qa-artifacts/hrms/ten-s25-005-admin-intake-2026-11-11/persistence-reproduction.md`.
- `app.ts` routes Admin mutations to the platform flush. The platform flush writes outbox, while `flushCore`/`flushCoreMasterData` own role/permission and department/designation rows. A temporary extra core flush would still leave pre-commit process mutation and multi-instance lost-update risks; the final write boundary must own both data and events.
- Source review found global extended master data and RBAC records, global `assigned_users` counts, unscoped Admin outbox audit reads, GET-time default materialization in memory, and a possible unbounded walk through an already corrupt department-parent chain. The ordinary Admin API preHandler already resolves active company membership; the company-profile repository fallback alone is not proof of an ordinary API bypass.
- Independent plan review found that the current platform flush also projects Admin attendance policy changes into `attendance.policies` and closes/inserts `attendance.policy_versions` (`postgres-data-store.ts:2920-2946,3286-3362`). A replacement Admin command must commit the Admin row, effective-version projection and outbox/audit together; preserving only the Admin row would leave attendance commands and the worker on stale policy history.
- Notification-channel event identity currently derives from an expected version and key (`admin/service.ts:504-513`) while the outbox key is globally unique. Two companies making the same edit could collide, so new Admin event identity must include the company and command identity; test two-company same-version writes. Existing Admin audit events lack a company column and many payloads lack reliable owner data. Historical rows require conservative ownership reconstruction or quarantine with retained audit history, not an unqualified list filter or silent deletion.
- `core.roles.role_key` is globally unique and referenced by `core.role_permissions` and `core.user_roles`; Admin repository lookups are key-only. Two companies need the same custom key without sharing permissions or assignments. TEN-S25-005/016 must choose immutable role IDs plus company scope or migrate all three tables/references to a tenant-aware composite identity. Historical audit ownership must never be inferred from an actor's *current* membership after a transfer; preserve original company ownership where evidenced.
- Security and email settings have unauthenticated consumers: signup/reset/set-password and session TTL read singleton security settings; login rate limiting runs before authentication; verification/reset email selects a global template by key. Effective company lookup must use a trusted validated token, user record or company slug where available, apply the platform floor for unknown-company requests and use a safe immutable default email template when company identity is unavailable. Test A, B and unknown-company paths; an actor-based resolver alone is insufficient.
- Approved business decision: company-specific settings with versioned platform defaults and a non-weakening security floor; assigned-role union remains the authority model. Do not infer a backfill owner for existing global custom records. Classify each existing row as a platform default or a company-owned override from evidence before migration; unresolved rows require an explicit data decision.

## Implementation Steps

| Status | Step | Evidence/notes |
| --- | --- | --- |
| Pending | Trace each Admin API/UI mutation and every effective consumer. | Build a route-to-table/outbox/read matrix; include the four reproduced create/update paths and GET materialization. |
| Pending | Design company/default SQL keys, versions, security floor and migration. | Separate immutable/versioned platform defaults from company overrides. Migrate role identity consistently through role, permission and user-role references so the same custom key can exist in A and B. Prevent duplicate effective keys and orphan permissions; preserve historic audit ownership. Decide legacy global-row classification before applying a migration. |
| Pending | Replace response-end Admin snapshot writes with request-local SQL commands and reads. | One transaction owns changed rows, optimistic version check, attendance policy/version projection where applicable, audit/outbox and response; no pre-commit shared-store publication. Refresh actor/company authority in the write transaction. Fence or stage old writers during migration. |
| Pending | Scope Admin APIs and effective consumers. | Scope role counts, role/item IDs, new audit event identity/payload and query results to active company. Reconstruct or quarantine historical audit ownership without discarding history. Enforce the security floor server-side. Resolve defaults without mutating state on GET. Resolve pre-auth security/rate-limit/email settings through trusted user/token/company context or safe platform defaults. Coordinate actual custom-role assignment/evaluation with TEN-S25-016. |
| Pending | Bound hierarchy validation. | A visited set must reject a pre-existing cycle as well as a newly introduced cycle; use an externally timed child process for the pre-fix hang reproduction. |
| Pending | Run independent QA, review and browser checks at the exact head. | Two companies, two instances, SQL/audit agreement, restart, stale version, failed commit, role removal and Admin/Auditor views. No Done claim while dependent authority work or tracker cases are open. |

## Test Design And Shared Tracker

- Sprint 25 task TEN-S25-005; owner Anurag Kumar. Full proposed S25-024-U/P/N/F bodies are in `qa-artifacts/hrms/ten-s25-005-admin-intake-2026-11-11/pending-sheet-cases.md`. They have **Not Tested** status and are **not published** to the workbook while the Google Drive connection is unavailable.
- Unit: effective default/override/floor decisions, trusted pre-auth company resolution, safe unknown-company fallback and bounded hierarchy traversal. Integration: `200`/SQL/outbox/restart agreement for all affected SQL writes, A/B isolation, optimistic concurrency, failure rollback and retry. Two companies must be able to change the same notification-channel key at the same expected version without event-key collision. For Admin attendance policy writes, assert the effective `attendance.policies` row and exactly the intended close/insert of `attendance.policy_versions`, then inject a pre-commit failure and prove Admin row, projection and event all roll back. Test signup/reset/rate-limit/email template selection for A, B and unknown company. Browser: actual Admin A/B settings and role views plus protected-operation consumer; Auditor A sees only A audit. Cross-company denial must use a foreign ID, not only a list filter.
- Test the migration against synthetic legacy global rows and duplicate active assignments in a disposable copy; fail visibly on unresolved ownership rather than silently assigning it. The exact schema/backfill contract is still pending implementation design.

## Verification

| Status | Check or journey | Environment/evidence |
| --- | --- | --- |
| Reproduced defect; fix pending | Admin create/update durability | Local disposable PostgreSQL/Valkey reproduction above; source `87618f88`. |
| Pending | Tenant/default/floor/API and consumer regressions | Dedicated disposable local database; two API instances. |
| Pending | Browser Admin/Auditor journeys | Local isolated frontend and backend, two company contexts. |
| Pending | Exact-head tests, changed coverage, senior/security/QA review and sheet readback | Record commands, SHA, failures and remaining dependent cases. |

## Risks, Compatibility And Recovery

- The current RBAC keys are globally identified and Core accepts only fixed role keys. A company-scoping migration cannot merely add `company_id` to display rows and claim custom roles work. TEN-S25-016 must establish tenant-aware role identity, assignment and authorization contracts and their test fixtures. Historical audit ownership cannot be derived from current membership after transfer.
- Legacy global Admin data and historic outbox events have ambiguous ownership. Preserve rows and audit history; require an explicit migration classification/repair report and quarantine unresolved audit events from ordinary company views. A mixed-version writer fence or controlled fail-closed window is needed so old binaries cannot rewrite company-specific data.
- A saved Admin response without its core row is already a demonstrated false audit record. The correction must use a single transaction and verify both the row and event after restart. A rollback to a binary that cannot read the new company/default keys is unsafe without a documented compatibility path.
- Keep credentials and raw personal data out of artifacts. Owner controls hosted migration, deployment and promotion.

## Handoff

- Planning only. No Admin code fix, migration, browser execution, sheet write, commit or PR is claimed by this file.
- Asset transaction task `sprint-25/ten-s25-001` is active on a separate branch; this Admin plan should be copied into its own task worktree after the asset implementation ownership is released and dependencies are reconciled.
