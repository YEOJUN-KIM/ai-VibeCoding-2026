# FOLIO UI safety WIP handoff (2026-12-06)

Status: **WIP checkpoint. Not approved, not merged, not live.** Do not merge to main or PR13 and do not deploy from this branch.

## Branch base
- Branch: `wip/folio-ui-safety-handoff-20261206`
- Base: `8b0cd96b5ce11d7c3c7e95801878d48a0323c354` (tip of `feat/folio-paper-simplify-01`)
- Changes: 5 modified and 2 new files under `auto_trader/static/`, `scripts/`, `tests/` (other candidate files were byte-identical to base apart from line endings and are not included), plus this document.

## Verification state
- Checkpoint is **unverified against a database**. No real app/DB integration run happened.
- Candidate UI was confirmed by the user (visual confirmation only).
- Past reports (not re-run when this branch was created): JS tests 68/68 in `tests/test_folio_emergency_race.js`, 22 `tests/test_*.js` files all exit 0, and an independent review (5 rounds, last round "no blocking findings"). Treat these as historical claims, not a gate.
- Python baseline: 213 FAIL/ERROR on the base HEAD and the same on the candidate (one fewer after the test update below). All were environmental ("POSTGRES_DB is not an isolated test database", missing DB). No new failures were attributable to the change.
- Candidate-side defects found and fixed in `auto_trader/static/paper-mvp.js` (emergency-stop latch/status race handling): checked_at regression, applied-issue moving backwards, stale GET clearing the latch, early Start release after a refused mutation, non-latched reply clearing the latch, clock-rollback refusals, neutral refusal text.

## Test change needing review
`tests/test_paper_simplify02.py` replaces the assertion `assertIn('id="prepare"', html)` with `assertNotIn` plus a no-handler regex. Reason: the `prepare` control was removed deliberately by the earlier UI04 change (single existing default PAPER account), so the old assertion was stale and the new one reflects the new contract. This was **not** in the originally approved test list. It is preserved for review and is **not** an approved final test.

## Residual risks
DB-failure unsaved latch across restart, multi-process, rollback, real broker, server-side checked_at monotonicity; a non-latched reply after clock rollback stays refused (fail closed).

## Next gate: school environment
Run only against a synthetic test DB (name prefix `folio_mvp_test_`), never an operational DB. No operational credentials in the repo.
```
git fetch origin
git checkout wip/folio-ui-safety-handoff-20261206   # or: git switch -c wip/folio-ui-safety-handoff-20261206 origin/wip/folio-ui-safety-handoff-20261206
for f in tests/test_*.js; do node "$f" || echo "FAIL $f"; done
node tests/test_folio_emergency_race.js
python scripts/build_paper_mvp_page.py   # regenerates auto_trader/static/paper-mvp.html; git diff must then show no change
python -m unittest tests.test_paper_simplify02 tests.test_paper_simplify_page tests.test_paper_mvp_page tests.test_paper_app_ui01
```
Then, with the synthetic DB configured in the school environment, run the app and exercise emergency-stop, reset, Start gating and settings save end to end before any merge decision.
