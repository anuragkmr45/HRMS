# Asset QA increment intake — 2026-12-02

Owner: Anurag Kumar. Read-only intake while Holiday PR #134 verification runs.
Initial intake was read-only. The continuation below authorizes only the
existing PR #140 concurrency correction and isolated local verification; no
deployment or protected-branch merge is permitted.

## Verified source and CI

- PR #140: `31618275531a0c022274b9d8fa497d76d6a2800a`, targets release-01.
- Current release: `2ecb366d16844ce9b9a240e63723804b5112166f`.
- Repository, backend, frontend, standard coverage and trusted coverage checks
  passed at #140's recorded head. This is historical execution evidence at that
  SHA, not manual QA acceptance or independent source approval.
- Reviewer `/root/asset_next_increment_intake` inspected the UI/API/transaction
  path without editing, executing tests or changing external state.

## Delivery dependencies

1. PR #140 reconciles #118's transaction implementation with release-01; #118
   is already in its ancestry. Do not count or merge both as independent work.
2. Reconcile tenant ownership PR #131 after the transaction prerequisite and
   migration-ledger investigation. Its old #118-based tree cannot merge intact.
3. Verify the combined Company A/B inventory create, assign, Employee My Assets
   acknowledgement and return journey, including recovery-view denial.
4. Obtain final independent senior/security/database/QA review and real-browser
   evidence before proposing the complete Asset feature for isolated QA.

## Migration collision

#140 adds 0068_asset_transaction_fence.sql and
0069_asset_recovery_assignment_identity.sql. #131 still carries those prior
prerequisites as 0066/0067, which conflict with release's attendance/signup
migrations. Its ownership sequence 0068–0073 also collides with #140's 0068/0069.

Preserve applied files and checksums. Inspect actual authorized ledgers before
choosing renumbering of unpublished files or append-only compatibility. Do not
invent company ownership to bypass ownership mapping/operator approval barriers.

## Remaining product and verification limits

- #140 supplies atomic command/result/outbox persistence, current authority
  checks before replay disclosure, consistent reads, client retry intent keys
  and assignment-bound recovery evidence. It is not complete tenant ownership.
- Request fulfillment is excluded from the proposed certified journey: the UI
  disables mark-fulfilled and direct API custody/assignment semantics remain
  the separate BIZ-S25-017 issue.
- Required combined checks include tenant/role denial, transfer/history,
  session changes, replay, concurrent custody transitions, rollback/restart,
  clean install/upgrade/failure/restore and operator mapping barriers.
- Verify runtime DB privileges cannot bypass row-write fencing through DDL or
  TRUNCATE. Green command tests do not establish that deployment configuration.
- Real API-backed browser journeys remain pending; HTTP/SQL scripts are not a
  substitute. QR-token privacy, command-result retention and request fulfillment
  retain their separate known blockers.
- Inventory UI currently reads only the first 100 assets; document/audit detail
  views are explicitly unavailable through the API view.

No task completion or new story points are claimed. Shared tracker update is
pending a connected Google Drive/Sheets session. Preserve existing Sprint 25
IDs and estimates when reconciling this intake.

## Independent source review finding — pending reproduction

Reviewer `/root/asset_next_increment_intake` examined #140 at 31618275.
P2 availability risk: `assetCommand` locks actor authority before its assignee
(`postgres-data-store.ts` around 709–747), whereas `flushCore` writes all users
before roles (around 4105–4125). A full flush paused after writing the assignee
but before the actor can hold the assignee while assignment holds the actor;
each then waits for the other row. The asset-command advisory lock is not
acquired by full flush, and the master-assignment advisory locks used by flush
are not acquired by assetCommand. The asset DML marker does not fence user rows.

Existing full-flush concurrency regression starts the command after the flush
has reached role writes; it therefore misses this adverse row ordering. This
is a source-derived risk, not an observed deadlock. Add a deterministic barrier
reproducer on disposable PostgreSQL before choosing the smallest consistent
user-row lock ordering or shared coordination correction. Expect a bounded,
honest failure/retry or safe serialization, with no partial asset/outbox/result
effects and no cross-company disclosure. Do not weaken transaction checks or
claim data loss from source analysis alone. Keep this disposition open before
recommending #140 for integration.

## Execution ledger — continuation

- Live remote reverified 2026-12-02: release-01 `2ecb366d16844ce9b9a240e63723804b5112166f`,
  qa `2f5651f3c5ea8164ef98e6047d09d49aff3402a4`; #140 remains at `31618275`.
