# Decision Log

Append-only. Supersede a decision with a new entry; mark the old one
"Superseded by DEC-NNN" (the only permitted edit to a past entry).

<!-- Entry format:

## DEC-NNN - <title>
- **Date:**
- **Status:** active | superseded by DEC-NNN
- **Context:**
- **Options considered:**
- **Selected:**
- **Reason:**
- **Trade-offs:**
- **Consequences:**
- **Recorded by:**
-->

## DEC-001 - Treat the invoked-skill-only turn as Report mode, promoted to Checkpoint (no baseline)
- **Date:** 2026-11-21
- **Status:** active
- **Context:** The turn contained the project-execution-handoff skill and repository context but no user
  question. `docs/project-intelligence/` did not exist, so any report would have had no recorded
  boundary and nothing for the next agent to build on.
- **Options considered:** (a) Report only, leaving no artifacts; (b) Checkpoint a fresh baseline now;
  (c) ask the user which they wanted.
- **Selected:** (b).
- **Reason:** the skill says init artifacts only in Checkpoint/Handoff mode, and the working state had
  genuinely moved relative to every recorded source (2 unpushed commits, dirty tree, no baseline), which is
  the stated condition for also writing a checkpoint. Asking first would have spent a turn to reach the
  same place.
- **Trade-offs:** artifacts are written without an explicit request. Everything written is under
  `docs/project-intelligence/` and is untracked, so it is cheap to delete.
- **Consequences:** the next invocation has a real boundary (`849ea6a`, ITER-2026-11-21-001) and can diff
  against it.
- **Recorded by:** pi/root

## DEC-002 - Commit nothing; the repo has 2 unpushed commits and that stays the owner's call
- **Date:** 2026-11-21
- **Status:** active
- **Context:** `feat/p1-1-lookmap` is 2 commits ahead of `main`, has no upstream, and the readiness report
  asks the owner where those commits should go.
- **Options considered:** push the branch, open a PR, or leave it for the owner.
- **Selected:** leave it; record OPEN-002 and say so in the reply.
- **Reason:** AGENTS.md forbids commit/push without being asked, and the skill's safety section forbids
  it as well. The previous session also deliberately left both commits local.
- **Trade-offs:** the work stays only on this Mac and only on this branch.
- **Consequences:** no CI runs, and `origin/main` is 2 commits behind.
- **Recorded by:** pi/root
