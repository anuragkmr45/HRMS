# Sprint 25 QA integration assessment

## Objective And Success Criteria

Identify the smallest complete UI/API feature to promote through `qa`, reconcile current Sprint 25 PRs and API contracts, preserve the existing theme, and define phased regression gates. Owner request: 2026-11-17. This side conversation does not resume or mutate the main chat goal.

## Scope

- Inspect remote PRs #116–133, release/QA revisions, source, contracts, migrations, UI and existing evidence.
- Run bounded local unit/component and contract checks using installed dependencies and no hosted database.
- Add an evidence-backed phased assessment and regression manifest. Preserve existing worktrees, commits and uncommitted work.
- No branch switching, merge, push, hosted deployment, secret changes or new skill installation.
- Broad product development and full integration/browser acceptance remain phase work, not claims of this assessment.

## Evidence And Decisions

- Remote `release-01`: `b37dfc08f41e9a5bb8d85652ab70e898497405c2`; PR #132 is merged.
- Remote `qa`: `2f5651f3c5ea8164ef98e6047d09d49aff3402a4`; branches diverge (one QA-only merge commit, 144 release-only commits).
- Inspected/tested worktree head `c53ce1c80b495ef6bdd5f1bc44f8aa9520bf0687` has an identical tree to this release revision.
- New local documentation lives in the main checkout; the candidate worktree is preserved.
- The live sheet has not been reconciled in this assessment. Do not derive task/SP completion from PR counts.

## Implementation Steps

| Status | Step | Evidence/notes |
| --- | --- | --- |
| Done | Inspect revisions and all 18 PR dispositions | Assessment table; current GitHub checks queried |
| Done | Trace Holiday, Admin and auth contract/UI boundaries | Assessment source map and gaps |
| Done | Inspect theme and find-skills candidates | Existing product UI skill retained; external design sources evaluated |
| Done | Define phase tasks and applicability-aware regression | Assessment and case matrix |
| Done | Run bounded regression and documentation checks | 602 backend units, 15 frontend tests, typecheck/lint and contract guards passed; isolated DB preflight refused; unrelated whole-checkout doc failures recorded |
| Pending | Execute selected phase implementation and full candidate regression | Requires a reconciled integration tree and disposable running app |

## Test Design And Shared Tracker

- Existing Sprint 25 task IDs retained; proposed phase labels are local planning identifiers, not new sprint tickets or points.
- See `docs/qa/sprint-25-qa-integration-2026-11-17.md` for source, expected outcomes, layers and remaining evidence.
- Pending sheet reconciliation: link phase tasks to existing rows, preserve historical results, publish refined full case bodies and actual candidate SHA after candidate selection. No sheet update or completion claimed here.
- Independent human review remains pending in this side chat; prior PR reviews are historical evidence for their named heads.

## Risks, Compatibility And Recovery

- QA and release diverge; preserve the QA-only history and inspect the proposed combined tree before promotion.
- Open stacked branches reuse migration ordinals now occupied on release. Do not apply an unexamined union of migrations.
- Several green guards do not detect stale copied contract semantics or missing UI controls.
- No runtime change; rollback is removal of this assessment's new documents/reference lines only, preserving other changes.

## Handoff

Assessment is a dated source/CI snapshot, not full-product QA acceptance. Exact commands, results and gaps are in the assessment. No hosted changes were made.