- Existing worktree/branch reused. Untracked intake document preserved.
- Implementer: `/root/asset_lock_reproducer`, initially test-only; lead owns
  Docker, execution, Git and tracker. Separate final reviewers remain required.
- Previous goal turn made progress by removing confirmed-unused build caches.
- Local PostgreSQL uses a capped 512 MiB tmpfs data mount, 768 MiB memory limit;
  dedicated loopback Valkey uses 64 MiB. No other project containers are touched.
- Cleanup: finish bounded tests, remove only `hrms-pr140-repro-pg` and
  `hrms-pr140-repro-valkey`; retain sanitized reports and all source/evidence.
- Reproducer executed against unchanged production source `31618275`: first
  run exposed an incorrect test oracle (`Available` versus actual `In Stock`),
  corrected using `AssetStatuses`. Second run failed with actual HTTP 500
  instead of 200, and PostgreSQL logged a deadlock between the assignee share
  lock and actor upsert. Durable failed-command effects were all absent.
  Raw second-run output: `hrms_backend/docs/qa/runs/2026-12-02-asset-lock-order/red-before.txt`.
- Chosen correction after implementer and independent source analysis: retain
  asset advisory lock, then acquire existing company master-assignment lock
  before actor/assignee rows. Full/core/auth/bootstrap user writers already
  acquire this lock before user rows; seed already uses asset-to-master order.
  Same-company core/master writes may wait through the asset transaction.
  No schema, API or frontend contract change is intended.
- Conditional separate risk: direct document deletion updates users outside
  this master lock. A cycle would require a document shared across multiple
  profiles or profile/logo contexts; no supported user journey producing that
  state has been established. Keep this explicit rather than claim global
  application deadlock clearance from the demonstrated fix.
- PR #140 returned to draft while this reproduced defect and required
  verification/reviews are open. Old green CI is historical at `31618275`.

## Pending full tracker cases — TEN-S25-001 / PR #140

Owner for every case: Anurag Kumar. Priority: P2 availability. Oracle:
transactional atomicity/current-authority invariants in root/backend AGENTS
and the approved test/QA completion contract. Layer: real PostgreSQL integration.
Initial status for these newly refined cases: **Not Tested**. No new estimates.
Publication pending the existing shared workbook connection; these are local
pending rows, not a claim that Google Sheets was updated.

### AST-LOCK-01 — assignment against adverse full-flush row ordering

Actor: synthetic Company A Asset Manager A; assignee: active Company A employee B.
Precondition: one available asset at version V; no command result for key K.
Start a full snapshot flush and pause after its write locks B but before it
locks A. Start A's assignment of the asset to B with version V and key K.
Observe the actual blocked transaction, then resume the flush. Expect bounded
safe serialization or the documented retryable conflict, never an unhandled
deadlock/500. If the command succeeds, asset is assigned to B at V+1 and exactly
one assignment, command result and corresponding event exist. A rejected
command leaves no partial asset, assignment, audit/outbox or result writes.
Forbidden: stale actor authority, cross-company access or duplicate custody.
Retain failing-before/passing-after command output and actual source revision.

### AST-LOCK-02 — neighboring full flush versus create authority order

Actor: current Company A Asset Manager. Pause full flush at its role write,
issue an asset create with unique code/key, then release the flush. Expect
safe serialization, one created asset and one durable result, with no
deadlock. Preserve the existing regression and update only its observation
barrier if the corrected coordination point legitimately changes.

### AST-LOCK-03 — rollback and authority/replay preservation

Using synthetic Company A/B actors, execute the existing rollback, role
revocation, replay, conflicting key, concurrent assignment and lock-timeout
cases after the correction. Expect current SQL authority before disclosure,
no foreign-company access, exactly-once durable effects, rollback on failure
and bounded retry using the same key. Capture actual test titles/counts;
this case grouping does not replace the existing individual assertions or
changed-branch inventory. Browser and combined tenant-ownership gates remain
separate and unexecuted until explicitly recorded.

### AST-LOCK-04 — timeout while acquiring the new company coordination lock

Actor: current Company A Asset Manager. Hold Company's existing
master-assignment advisory lock in a separate real transaction, then issue
a fresh asset command with a unique key. Expect the configured bounded wait
to return 409 with same-key retry guidance and no asset, assignment, event
or command-result writes. Release the blocking transaction and retry the
same request/key; expect success exactly once and a usable connection pool.
Forbidden: leaked global asset lock, success cached before commit, or
duplicate durable effects. Layer: PostgreSQL integration. Initial status:
**Not Tested**. Owner: Anurag Kumar. Oracle: existing lock-timeout API contract
and transaction atomicity/retry invariant, not a newly invented business rule.
