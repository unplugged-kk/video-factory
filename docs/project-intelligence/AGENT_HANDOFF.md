# Agent Handoff

Overwritten at each checkpoint. Must be readable cold: a new agent with no
memory, no chat history and no access to private notes continues from this file
plus the repository alone.

- **Checkpoint:** ITER-2026-11-21-001
- **Generated:** 2026-11-21 21:50 IST (UTC+0530)
- **Project root / repo:** `/Users/kishore/git/video-factory`, `git@github.com:unplugged-kk/video-factory`
- **Branch / commit / tree:** `feat/p1-1-lookmap` / `849ea6a` / dirty (2 untracked paths)

## 1. What this project is

`video-factory` (`contentos`) is a local-first video pipeline on this Apple Silicon Mac: a topic or a
script goes in, a captioned, QA-checked MP4 comes out, with human approval gates on the way. Python CLI
through `./contentos.sh`. No server, no account, nothing that costs money. Read `AGENTS.md` first: its
section 1 non-negotiables (never publish, never spend, never edit `config/*.yaml` or the gates, never
write media into the repo, never touch git history unless asked) override anything here.

## 2. Where the work stands

Two unpushed commits on top of `main` (`86eeaa2` = `origin/main`):

| Commit | What it does |
|---|---|
| `c391db0` | `contentos/scenekit/lookmap.py` compiles `look/1` presets into scenekit styles; `styles.check_style` extracted; `tests/test_lookmap.py` |
| `849ea6a` | Export trust moves from `manifest.json` to a ledger `renders` attestation written only by the pipeline render stage, `track_b.render` and `contentos job register`; `export.approval_refusal` checks attestation + digest-bound grants + unchanged content on every route; `tests/test_export_security.py` (649 lines) |

`docs/audit/PHASE_1_FINAL_READINESS_REPORT.md` (untracked, 197 lines) is the previous session's verdict:
**production readiness NOT APPROVED.** The two manifest bypasses are closed and independently reviewed,
but four known holes remain in "only approved, unchanged content reaches `ready/`": PF-02 (approve binds
whatever is on disk), PF-05 (swap and restore during a render), PF-22 (out-of-root/remote assets unbound),
PF-23 (MPT b-roll unbound). Publishing is disabled, so none of them can publish anything today.

## 3. Evidence - what was actually run, and by whom

Verified in this session at `849ea6a` (dirty tree):

| Check | Result | Evidence |
|---|---|---|
| `~/.contentos/venv/bin/python -m pytest tests -q` | 1218 passed, 8 skipped, exit 0 | EV-20261121-214149 |
| `... pytest tests/test_lookmap.py -q` | 11 passed | EV-20261121-213541 |
| `... pytest tests/test_lang.py -q` | 63 passed | EV-20261121-213848 |
| `python -m contentos.scenekit.lookmap report` | exit 0, 17 OK / 13 BLOCKED, each with a reason | EV-20261121-213541 + direct run |
| `node --test contentos/adapters/v1/*.test.mjs` | 66 passed, 0 failed | no evidence id (direct run) |
| `./contentos.sh doctor` | hyperframes + ffmpeg PASS; mpt, ollama, contentforge, yt-dlp, YouTube OAuth NOT_INSTALLED | direct run |

Reported by the previous session and NOT re-checked here: the PF-01..PF-29 review table in
`docs/audit/POTATO_FINAL_SECURITY_REVIEW.md`, the `/tmp/vf-smoke` HyperFrames runtime smoke, and the
`ruff` pass. Treat them as REPORTED, not TESTED, until someone re-runs them.

Re-run any claim yourself before building on it: the suite takes ~2:45. Record it with
`bash ~/.pi/agent/skills/project-execution-handoff/scripts/run-check.sh -C . --claim "..." --level TESTED
--agent <you> --match 'passed|failed' -- ~/.contentos/venv/bin/python -m pytest tests -q`.

## 4. Exact state a new agent starts from

