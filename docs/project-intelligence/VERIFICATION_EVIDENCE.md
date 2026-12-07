# Verification Evidence

Append-only register. scripts/run-check.sh appends command evidence here;
add manual entries (inspection, runtime probes, screenshots) in the same shape.
Never paste secrets, tokens or personal data. Full logs live under
checkpoints/evidence/ (local).

Levels: REPORTED < INSPECTED < IMPLEMENTED < TESTED < INTEGRATION-VERIFIED
< RUNTIME-VERIFIED < PRODUCTION-VERIFIED. Record the highest level actually reached.

<!-- Entry format:

### EV-YYYYMMDD-HHMMSS
- **Claim:**
- **Evidence type:** command execution | file inspection | runtime probe | CI run | manual
- **Command:** / **Method:**
- **Result:**
- **Timestamp:**
- **Repository state:** branch, commit, tree clean|dirty
- **Agent:**
- **Level achieved:**
- **Full log:**
- **Limitations:**
-->

### EV-20261121-213541
- **Claim:** P1-1 lookmap compiles 17/30 looks and fails the rest closed
- **Evidence type:** command execution
- **Command:** `/Users/kishore/.contentos/venv/bin/python -m pytest tests/test_lookmap.py -q` (cwd: project root)
- **Result:** PASS (exit 0) in 0s
- **Timestamp:** 2026-11-21 21:35:41 IST
- **Repository state:** branch `feat/p1-1-lookmap`, commit `849ea6a`, tree DIRTY (uncommitted changes included in what was tested)
- **Agent:** pi/root
- **Level achieved:** TESTED
- **Full log:** `docs/project-intelligence/checkpoints/evidence/EV-20261121-213541.log` (local, not committed)
- **Limitations:** proves only what this command exercises; see command scope.
- **Matched lines (`passed|failed|error`):**
```
11 passed in 0.04s
```
- **Output tail:**
```
...........                                                              [100%]
11 passed in 0.04s
```

### EV-20261121-213544
- **Claim:** full pytest suite passes at 849ea6a
- **Evidence type:** command execution
- **Command:** `/Users/kishore/.contentos/venv/bin/python -m pytest tests -q` (cwd: project root)
- **Result:** FAILED (exit 1) in 176s
- **Timestamp:** 2026-11-21 21:38:40 IST
- **Repository state:** branch `feat/p1-1-lookmap`, commit `849ea6a`, tree DIRTY (uncommitted changes included in what was tested)
- **Agent:** pi/root
- **Level achieved:** none - check failed
- **Full log:** `docs/project-intelligence/checkpoints/evidence/EV-20261121-213544.log` (local, not committed)
- **Limitations:** proves only what this command exercises; see command scope.
- **Matched lines (`passed|failed|error`):**
```
E           contentos.lang.errors.LangError: [asr_binary_missing] whisper-cli not found (brew install whisper-cpp)
1 failed, 1217 passed, 8 skipped in 176.09s (0:02:56)
```
- **Output tail:**
```
    cmd = [_bin(), "-m", str(model), "-f", str(wav), "-l", language, "-ml", "1", "-sow", "-oj", "-of", str(base), "-np"]
           ^^^^^^
_ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ 

    def _bin():
        from shutil import which
        p = which("whisper-cli", path=f"{BREW}:{os.environ.get('PATH', '')}")
        if not p:
>           raise LangError("whisper-cli not found (brew install whisper-cpp)", code="asr_binary_missing")
E           contentos.lang.errors.LangError: [asr_binary_missing] whisper-cli not found (brew install whisper-cpp)

contentos/lang/asr.py:28: LangError
=========================== short test summary info ============================
FAILED tests/test_lang.py::test_real_hindi_audio_transcribes_with_valid_timestamps_and_mostly_right_text
1 failed, 1217 passed, 8 skipped in 176.09s (0:02:56)
```

### EV-20261121-213848
- **Claim:** the real-Hindi ASR test passes once whisper-cli is on PATH
- **Evidence type:** command execution
- **Command:** `/Users/kishore/.contentos/venv/bin/python -m pytest tests/test_lang.py -q` (cwd: project root)
- **Result:** PASS (exit 0) in 4s
- **Timestamp:** 2026-11-21 21:38:52 IST
- **Repository state:** branch `feat/p1-1-lookmap`, commit `849ea6a`, tree DIRTY (uncommitted changes included in what was tested)
- **Agent:** pi/root
- **Level achieved:** TESTED
- **Full log:** `docs/project-intelligence/checkpoints/evidence/EV-20261121-213848.log` (local, not committed)
- **Limitations:** proves only what this command exercises; see command scope.
- **Matched lines (`passed|failed|error`):**
```
63 passed in 3.46s
```
- **Output tail:**
```
...............................................................          [100%]
63 passed in 3.46s
```

### EV-20261121-214149
- **Claim:** full pytest suite passes (1218 passed, 8 skipped) at 849ea6a
- **Evidence type:** command execution
- **Command:** `/Users/kishore/.contentos/venv/bin/python -m pytest tests -q` (cwd: project root)
- **Result:** PASS (exit 0) in 159s
- **Timestamp:** 2026-11-21 21:44:28 IST
- **Repository state:** branch `feat/p1-1-lookmap`, commit `849ea6a`, tree DIRTY (uncommitted changes included in what was tested)
- **Agent:** pi/root
- **Level achieved:** TESTED
- **Full log:** `docs/project-intelligence/checkpoints/evidence/EV-20261121-214149.log` (local, not committed)
- **Limitations:** proves only what this command exercises; see command scope.
- **Matched lines (`passed|failed|error`):**
```
1218 passed, 8 skipped in 159.30s (0:02:39)
```
- **Output tail:**
```
..............ssssss.................................................... [ 29%]
........................................................................ [ 35%]
........................................................................ [ 41%]
........................................................................ [ 46%]
........................................................................ [ 52%]
........................................................................ [ 58%]
........................................................................ [ 64%]
........................................................................ [ 70%]
........................................................................ [ 76%]
........................................................................ [ 82%]
........................................................................ [ 88%]
......s..........................s...................................... [ 93%]
........................................................................ [ 99%]
..                                                                       [100%]
1218 passed, 8 skipped in 159.30s (0:02:39)
```
