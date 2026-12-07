# Current State

Overwritten (not appended) at the end of each checkpoint. History lives in
EXECUTION_LOG.md. The header fields are parsed by snapshot.sh - keep their format.

- **Checkpoint:** ITER-2026-11-21-001
- **Generated:** 2026-11-21 21:52 IST (UTC+0530)
- **Branch:** feat/p1-1-lookmap
- **Commit:** 849ea6a
- **Working tree:** DIRTY - 2 untracked paths (`docs/audit/PHASE_1_FINAL_READINESS_REPORT.md`,
  `docs/project-intelligence/`); 0 staged, 0 modified tracked files
- **Recorded by:** pi/root (project-execution-handoff skill, Report+Checkpoint)

First recorded baseline. There was no `docs/project-intelligence/` before this entry, so the
history boundary is the git log on this branch (2 commits ahead of `main`/`origin/main` at `86eeaa2`,
nothing pushed). The prior session's own report is `docs/audit/PHASE_1_FINAL_READINESS_REPORT.md`
(untracked, 2026-11-20) and is treated here as REPORTED where it is not independently re-checked.

## Current milestone

Phase 1 of the standalone-readiness plan is code-complete and security-reviewed, but the
readiness report's decision stands: **production readiness NOT APPROVED** (4 known holes in the
"only approved, unchanged content reaches `ready/`" property: PF-02, PF-05, PF-22, PF-23).
P1-1 M2 (lookmap consumed by the composer) is explicitly on hold until PF-22/PF-05 close.

## Active workstreams
| Workstream | Owner / agent | Status | Highest evidence level |
|---|---|---|---|
| Export security (P0-1b, ledger render attestation) | previous session (pi), reviewed by a fresh security-auditor agent | implemented, tested, reviewed | TESTED by me now; INSPECTION-verified by independent review (not re-run) |
| P1-1 M1 lookmap (`contentos/scenekit/lookmap.py`) | previous session | implemented, tested, not wired | TESTED (re-run now) |
| P1-1 M2 (builder consumes a look) | nobody | not started, on hold | - |
| CEH integration (Decision B) | nobody | dossier ready, awaiting owner | REPORTED |

## Completed functionality (verified)
- Export is gated on a ledger `renders` attestation, not on `manifest.json` - TESTED, EV-20261121-213544
  (full suite) and EV-20261121-213848; the 649-line `tests/test_export_security.py` is part of that suite.
- `look/1` presets compile to scenekit styles: `python -m contentos.scenekit.lookmap report` exits 0,
  17 OK / 13 BLOCKED with a named reason each - TESTED, EV-20261121-213541 and the INSPECTED run below.
- ContentForge adapter (`contentos/adapters/v1/*.test.mjs`): 66 passed, 0 failed - TESTED (run by me this
  session, not through run-check.sh, so no evidence id).

## Reported but not independently verified
- PF-01..PF-29 review table in `docs/audit/POTATO_FINAL_SECURITY_REVIEW.md` - reported by the previous
  session's independent reviewer; I did not re-read 676 lines of it or re-run its attack scripts.
- Runtime smoke (HyperFrames render through `./contentos.sh` in `/tmp/vf-smoke`) - reported, that
  workspace is not in the repo and I did not re-run it.
- Node suite and `ruff` results in the previous report - not re-checked by me.

## Partially complete
- P1-1 M1: compiled and tested; `features/style_card.py` and the hardcoded backdrop table still do not
  read a chosen look, so naming a style changes no frame (this matches AGENTS.md section 10).
- Ledger attestation: binds bytes up to export, but PF-05 (swap during render) and PF-07 (old grants
  never superseded) remain open.

## Known defects
- `tests/test_lang.py::test_real_hindi_audio_transcribes_with_valid_timestamps_and_mostly_right_text`
  fails when `/opt/homebrew/bin/whisper-cli` is absent: the skipif guard only checks the model and the
  sample, not the binary. Seen live this session (EV-...213544) and it passed once whisper-cli appeared
  (EV-...213848). Test-only hermeticity gap; the product path fails honestly with
  `asr_binary_missing`.
- PF-02, PF-03, PF-05, PF-07, PF-22, PF-23 open per the readiness report; G-05, G-06, G-07, G-09 open.

## Blockers
- Owner decisions required before more progress on the security chain and on where the two commits go
  (see `docs/audit/PHASE_1_FINAL_READINESS_REPORT.md` section 8).

## Uncommitted changes
- `docs/audit/PHASE_1_FINAL_READINESS_REPORT.md` - previous session, written after `849ea6a` so it could
  name both commits. Intent: record the readiness decision. Not committed (AGENTS.md: no commits unless asked).
- `docs/project-intelligence/` - this checkpoint, created now. Intent: give the next agent a baseline.

## Latest verification
- `~/.contentos/venv/bin/python -m pytest tests/test_lookmap.py -q` - 11 passed - EV-20261121-213541 - 849ea6a (dirty)
- `~/.contentos/venv/bin/python -m pytest tests -q` - FAILED 1/1217/8, cause: whisper-cli missing - EV-20261121-213544 - 849ea6a (dirty)
- `~/.contentos/venv/bin/python -m pytest tests/test_lang.py -q` - 63 passed - EV-20261121-213848 - 849ea6a (dirty)
- `~/.contentos/venv/bin/python -m pytest tests -q` - 1218 passed, 8 skipped, exit 0 - EV-20261121-214149 - 849ea6a (dirty)
- `node --test contentos/adapters/v1/*.test.mjs` - 66 passed - no evidence id (run directly)

## Next recommended actions
1. Owner: decide PF-02 (`--expect` mandatory) and where `c391db0` + `849ea6a` go (push, PR, or hold).
2. Close PF-22 (refuse out-of-root/remote assets) and PF-05 (render from a snapshot copy) before any P1-1 M2 work.
3. Commit `docs/project-intelligence/` and the readiness report so the baseline survives a re-clone.
4. Fix the `test_lang.py` skipif guard to also check `whisper-cli`, so a fresh machine fails honestly with a skip.