```
branch      feat/p1-1-lookmap, no upstream
HEAD        849ea6a044fcdd15cd7d517c736ef0404224e1c6
main        86eeaa2 (== origin/main); HEAD is 2 ahead, 0 behind
dirty       ?? docs/audit/PHASE_1_FINAL_READINESS_REPORT.md
            ?? docs/project-intelligence/   (this checkpoint)
worktrees   /Users/kishore/git/video-factory                         849ea6a [feat/p1-1-lookmap]
            /Users/kishore/.codex/worktrees/ceh-catalog-consumer/... 36bb558 (detached)
            /Users/kishore/git/video-factory-generic                 4eababb [feat/generic-video-system]
```

Pinned and out of bounds: HyperFrames `0.8.114` (`package.json`), `publish.enabled: false`
(`config/youtube.yaml`), `vendor/`, `.claude/skills/hyperframes-*`, `.state/claims/`, `*.publish.json`.

## 5. Commands worth pasting

```
cd /Users/kishore/git/video-factory
git status -sb && git log --oneline -3
~/.contentos/venv/bin/python -m pytest tests -q          # never a bare `pytest`: vendor/ adds ~182 foreign tests
node --test contentos/adapters/v1/*.test.mjs
./contentos.sh doctor
python -m contentos.scenekit.lookmap report
./contentos.sh storage paths --check
```

`contentos.sh` puts `/opt/homebrew/bin` first on purpose: the `/usr/local/bin` ffmpeg/`timeout`/`pgrep`
are x86_64 and die with "Bad CPU type". Use `/usr/bin/pgrep`, not `pgrep`. Run Python through the wrapper
or `~/.contentos/venv/bin/python`.

## 6. Open work, in the order that unblocks the most

1. **OPEN-001 (owner):** PF-02 - make `approve --expect DIGEST` mandatory for SCRIPT and PRODUCTION. This
   changes the documented approval workflow and the Studio flow, so it is not an agent decision.
2. **OPEN-002 (owner):** push, PR, or hold `c391db0` + `849ea6a`. Nothing is on origin.
3. **OPEN-003 (agent, P1):** PF-22 - refuse out-of-root and remote asset references at approve and render
   time. Do this before P1-1 M2: M2 adds textures and external assets and widens exactly this surface.
4. **OPEN-004 (agent, P2):** PF-05 - render from a snapshot copy of the approved content.
5. **OPEN-005 (agent, P2):** `tests/test_lang.py` skipif must also `which whisper-cli`; today a machine
   without whisper-cpp gets a FAIL instead of a skip.
6. **OPEN-008 (agent):** PF-03, PF-07, PF-23, G-05, G-06, G-07 from the readiness report section 6.

Do not start P1-1 M2, do not wire `look:` into the builder, and do not add dependencies for any of these.

## 7. Environment facts learned the hard way

- `whisper-cli` (`/opt/homebrew/bin/whisper-cli` -> whisper.cpp 1.9.5_2) appeared at 21:38 on 2026-11-21.
  Without it the ASR product path raises `asr_binary_missing` honestly, but one test fails instead of skipping.
- `mpt`, `ollama`, `contentforge_gateway`, `yt-dlp`, YouTube OAuth are all NOT_INSTALLED; that is expected,
  not a regression (see `docs/audit/PHASE_1_FINAL_READINESS_REPORT.md` and AGENTS.md section 10).
- CI is `.github/workflows/ci.yml`: `python -m pytest tests -q -rs`, the node adapter tests, and a
  clean-tree assert. It has never run for this branch because the branch has no upstream.

## 8. Rules this handoff assumes you follow

Read `AGENTS.md`. In short: gates are hard stops, never publish, never spend money, never commit/push
unless asked, write media only under `$VIDEO_FACTORY_WORKSPACE`/`$VIDEO_FACTORY_PUBLISH_DIR`, never edit
`config/*.yaml` or the pinned HyperFrames version, and report only what you actually ran.

## 9. Recording rule for the next agent

Append to `EXECUTION_LOG.md` (never edit past entries), overwrite `CURRENT_STATE.md` keeping the
`- **Checkpoint:**` / `- **Generated:**` / `- **Branch:**` / `- **Commit:**` lines intact (snapshot.sh
parses them), and overwrite this file. Record a check through `run-check.sh` so the claim lands in
`VERIFICATION_EVIDENCE.md` with its commit, exit code and decisive lines.
