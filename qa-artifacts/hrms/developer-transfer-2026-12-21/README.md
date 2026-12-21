# Developer transfer evidence — 2026-12-21

Owner: Anurag Kumar. Scope: documentation, publication of previously committed
source-only recovery work, and verified shared-tracker corrections. This does
not certify new product implementation or a passing Asset correction.

- `status-snapshot.json`: freshly queried PR heads/bases/checks, published remote
  refs and the pre-edit task/SP totals. Reverify before continuing development.
- `sprint-25-task-snapshot-before.csv`: all 140 original task/parent rows, with
  exact native sheet row numbers and all 16 original fields. Historical statuses
  and evidence remain distinguishable from the new dated transfer annotations.
  Dates in this raw value snapshot retain the workbook's numeric date serials;
  use the native sheet for formatted date display. CSV record line endings were
  normalized to LF; all 140 parsed records were compared to the original export.
- `tracker-updates.json`: the 12 prepared M/N ranges, their original text and
  exact new text. Saved values were compared against this record.
- `tracker-verification.json`: Passed, 24 expected/actual changed cells, no
  mismatched targets or unexpected changes anywhere in the workbook's values
  or formulas. Story points, statuses, owners and dates were preserved.

No replacement spreadsheet was created. The existing task tab gid1812876151 was
edited through the browser because no connected Drive tools/document session
were available; the workbook permitted these edits despite its Sign in link.
The first single-cell editing attempts did not save the intended replacement;
the corrected clipboard route was verified against a new complete native export.
Final comparison establishes only the 24 intended cells differ from the original.

Product unit/integration/browser/coverage suites were not rerun for this
documentation-only transfer. Historical checks remain in their original records.
Sensitive-file, link/reference, patch and independent handoff review results
are recorded in `verification.md` after execution.

Private recovery archives, environment files and database state were not uploaded.
Only the existing source/document recovery refs were published:

- `codex/preserve-asset-2026-12-04` at `72ec8d3f3e9bf692f6b21547b8ca7237801aeb17`.
- `codex/preserve-primary-2026-12-04` at `a8a5ae1bc47eeb521b15e0f61dcc107109d2a1f7`.

Both were published without rewriting existing refs. The original Asset
reproduction log retains a trailing blank line documented at consolidation;
the recovery snapshot is intentionally not reformatted or called merge-ready.
