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
| Private backups and recovery branches | Passed | Git bundles verified; eight file archives compared against original files and checksummed; snapshots a8a5ae1b and 72ec8d3f |
| Consolidate reviewed runtime and documentation | Passed | Reviewed runtime unchanged from 26a6d400; missing documentation restored, divergent cases retained as historical snapshots |
| Source/config, contracts and focused regression | Passed for consolidation scope | Runtime diff from 26a6d400 empty; backend lint/typecheck/build and 690/690 units passed; frontend lint/typecheck/build and 70/70 units/components passed; three API guards passed |
| Remove redundant checkouts and disposable HRMS Docker resources | Passed | Seven clean worktrees removed after preservation; six stopped HRMS containers, four archived volumes, one unused network and two unused image tags removed |
| Prepare push handoff | Local commit/review checkpoint | Push command supplied after final commit/review; no push or hosted deployment performed |

## Tracker and QA applicability

This is repository maintenance, not completion of a Sprint 25 product task.
Preserve estimates, historical case results and parent statuses. Record only
verified consolidation/cleanup in the tracker when the live workbook can be
accessed. Work-date sprint is not inferred from old Sprint 25 date ranges.
No human UAT, hosted verification, penetration or load/soak claim is made.
No connected Sheets document session was available at this checkpoint; no
shared tracker update or task completion is claimed. Pending publication is a
maintenance entry with owner Anurag Kumar, actual work date 2026-12-04,
preservation/consolidation commits, verified resource counts and this evidence
index; existing Sprint 25 feature statuses and story points remain unchanged.

## Recovery and limitations

Restore branches from the verified bundle and files from the matching private
archive. Git history and archives preserve superseded candidates; they do not
make incompatible migration sequences safe to combine. The primary `.git`
directory remains authoritative. Local environment files and existing backups
remain private. Required product gates still control later release/QA promotion.

The removed Docker volumes were copied read-only into private tar archives and
their archive streams checked before removal; a database restore was not tested
by this maintenance task. Shared Valkey images and all non-HRMS containers and
volumes were retained. Both Docker contexts have mixed build caches with no
HRMS/Hawkaii identifier in the cache descriptions; these unattributed shared
caches were retained. Tracked Dockerfiles, Compose files and deployment source
remain intact. A 443 MB package-download cache was moved to recoverable Trash.
Generated coverage/test-result artifacts were archived before worktree removal.

Additional maintenance checks passed: sensitive-file guard; agent setup and 101
documentation references; preserved-case CSV equality (482 records); all 186
original Git refs unchanged; initial and preservation Git bundles verified.
The backend unit run used `/dev/null` as its environment-file target and cleared
database/cache/provider variables, avoiding hosted connections. Test execution
logs remain in the private recovery directory. No new database/browser/coverage
run is claimed: executable source and migrations are unchanged from the reviewed
Holiday candidate; the fresh checks here assess checkout consolidation.

Commands executed on the consolidated runtime tree:

- `pnpm install --frozen-lockfile --offline` in each package (frontend required
  `CI=true` to permit replacing its old generated modules directory).
- Backend: `pnpm lint`, `pnpm typecheck`, `pnpm test:unit` (54 files, 690 tests),
  and `pnpm build` — Passed. The unit command used the isolated environment
  described above. No database server was provisioned or required for this run.
- Frontend: `pnpm lint`, `pnpm typecheck`, `pnpm test:unit` (6 files, 70 tests),
  `pnpm api:implemented-route-guard`, `pnpm api:frontend-contract:route-coverage`,
  `pnpm api:production-config-guard` — Passed. Contract checks mapped 89 routes
  across 15 groups and scanned 88 domain files against 240 API paths.
- Frontend `pnpm build` with `VITE_API_ENABLED=true`,
  `VITE_API_MOCK_FALLBACK=false` and a loopback API URL — Passed. This establishes
  compilation, not a running API/browser journey. Existing bundle warnings were
  emitted; no unrelated dependency or product change was made.
- `./scripts/agent/verify-change.sh --plan --base HEAD` then
  `./scripts/agent/verify-change.sh --base HEAD` — Passed for documentation and
  repository-integrity changes relative to the unchanged reviewed runtime.
- Final generated build outputs are moved to recoverable Trash after verification;
  installed dependencies remain ready for development. Environment files and
  database backups remain private and untouched in the canonical checkout.

Independent reviewer `/root/consolidation_review` found no blocking issue in the
pre-commit maintenance documents, confirmed unchanged runtime and the single
worktree, and requested a concrete restore recipe. That recipe is included in
the consolidated evidence index. Final committed revision review is recorded
in the handoff; this does not certify the unfinished product backlog.

The standalone Documents/ChatGPT/HRMS application workspace remains as the
current chat's small evidence directory; it is not an additional product-code
checkout. Its Holiday handoff was copied into the consolidated evidence index.
