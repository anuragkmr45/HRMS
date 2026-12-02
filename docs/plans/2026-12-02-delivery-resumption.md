# Delivery resumption checkpoint — 2026-12-02

Owner: Anurag Kumar. Existing Sprint 25 work remains assigned to its original
branches and PRs. This checkpoint does not change completion status.

## Verified current state

- Workspace shell directory `/home/hexmon/Documents/ChatGPT/HRMS` is an empty
  Git repository; actual product worktrees remain under Desktop.
- Holiday fixes: local branch `sprint-25/ten-s25-016-holiday-contract-sync`
  at `eb2ffaa011bbc5056b1c98364eddcf4f13c848fa`, with PR #134 still at
  `18e0815c46d4964cd799348cd9887944c0936175` remotely.
- PR #134 checks passed at that older remote revision; they do not certify the
  local review fixes. Final local coverage output/status is absent following
  interruption and subsequent elapsed time. No old coverage process is alive.
- Live remote release-01: `2ecb366d16844ce9b9a240e63723804b5112166f`.
- Live remote qa: `2f5651f3c5ea8164ef98e6047d09d49aff3402a4`.
- QA promotion PR #136 remains open at
  `bd7ceea43e0fc5aab412cf9e5eeee219aa2114fe`; both coverage checks failed.
  Repository/backend/frontend checks passed. Promotion is not ready.
- Main checkout contains extensive pre-existing modified and untracked work;
  all was preserved. Task worktrees and commits were preserved.

## Machine capacity and cleanup

Initial filesystem check: 404 MB available, root filesystem 100% used;
2.0 GiB available RAM and 3.5 GiB used swap. No heavy HRMS test was running.

Removed the four stopped disposable `hrms-pr134-{gate,coverage}-{pg,valkey}`
containers, including their anonymous test volumes. These contain synthetic
test data and can be recreated. Removed ignored generated Holiday Vercel
output and Vite caches in the main and Admin UI checkouts. No source,
dependencies, QA evidence, branch, commit or other-project container removed.
After cleanup: 711 MB free disk and about 2.1 GiB available RAM.

Other-project services are actively running and about 11 GB is in the user's
Trash, consisting of DARSHAN archives. Neither is in the HRMS cleanup scope.
Do not empty that Trash or stop those services without explicit authorization.

## Next actions

1. Recover sufficient disk capacity before starting builds or disposable DBs.
   Required coverage creates a temporary checkout, reports and DB state; 711 MB
   is insufficient headroom. Avoid another automatic full-suite restart.
2. Reverify local Holiday committed tree and required semantic/config checks,
   then execute one recorded bounded coverage run with adequate resources.
3. Obtain independent senior/security/database/QA review at the final revision,
   push the existing branch, and verify new CI. Keep task incomplete meanwhile.
4. Reconcile PR #136's coverage failures and promotion tree separately; retain
   owner merge and hosted deployment checkpoints.
5. Reconcile shared task/test-case sheet with verified evidence when accessible.

No merge, deployment, hosted configuration change or Completed tracker status
was made during resumption.

## Follow-up review and focused execution

- Independent reviewer `/root/holiday_resume_review` inspected
  `18e0815c..eb2ffaa0` read-only. It found a semantic-validator bypass: a
  commented fingerprint key or seed-service `APP_ENV: local` override can pass
  the textual contract. Required correction: validate the effective migration
  service environment and regress both mutations. The subsequent correction
  resolves Compose aliases/overrides through `docker compose config` with
  interpolation, env-file resolution and path resolution disabled. It checks
  the migration service's effective APP_ENV and fingerprint expressions.
  Both bypass regressions failed before the fix and pass afterward; actual
  QA Compose also passes the new contract. Independent re-review is pending.
- The reviewer also found that Compose test fixtures inherit an exported
  `HRMS_QA_SEED_DATABASE_FINGERPRINT`, potentially exposing it in assertion
  diffs. The test environment now removes that key and restores its original
  state after each case. A synthetic exported-value regression confirms local
  and QA-example fixture results. Focused Compose suite: 7/7 passed on
  2026-12-02; correction is uncommitted and needs final revision review.
- Semantic Holiday operational test: 1/1 passed before that test-only edit;
  the independent bypass finding demonstrates that this passing test is
  insufficient to close the validator requirement.
- Downloaded both PR #136 coverage job logs through GitHub API. Both report
  4,979/5,549 lines, 1,058/1,128 branches and 30 unresolved dispositions. The
  existing cumulative-coverage worktree/plan already tracks their remediation;
  do not duplicate that work or rerun the unchanged promotion expecting green.
- Additional reviewer test gaps: settle the new-year query after opening an
  old-year draft, and exercise concurrent built-in role deactivation against
  the new role lock. Final browser/database/coverage verification remains open.
  The settled-year assertion is now implemented; Holiday components pass 22/22.
  Concurrent role deactivation still requires the disposable database suite.

