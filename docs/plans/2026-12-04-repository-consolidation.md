# Repository consolidation and resource cleanup

Owner: Anurag Kumar. Work date: 2026-12-04.

## Objective and approved scope

Use `~/Desktop/HRMS` as the sole working checkout with the latest release and
reviewed feature code. The owner chose this over integrating unfinished feature
branches. Preserve existing branches, commits, dirty files, plans, QA evidence,
local configuration and database backups. Prepare a local branch and report the
push command; do not push, merge protected branches or deploy during this task.

## Evidence and recovery

- Remote release baseline reverified: `2ecb366d16844ce9b9a240e63723804b5112166f`.
- Reviewed Holiday candidate / PR #134: `26a6d400d12b4e01a9780be65851ed0fd27dac32`.
  Existing CI and independent reviews are historical evidence for that SHA.
- Primary checkout starts at `87618f88`; it has 26 modified and 81 untracked
  files before this plan. Preserve its complete state on a local recovery branch.
- Asset reconciliation starts at `31618275` with two modified source/test files
  and two untracked plan/evidence files. Preserve these without claiming QA pass.
- A private recovery directory outside the repository holds an all-ref Git
  bundle, status/patch manifests and per-checkout file archives. Configuration
  and database archives may contain sensitive data and must never be pushed.
- Archive verification, hashes, resulting branches and cleanup outcomes must
  be recorded before removing checkout folders or Docker data.

## Intended working branch

`codex/consolidate-2026-12-04` will include the reviewed Holiday tree (which
contains the current release baseline), reconcile unique documentation/case
artifacts from the primary checkout, and include the detached Holiday handoff.
Unfinished Asset, tenant ownership, media, storage, reports and expenses stay
on their existing branches and in recovery archives. Their migration collisions
and pending verification must not be hidden by copying their files into runtime.

## Execution and verification ledger

| Step | Status | Evidence |
| --- | --- | --- |
| Inventory refs, dirty work, evidence and Docker contexts | Passed | Read-only comparison completed; current SHAs reverified |
| Private backups and recovery branches | In progress | Verify before removing any worktree |
| Consolidate reviewed runtime and documentation | Pending | No new product feature acceptance implied |
| Source/config, contracts and focused regression | Pending | Record actual commands; no invented full regression |
| Remove redundant checkouts and disposable HRMS Docker resources | Pending | Preserve other projects and tracked Docker configuration |
| Prepare push handoff | Pending | No push or hosted deployment authorized by this handoff |

## Tracker and QA applicability

This is repository maintenance, not completion of a Sprint 25 product task.
Preserve estimates, historical case results and parent statuses. Record only
verified consolidation/cleanup in the tracker when the live workbook can be
accessed. Work-date sprint is not inferred from old Sprint 25 date ranges.
No human UAT, hosted verification, penetration or load/soak claim is made.

## Recovery and limitations

Restore branches from the verified bundle and files from the matching private
archive. Git history and archives preserve superseded candidates; they do not
make incompatible migration sequences safe to combine. The primary `.git`
directory remains authoritative. Local environment files and existing backups
remain private. Required product gates still control later release/QA promotion.
