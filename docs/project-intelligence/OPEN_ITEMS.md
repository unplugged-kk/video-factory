# Open Items

One table row per item. Close an item by setting Status to done with the
evidence id; do not delete rows.

| ID | Type | Item | Priority | Depends on | Acceptance criteria | Status | Owner |
|---|---|---|---|---|---|---|---|

<!-- Type: requirement | bug | incomplete | test-gap | security | debt | external | human-decision
     Priority: P0 (blocking) .. P3 (nice to have) -->

| ID | Type | Item | Priority | Depends on | Acceptance criteria | Status | Owner |
|---|---|---|---|---|---|---|---|
| OPEN-001 | human-decision | PF-02: make `approve --expect DIGEST` mandatory for SCRIPT and PRODUCTION | P1 | - | Owner answers yes/no; if yes, CLI + Studio flow changed and docs updated | open | owner |
| OPEN-002 | human-decision | Where `c391db0` + `849ea6a` go: push to origin, PR, or hold | P1 | - | A push or an explicit "hold" recorded in DECISION_LOG | open | owner |
| OPEN-003 | security | PF-22: out-of-root and remote asset references are not bound at approve or render time | P1 | - | Approving or rendering a spec that references an asset outside the project tree is refused, with a test asserting `ready/` unchanged | open | unassigned |
| OPEN-004 | security | PF-05: content can be swapped and restored inside the render window | P2 | - | Render reads from a snapshot copy of the approved content; test drives the swap-and-restore attack | open | unassigned |
| OPEN-005 | test-gap | `tests/test_lang.py::test_real_hindi_audio_...` skipif checks the model and sample but not `whisper-cli`, so it FAILS on a machine without the binary instead of skipping | P2 | - | The skipif also checks `which whisper-cli`; suite is green on a machine without whisper-cpp | open | unassigned |
| OPEN-006 | debt | `docs/project-intelligence/` and `docs/audit/PHASE_1_FINAL_READINESS_REPORT.md` are untracked | P2 | OPEN-002 | Both are committed, so a fresh clone keeps the baseline | open | owner |
| OPEN-007 | incomplete | P1-1 M2: `features/style_card.py` and the backdrop table do not consume a chosen look | P3 | OPEN-003 | A chosen `look/1` id changes real frames, proven by two renders that differ | open | unassigned |
| OPEN-008 | security | PF-03, PF-07, PF-23 and G-05/G-06/G-07 remain open per the readiness report section 6 | P2 | OPEN-001 | Each item closed with a test and an evidence id | open | unassigned |