### Pending shared-case additions (existing Holiday/QA task; no new estimate)

Owner Anurag Kumar; environment isolated local source/Compose parser; priority
P1. These bodies remain unpublished in the shared workbook.

- QAI-H07: Given the QA Compose fixture, comment out the migration service's
  fingerprint mapping while retaining its spelling in a comment. Run semantic
  validation. Expect a fingerprint rejection; no container or database starts.
- QAI-H08: Given inherited `${APP_ENV:-local}`, override only the migration
  service with local or production mode. Run semantic validation. Expect a
  hosted-QA-mode rejection. The valid inherited environment must still pass.
- QAI-H09: Export a synthetic fingerprint in the test process, render both the
  local and QA-example Compose fixtures. Expect the local empty fixture value
  and QA-example placeholder respectively; ambient value must never affect
  assertions. Test cleanup restores the original process environment.
- QAI-H10: Open a December holiday edit, navigate the route to January while
  data is loading, then settle the January query. Expect Save disabled and the
  year-change recovery alert in both states, with no mutation request.

Focused outcomes on the working tree: H07/H08 semantic case passed, H09 within
7/7 Compose tests passed, H10 within 22/22 component tests passed. No full
coverage, hosted execution or human acceptance is claimed for these changes.

The complete validator regression suite passed 83/83 in 51.4 seconds after
the effective-Compose correction. Sensitive-file guard, diff integrity and
frontend test formatting checks also passed. This does not replace the full
application coverage gate or final independent review.

## QA recovery follow-up

Independent QA reviewer `/root/holiday_candidate_qa_4ab8` found a misleading
removed-holiday oracle at revision 4ab8dbaf: a stale-version conflict whose
refresh no longer contained the row still enabled Save and claimed a latest
version was loaded. The revised regression failed before the correction.
The form now preserves the draft, explicitly reports removal/unavailability,
disables submission of that ID and lets Cancel return to the calendar. It
does not recreate the missing holiday. Holiday components pass 22/22, focused
lint passes with existing fast-refresh warnings, and both package typechecks
pass. Final revision review and real-browser execution remain pending.

Pending case QAI-H11 (P1, owner Anurag Kumar): edit a versioned holiday;
receive stale-version 409; refresh returns no matching row. Expect preserved
fields, removed/unavailable alert, disabled Save, exactly one attempted
mutation, and no claim that a latest version was loaded. Cancel and reopen
Add: unavailable state cleared; no old-ID retry or implicit recreation.
Component execution passed; shared publication and real API browser result
remain pending.

Added the built-in-role deactivation variant to the existing PostgreSQL
authorization-lock case: while seeding holds its transaction, concurrent
`core.roles` deactivation must time out with 55P03 and leave role state active
after rollback. This case is Not Tested until disposable PostgreSQL or new CI
executes it. Do not count its presence as a passed database check.

PR #134 was made draft and pushed at 4ab8dbaf. Repository and frontend CI
passed. Backend and trusted coverage jobs were confirmed in progress on
2026-12-02. Standard coverage job 143316065143 failed during container setup
because port 56380 was occupied, before any test execution. GitHub rejected
its retry while workflow 46839462190 remained in progress; retry once after
the workflow finishes. Those runs do not certify this follow-up change.

### Direct not-found recovery

Senior/security review at 0de2d320 confirmed deletion before Save yields HTTP
404 directly. Unavailable recovery now also handles an existing-edit ApiError
404, even when refetch contains stale matching data. Its component case failed
before the fix; the revised suite passes 23/23. Both 404 and 409 cases now
close/reopen Add, submit it and assert a fresh ID without expected_version.

Pending shared case QAI-H12 (P1, owner Anurag Kumar): remove an opened holiday
before Save; return 404 with no stale-version reason and stale matching data
on refresh. Expect preserved draft, unavailable alert, disabled Save and no
second old-ID mutation. Cancel/reopen Add explicitly submits a fresh ID without
a version. Component case passed; real PostgreSQL/browser execution and shared
publication remain pending. Prior 0de2d320 CI does not certify this correction.

### Coverage result and focused correction at ab437356

Standard coverage job 143324912784 completed with 301/305 changed executable
lines, 65/70 branches and zero unmeasured paths. Missing paths were the
unavailable/year-change returns inside the private Save callback (lines162–164)
and validator fallback/parse-error/production-rejection paths. No application
test failure was reported by that job.

Save is called only by its button, whose disabled conditions already prevent
those invocations. Removed these redundant callback checks; the actual disabled
states and their user-visible regression assertions remain unchanged, as do
backend authorization/version enforcement and submission-in-flight protection.
Added semantic regressions for missing migration service, malformed YAML and
production mode in the local Compose contract. Focused semantic test and all
23 Holiday component tests pass. Full changed coverage still needs a fresh
revision run and independent review of this disposition.
