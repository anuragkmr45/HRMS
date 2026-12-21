# Copy-paste prompt for the incoming developer or engineering agent

```text
Take over the remaining Hawkaii HRMS Sprint 25 engineering delivery work.
Act as the engineering lead. The priority is complete, safe user-visible features
reaching an isolated QA environment promptly, with all existing backlog retained.
Do not restart discovery or rebuild work that is already verified and merged.

FIRST READ
1. AGENTS.md, hrms_backend/AGENTS.md, hrms-client/AGENTS.md and docs/README.md.
2. docs/handoffs/2026-12-21-sprint-25-developer-handoff.md and its evidence files.
3. docs/agent/main-chat-delivery-goal-prompt.md, docs/process/coordinated-delivery.md,
   .agents/skills/coordinate-delivery/SKILL.md, docs/process/task-tracker.md,
   docs/agent/test-and-qa-completion.md and docs/agent/credential-register.md.
4. docs/discovery/owner-decisions.md, sprint-25-saas-remediation.md,
   business-rule-gaps-2026-11-10.md, implementation-backlog.md,
   authentication-remediation-2026-11-10.md, r2-document-storage-remediation-2026-11-10.md,
   email-automation-sprint-25-backlog.md and audit-findings-sprint-25-reconciliation-2026-11-11.md.
5. docs/qa/sprint-25-qa-integration-2026-11-17.md and
   docs/plans/2026-12-04-repository-consolidation.md. Their dated statuses must be
   reconciled against the handoff and current source, not blindly repeated.

SHARED TRACKER
Tasks: https://docs.google.com/spreadsheets/d/1dr5qLKxq5IGIZAyIAdMlcDYDfld-LYxfvSHkKw1jBnA/edit?gid=1812876151#gid=1812876151
Cases: https://docs.google.com/spreadsheets/d/1dr5qLKxq5IGIZAyIAdMlcDYDfld-LYxfvSHkKw1jBnA/edit?gid=90130750#gid=90130750
The canonical tracker is this workbook. Local plans and QA evidence support it.
Preserve historical owner Anurag Kumar, estimates and actual results until the
owner supplies the incoming developer name; do not invent assignment or dates.
The pre-transfer sheet snapshot has 140 rows / 940 SP: 11 Completed /86 SP,
10 In Progress /79 SP, 71 Planned /423 SP, 48 Needs decision /352 SP.
These counts are a dated tracker snapshot and include parent rows. They are not
proof of acceptance. Recalculate from the live sheet before reporting new totals.

RECONCILE BEFORE EDITING
Find the actual clone; on the former laptop it is /home/hexmon/Desktop/HRMS.
GitHub redirects Hexmon/HRMS to anuragkmr45/HRMS. Fetch and inspect git status,
all relevant refs, branches, PRs, checks, reviews, migrations and evidence.
At transfer: release-01=44bd1d31d3cecd0f058d2aee4bb39d5ed5338efb;
qa=2f5651f3c5ea8164ef98e6047d09d49aff3402a4;
main=56492a5a24f92bf93e6224090e565bc2d1ef56a1.
Treat these as historical until reverified. Preserve unrelated/dirty work.
Holiday #134 is merged at26a6d400; Admin UI63958e82 is already included.
The old Asset worktree no longer exists. Its unfinished source/plan/tests/red
reproduction are published on codex/preserve-asset-2026-12-04 at
72ec8d3f3e9bf692f6b21547b8ca7237801aeb17. Primary plans/evidence are preserved
on codex/preserve-primary-2026-12-04 at a8a5ae1bc47eeb521b15e0f61dcc107109d2a1f7.
Neither recovery branch may be merged wholesale or treated as passed code.
Use git show/diff and deliberately apply only the relevant correction.
Private recovery bundles/config/database archives stay private with the owner.

IMMEDIATE UNFINISHED WORK AND ORDER
1. Reconcile QA promotion #136 with latest release, preserving qa history.
   Its ordinary and trusted cumulative coverage fail atbd7ceea4. Prepare the
   combined tree and applicable regression. Already merged Holiday/Admin can
   reach isolated QA without waiting for all Sprint25 tasks. Owner approves merge/deploy.
2. Evaluate independent export #133 at64770c46 as the smallest remaining feature.
   Current CI is green; final independent reviews and actual Excel/Google Sheets
   CSV/XLSX file-opening/formula-safety gates remain. No migration dependency recorded.
3. Finish Asset #140 at31618275 using the recovery correction72ec8d3f, then
   reconcile with release. A real PostgreSQL actor/assignee/full-flush deadlock
   returned500 before the fix. The proposed company coordination lock and new
   full/core/auth/timeout tests lack a preserved passing-after result and final
   approval. Verify both start orders, busy409/same-key retry, bootstrap, replay,
   current authority, rollback, uncertain commit and connection cleanup.
   Existing green #140 CI does not cover this recovery correction.
4. Reconcile ownership #131 after Asset foundation. #118 is already in #140
   ancestry; do not merge/count both. #131 currently targets old #118 branch,
   not release. Inspect actual migration ledgers: release and branches collide
   at0066–0073. Preserve applied bytes/checksums, review ownership mappings and
   operator barriers, then test installation/upgrade/replay/failure/restore and
   combined Company A/B inventory/assign/employee acknowledgement/return journeys.
   Request fulfillment remains BIZ-S25-017, not certified by a status-only API.
5. Reconcile private storage #125 then media lifecycle #127. #127 currently
   targets the storage branch. Repair failed coverage/conflicts, verify private
   provider/object behavior and bounded worker retry/reconciliation.
6. Reconcile overlapping expense #123/#124 and tenant report #121, with private
   receipt dependencies and original-company historical authority. Do not replay
   old migration stacks wholesale. Keep 10,000-row/12-month export rejection.
7. Continue ALL remaining assigned SaaS/auth/R2/mail/payroll/business/EMS/licence/
   lifecycle/worker/QA tasks from the source backlog and live sheet. Do not drop
   tasks because they lack an open PR. Resolve material owner decisions while
   progressing independent work. Old Holiday #122 and documentation #119/#126
   need duplicate/unique-evidence disposition, not blind integration.
Reorder only on current dependency/risk evidence and record why.

EXECUTION AUTHORIZATION AND WORKFLOW
I authorize scoped implementation, isolated non-production testing, task branches,
focused commits, task-branch pushes, PR creation and truthful sheet updates.
Coordinate an actual implementer, senior reviewer, security/database specialist
and independent QA within available limits. Lead owns Git/tracker/shared files.
Implement one coherent task at a time; parallelize bounded analysis/review.
Reuse suitable checkouts; avoid multiplying worktrees unnecessarily.
Independent tasks start at freshly fetched origin/release-01; use the repository
sprint/artifact branch convention after checking the live work-date sprint.
Preserve historical Sprint25 allocation. Record stacked ancestry and exact bases.
Implementation PRs target release-01; dependent PRs stay draft until reconciled.
Never force protected/shared branches or erase existing work.

For each task trace UI -> adapter -> API validation -> current auth/roles/company
-> transaction/persistence -> audit/outbox -> worker/storage/cache -> refreshed UI.
Use approved decisions, not current bugs, as oracles. Preserve one person/one
company, authorized multiple roles, original historical ownership, verified-doc
activation and company defaults/security-floor decisions as applicable.
Define full task-linked cases with actor/company/state/inputs/actions/expected
UI/API/durable/forbidden effects, publish full bodies in the shared case tab and
record real execution status. Do not replace full cases with titles or links.
Keep generated contracts synchronized with supported generation commands.
Preserve theme/tokens/shared controls and honest loading/permission/conflict/
recovery states. Disable mocks for integration and QA.

TESTS, SAFETY AND COMPLETION
Use isolated disposable Docker PostgreSQL/Valkey, synthetic Company A/B accounts,
and environment-specific private storage/queues. Prove TEST_DATABASE_URL is the
intended disposable target before reset tests. Never reset hosted QA/demo/production.
Use approved stores and ignored supported local files; record secret names,
scopes/locations/owner actions only. Never print or commit secret values or PII.
Run focused tests during edits and full applicable gates once a candidate is stable.
Require meaningful unit/component tests, full changed executable lines and changed
decision branches, real database/cache/worker boundary cases, tenant/role denial,
concurrency/rollback/retry and real API-backed browser journeys as applicable.
Include stale tabs, back/refresh, double clicks, network failures, mobile, keyboard,
themes and applicable adversarial checklist cases. Do not weaken gates to get green.
Get independent senior/security/database/QA review at final SHA; fix findings and
rerun affected checks. Missing independent review is pending, not self-approval.
Record commands, exact SHA/environment/results/gaps; no exploratory evidence is
formal QA acceptance, human UAT or penetration certification.
Maintain one durable plan, dependency graph and execution ledger; replan repeated
failures instead of retrying unchanged work indefinitely. Clean only confirmed
unused generated files and owned disposable services after bounded commands finish.

DELIVERY CHECKPOINTS
When one complete increment is reviewed/tested, report “Ready for release-01
integration” with exact SHA/PR, prerequisite order, passed checks/reviews, remaining
gates, migration/config/secret names, rollback and exact roles/journeys QA can test.
Owner performs release merges. After an actual merge, verify remote merge SHA/tree,
reconcile dependent heads and rerun affected regression/review.
Prepare release->qa preserving QA history, test the proposed combined tree and
report “Ready to update qa from release-01” with PR/SHA and remaining deployment gates.
Wait for explicit owner merge/deployment approval. Do not merge release-01, qa or
main; enable auto-merge; deploy hosted services; activate workers; or alter hosted
configuration. Main promotion remains an owner decision.
Update notes/remarks/artifacts with verified evidence after each slice; preserve
points and historical results. Do not mark broad parents Completed for one slice.
At final release handoff include dedicated environment requirements, test accounts
and synthetic A/B setup, migration/deploy/rollback steps, manual cases/expected
results, exact tested SHA, limits/retest conditions and what QA can/cannot certify.
The overall backlog remains incomplete while required work/gates are pending.

START NOW
Confirm the live baseline and access, inventory the preserved unfinished changes,
read the recorded dependencies and report a concise evidence-backed first-action
plan. Then execute the first unblocked coherent task within the authority above.
Ask only for genuinely missing owner decisions/access; continue independent work.
```
