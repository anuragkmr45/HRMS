# Consolidation evidence — 2026-12-04

This maintenance checkpoint uses reviewed runtime `26a6d400d12b4e01a9780be65851ed0fd27dac32`
and its release ancestor `2ecb366d16844ce9b9a240e63723804b5112166f`.
Owner: Anurag Kumar. It is not acceptance of unfinished Sprint 25 features.

- `holiday-26a6d400-2026-12-02.md` preserves the previously separate local
  Holiday verification handoff with its original date and exact source SHA.
- `primary-historical/` preserves the longer primary-checkout delivery ledger
  and its risk/test/traceability CSV versions. The 482 case records are split
  into three `05_TEST_CASES.part-*.csv` files, each retaining the header and
  complete CSV records so the sensitive-file guard can inspect every part.
  These are historical snapshots,
  not replacements for current cases or evidence of execution. CSV line endings
  were normalized for Git; original bytes remain in the private file archive.
  References inside these copied historical files retain their original context.
- `preserved-refs.tsv` records branch/ref identities after preservation commits
  and before the final consolidation commit (whose SHA is in the handoff).
  All original branch heads remain retained in the shared Git repository.
- `local-only-commits.txt` lists commits not reachable from fetched remote refs
  at this checkpoint. Some are superseded or overlap; do not merge them blindly.

Private recovery archives are stored outside the repository under the owner's
Documents/HRMS-recovery directory. They include environment files and database
state and must never be uploaded to GitHub. The verified Git bundle restores
all refs; per-checkout archives restore files without downloaded dependencies.

Preservation commits:

- `a8a5ae1bc47eeb521b15e0f61dcc107109d2a1f7` — primary plans and QA evidence.
- `72ec8d3f3e9bf692f6b21547b8ca7237801aeb17` — unfinished Asset lock change,
  test and reproduction evidence. This is a recovery snapshot, not a passed fix.

An abandoned pre-existing cherry-pick sequencer was archived and cleared with
`git cherry-pick --quit`. The primary snapshot initially landed on its original
branch because that sequencer blocked switching; it was retained on the recovery
branch and the original `sprint-25/saas-s25-001` pointer restored to `87618f88`.
The raw Asset reproduction log retains its original trailing blank line in the
recovery commit; no source or test behavior was altered to format the log.

No protected-branch merge, GitHub push or hosted deployment is performed by this
maintenance checkpoint. Remaining product checks and owner merge order continue
to apply. See the [plan](../../../docs/plans/2026-12-04-repository-consolidation.md)
for actual cleanup and validation outcomes.

## Restore recipe

Use a fresh destination, never overlay an active checkout. Replace the two
example absolute paths with the private recovery directory and a new destination.
The verified preservation bundle already contains the Asset working-state commit:

```bash
git clone --branch codex/preserve-asset-2026-12-04 /absolute/recovery/all-refs-with-preservation.bundle /absolute/new-HRMS-restore
tar -xzf /absolute/recovery/HRMS-asset-reconcile-s25-001-files.tar.gz -C /absolute/new-HRMS-restore
git -C /absolute/new-HRMS-restore status --short
```

The file overlay restores ignored local configuration as well as the original
working files. Archives intentionally omit `.git` and downloaded dependencies;
the clone supplies Git metadata. Use `codex/preserve-primary-2026-12-04` and
`HRMS-files.tar.gz` instead for the original primary working state. Never add
the restored environment files or database dumps to Git. The final bundle also
includes the consolidation branch and remains outside the tracked repository.
