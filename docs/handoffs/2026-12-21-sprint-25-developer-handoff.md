# Hawkaii HRMS — remaining Sprint 25 developer handoff

As of 2026-12-21, Asia/Kolkata. Historical owner: Anurag Kumar. The incoming
developer has not been named; no ownership reassignment is claimed.

## Start here and sources of truth

- [Shared Sprint 25 task sheet](https://docs.google.com/spreadsheets/d/1dr5qLKxq5IGIZAyIAdMlcDYDfld-LYxfvSHkKw1jBnA/edit?gid=1812876151#gid=1812876151)
- [Shared Sprint 25 test cases](https://docs.google.com/spreadsheets/d/1dr5qLKxq5IGIZAyIAdMlcDYDfld-LYxfvSHkKw1jBnA/edit?gid=90130750#gid=90130750)
- [Copy-paste continuation prompt](2026-12-21-new-developer-prompt.md)
- [Transfer execution plan](../plans/2026-12-21-developer-transfer.md)
- [Original assigned backlog](../discovery/sprint-25-saas-remediation.md),
  [approved owner decisions](../discovery/owner-decisions.md),
  [business-rule gaps](../discovery/business-rule-gaps-2026-11-10.md),
  [email backlog](../discovery/email-automation-sprint-25-backlog.md), and
  [audit reconciliation](../discovery/audit-findings-sprint-25-reconciliation-2026-11-11.md).

The shared sheet owns delivery tracking. Repository plans describe scope,
dependencies and execution; QA records establish results only for their named
revision/environment. Current source and fresh remote state control implementation
claims. A plan, green check, commit or merged slice does not finish its parent task.

The pre-transfer workbook records 140 task/parent rows and 940 assigned SP:
11 Completed / 86 SP; 10 In Progress / 79 SP; 71 Planned / 423 SP;
48 Needs decision / 352 SP. Thus 129 rows / 854 SP are not Completed in that
snapshot. These are sheet classifications, not a fresh acceptance audit or an
engineering time estimate. Parent rows with blank SP are included in row counts.
No broad feature is newly marked Completed by this handoff.

## Canonical checkout and remote state

Use `/home/hexmon/Desktop/HRMS` on this laptop. This is the only remaining
product worktree. Adapt that path on the new machine. The small
`Documents/ChatGPT/HRMS` directory is chat evidence, not another product checkout.

Remote URL is configured as `https://github.com/Hexmon/HRMS.git`; GitHub redirects
it to `https://github.com/anuragkmr45/HRMS.git`. Use actual remote metadata rather
than assuming the former organization path represents a separate repository.

| Ref | Verified SHA |
| --- | --- |
| origin/release-01 | `44bd1d31d3cecd0f058d2aee4bb39d5ed5338efb` |
| origin/qa | `2f5651f3c5ea8164ef98e6047d09d49aff3402a4` |
| origin/main | `56492a5a24f92bf93e6224090e565bc2d1ef56a1` |
| Published Asset recovery | `72ec8d3f3e9bf692f6b21547b8ca7237801aeb17` |
| Published primary-plan recovery | `a8a5ae1bc47eeb521b15e0f61dcc107109d2a1f7` |

Fetch before acting; this table is a dated checkpoint. Release contains Holiday
runtime `26a6d400` plus consolidation documentation/evidence. Admin UI
`63958e82` is already in its ancestry. The November 17 assessment's missing-UI
statements are historical. Holiday PR #134 was actually merged on December 4,
with merge commit `26a6d400d12b4e01a9780be65851ed0fd27dac32`.
PRs #135/#137/#138/#139 are also merged. No merge or deployment is performed by
this transfer task. The qa SHA remains older; release is not automatically deployed.

## Published unfinished work and recovery

`codex/preserve-asset-2026-12-04` preserves four files above PR #140's original
`31618275` head: the Asset intake, failing-before log, integration-test changes
and a company-lock correction in `postgres-data-store.ts`.

Inspect without changing your checkout:

```bash
git fetch origin
git show origin/codex/preserve-asset-2026-12-04:docs/plans/2026-12-02-asset-qa-intake.md
git diff 31618275531a0c022274b9d8fa497d76d6a2800a origin/codex/preserve-asset-2026-12-04 -- hrms_backend/src
```

Observed defect: a full snapshot locks the assignee before the actor while an
Asset assignment holds the actor and waits for the assignee. Disposable PostgreSQL
logged a deadlock; the corrected reproducer returned HTTP 500 before the fix.
Failed-command custody/version/event/result writes remained absent. The first
test attempt had an incorrect `Available` oracle, corrected to `In Stock` before
the genuine failing-before execution.

The preserved proposed fix acquires the existing company master-assignment lock
after the Asset advisory lock and before actor/assignee rows. Tests were added
for full/scoped-core/auth contention and busy-lock retry. **There is no preserved,
verified passing-after report or final exact-revision approval for this snapshot.**
Do not treat a previously launched process or old green PR CI as its result.

Remaining checks include both transaction start orders, busy lock -> bounded409
with same-key guidance -> release -> exactly-once retry, bootstrap compatibility,
replay/current-role checks, rollback/uncertain commit, pool cleanup, and final
coverage/reviews. Investigate stale company snapshots deliberately: cached
company IDs are not a durable membership fence. No supported transfer journey
defeating the proposed lock was established in the prior source review; a
preference-only SQL reassignment is a simulated authority change and must be
labelled accordingly. Conditional shared-document deletion lock risks remain
separate source concerns, not observed failures or cleared behavior.

`codex/preserve-primary-2026-12-04` retains the former dirty primary checkout's
plans/evidence. Selected useful records were consolidated into release; do not
merge this entire historical tree as current product code.

Other local-only refs/alternatives are indexed under
`qa-artifacts/hrms/consolidation-2026-12-04/`. The owner's private recovery bundle
and per-checkout archives are in
`/home/hexmon/Documents/HRMS-recovery/2026-12-04-consolidation`. They contain local
configuration and database state; transfer them securely only with owner approval,
never upload them to the repository or shared sheet. Two published recovery
branches do not imply every historical local-only ref has been pushed.

## Current open PR inventory

All entries below were queried live for this handoff; none had running checks.
`coverage x2` means ordinary and trusted changed-executable coverage. GitHub's
mergeability is a textual integration signal, not an approval.

| PR | Head | Actual base | State and remaining gate |
| --- | --- | --- | --- |
| [#118](https://github.com/anuragkmr45/HRMS/pull/118) | `b4a23514` | release-01 | Open, conflicts; older Asset prerequisite already in #140 ancestry. Do not merge/count both. |
| [#119](https://github.com/anuragkmr45/HRMS/pull/119) | `1562e24c` | release-01 | Draft, conflicts, coverage x2 fail; discovery evidence, not a product feature. |
| [#121](https://github.com/anuragkmr45/HRMS/pull/121) | `77ce2618` | release-01 | Draft, conflicts, coverage x2 fail; tenant report work unfinished. |
| [#122](https://github.com/anuragkmr45/HRMS/pull/122) | `f76930d9` | release-01 | Draft, conflicts, coverage x2 fail; older Holiday stack overlaps merged #134. |
| [#123](https://github.com/anuragkmr45/HRMS/pull/123) | `8fdaa182` | release-01 | Draft, conflicts, ordinary coverage fails; historical expense authorization. |
| [#124](https://github.com/anuragkmr45/HRMS/pull/124) | `f69c403c` | release-01 | Draft, conflicts, coverage x2 fail; overlaps #123 historical cutover. |
| [#125](https://github.com/anuragkmr45/HRMS/pull/125) | `4e2bf2cf` | release-01 | Draft, conflicts, coverage x2 fail; private R2 prerequisite. |
| [#126](https://github.com/anuragkmr45/HRMS/pull/126) | `b81cff3b` | release-01 | Open, mergeable; documentation ledger, no ordinary/trusted coverage rollup. Compare unique evidence before integration. |
| [#127](https://github.com/anuragkmr45/HRMS/pull/127) | `2e52410f` | sprint-25/r2-s25-001 | Draft; trusted coverage fails; dependent media lifecycle, not release-ready. |
| [#131](https://github.com/anuragkmr45/HRMS/pull/131) | `0b2408d2` | sprint-25/ten-s25-001 | Draft; limited rollup does not prove complete standard gates; tenant ownership after transaction foundation. |
| [#133](https://github.com/anuragkmr45/HRMS/pull/133) | `64770c46` | release-01 | Draft, current standard/trusted checks green; independent final reviews and real Excel/Sheets opening remain. |
| [#136](https://github.com/anuragkmr45/HRMS/pull/136) | `bd7ceea4` | qa | Open; coverage x2 fail; old QA promotion tree needs reconciliation. |
| [#140](https://github.com/anuragkmr45/HRMS/pull/140) | `31618275` | release-01 | Draft, now conflicts; older checks green, reproduced deadlock and recovery fix not covered by those checks. |

See the [machine-readable remote snapshot](../../qa-artifacts/hrms/developer-transfer-2026-12-21/status-snapshot.json) for full SHAs. Reconcile the actual
bases of #127/#131 before eventual release PRs; do not silently claim they already
target release-01. Keep draft prerequisites explicit. Do not close old PRs without
reviewing unique changes and owner agreement.

## Delivery sequence and completion gates

1. Prepare release -> qa promotion using the current release and preserving qa
   history. Reconcile #136, its cumulative coverage and proposed combined tree.
   Already merged Holiday/Admin can reach isolated QA before unfinished Assets.
   Report `Ready to update qa from release-01`; wait for owner merge/deploy approval.
2. Evaluate export #133 as the smallest independent new product candidate.
   Reverify base/head, independent senior/security/database/QA reviews and real
   Microsoft Excel/Google Sheets formula-safe CSV and valid XLSX behavior. No new
   schema/config dependency is currently recorded. Keep row limits/date limits
   and complete UI/API error behavior intact; no green-check-only acceptance.
3. Finish Asset transaction #140 using the published recovery correction,
   reconcile against current release, retest and review. This alone is a prerequisite,
   not the complete tenant-owned Asset feature. Avoid replaying #118 twice.
4. Reconcile ownership #131 after that foundation. #140 uses asset migrations
   0068/0069; #131 carries older prerequisites 0066/0067 and ownership 0068–0073,
   colliding with release and #140. Inspect actual authorized migration ledgers;
   preserve applied checksums, review ownership mapping/operator barriers and use
   a compatible append-only strategy. Test clean install, upgrade, replay, failure,
   restore/recovery, runtime privileges and Company A/B UI custody journeys.
5. Private storage #125 precedes dependent media lifecycle #127. Resolve current
   conflicts/coverage and review real private-object access, upload/finalize,
   replacement/deletion, retry, outbox, Queue/Cron recovery and provider configuration.
   Hosted/provider checks need isolated resources and explicit deployment approval.
6. Reconcile #123/#124 into nonduplicated expense work and #121 reports. Receipt
   access depends on private storage/media; historical ownership and role decisions
   remain mandatory. Do not replay old Asset/Holiday migrations wholesale.
7. Continue every other assigned task from the shared tracker and source backlog:
   tenant/RLS/person/employment/document activation; auth signup/invitations/reset
   and sessions; company defaults/security/settings; calendars/leave/WFH/timesheets;
   projects/helpdesk/EMS/licensing; numbering/audit/workers/caches/capacity;
   email-provider/workflow and payroll requirements. Resolve material owner decisions
   before implementing those branches; refinement alone is not completion.

Asset request fulfillment remains separate BIZ-S25-017: approved fulfillment
must produce real custody atomically before claiming that journey complete.
Public QR field disclosure follows the latest approved owner decisions; rotation
and revocation still need their own contract. Historical payroll belongs to the
original company. Original-employer Finance can finish its own expense; employees
can access own historical expenses; Admin/Auditor detail versus receipt access
must follow the recorded owner decisions. Reports enforce 10,000 rows / 12 months
with explicit rejection, never silent truncation.

## Verification and operation on a new machine

Read root/backend/frontend AGENTS, docs/README, coordinated-delivery, task-tracker,
test-and-qa-completion, credential-register and applicable skills first. The backend
and frontend are separately installed packages. Use frozen lockfiles and supported
ignored local files. Never copy production personal data or secrets into tests.
Use isolated Docker PostgreSQL/Valkey and synthetic A/B companies. Integration
tests reset TEST_DATABASE_URL; prove it is a disposable loopback target first.
Disable frontend mocks for integration/QA. Preserve design tokens/shared controls.

Use focused checks while developing, then applicable full gates on a stable
candidate. Required behavior verification includes meaningful unit/component,
real SQL/cache/worker boundaries, current authorization/tenant denial, concurrency,
rollback/retry and API-backed browser journeys (stale tab, double click, refresh,
back, disconnection, mobile, keyboard and themes as applicable). Require changed
line/decision-branch coverage and independent reviewers at the actual submitted SHA.
Review all applicable adversarial QA categories through the repository checklist.
Missing human UAT, hosted/provider, penetration and load/soak are explicit gaps.

The previous low-disk blocker is historical: this transfer intake observed 71 GiB
free. Recheck capacity before expensive work. Stop/remove only owned disposable
resources after bounded tests; retain evidence. Do not delete other projects,
private archives, source, branches or caches still in use.

## Evidence, tracker and ownership transfer

Holiday evidence is now portable in
`qa-artifacts/hrms/consolidation-2026-12-04/holiday-26a6d400-2026-12-02.md`.
It records the named candidate's checks, browser journeys and limitations.
Consolidation records fresh maintenance checks at the unchanged runtime; those
are not a new full-product acceptance run. Transfer-specific checks are recorded
separately in the verification artifact. No old test result is relabelled current.

The [task snapshot](../../qa-artifacts/hrms/developer-transfer-2026-12-21/sprint-25-task-snapshot-before.csv) preserves every original row, status, estimate and context.
Tracker corrections focus on Remarks/Commit fields for ongoing work and a shared
parent transfer checkpoint. Historical owner names remain until the owner names
the incoming developer. Full original text remains in the snapshot and native
sheet history. The [tracker verification artifact](../../qa-artifacts/hrms/developer-transfer-2026-12-21/tracker-verification.json) records exact changed cells and
saved readback. Verification passed for 24 cells: columns M/N on rows
9, 20, 24, 26, 27, 29, 35, 37, 40, 57, 79 and 138. All other cell values and
formulas across the workbook match the pre-edit export. No status, estimate,
owner or date was changed. The [update record](../../qa-artifacts/hrms/developer-transfer-2026-12-21/tracker-updates.json) retains both original and saved text.
The disconnected Drive plugin did not prevent the existing browser workbook
from accepting edits; native browser paste and a fresh native export provided
saved readback. No replacement workbook was created or imported.

Before starting, the incoming developer should confirm GitHub and tracker access,
read owner decisions, retrieve required secret names from the credential register
and obtain values through approved stores. Do not paste credentials in chat/sheet.
Record their name and accepted scope with the owner, then continue from live state.

Owner controls release-01/qa/main merges and hosted deployment. A complete feature
handoff reports exact SHA/PR, prerequisite order, migration/config/rollback,
passed checks/reviews and what QA can and cannot certify. Continue the remaining
backlog only after preserving this checkpoint and reconciling dependencies.
