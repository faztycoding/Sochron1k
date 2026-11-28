# Handoff — PLAN-004 (R1 roadmap and the S1 decision sheet)

Branch `chore/PLAN-004-r1-roadmap`, documents only. Base `3ae136b`: main `f952f6d` plus the 13:3x checkpoint of 2026-11-19, which was only on `chore/ENV-001-vps-acquisition-host`. Claude Code wrote this on 2026-11-28 on the old Windows PC.

## Commits
| Commit | What |
|---|---|
| `2dfddcd` | The draft exactly as the r1 pre-review saw it. |
| `baf1b26` | `docs/reviews/PLAN-004-r1.md`: 56 raw findings merged into F1–F34. |
| `22c91db` | Fixes for F1–F34, except F16, which is this handoff. |
| the commit that adds this text | This handoff with the check results (F7, F16). |

## Where and why this was done on the old Windows PC
- The owner opened a Claude session on the old Windows PC. Its clone was last fetched on 2026-11-05.
- D-023 item 2 and line 30 of CLAUDE.md on main say no agent session runs on that PC. The stale CLAUDE.md in that clone did not say so, so the session only learned the rule after `git fetch`.
- The owner was told. In the same session they then gave two orders, quoted here as typed:
  - "ตรวจให้ครบเซ็จพร้อมคอมมิทและบันทึดก" (check everything, finish, commit and record);
  - later, "เสรจละก้บอกทำเรื่อยๆเลยห้ามหยุดจนกว่าจะเสร็๗" (keep going without stopping until it is done, then tell me).
- Neither order mentions push. The push of this branch rests on D-006, and D-006 does not lift D-023 item 2.
- The deviation is recorded in PROGRESS.md under "Process deviations" 2026-11-28. The owner acknowledges it in item A6 of the S1 sheet.
- All further work happens on the Mac. No agent session may run on the old PC again.

## What the session did
1. **Read-only survey on the stale clone.**
   - 12 subagents covered:
     - the path to ENV-1 and R1;
     - code quality;
     - review economics;
     - controls;
     - unknowns;
     - follow-ups;
     - PROGRESS against git.
   - Then 9 adversarial verifiers and 3 plan agents worked on the results.
   - Nothing was written to the repo during the survey.
2. **Mistake on the stale clone.** The session committed `1ac3cb3`, which changes only PROGRESS, and pushed it to `feat/ENV-002-research-host-separation`.
   - ENV-002 v2.6 line 3 freezes that branch.
   - The commit's content is stale: it says no PR or CI exists, and it plans D-023–D-025, numbers main already uses.
   - It also uses PLAN-004, SPIKE-003 and "D-026 ขึ้นไป" with numbering that differs from this branch.
3. **Re-verification against main.** After `git fetch`, 3 verifiers re-checked the survey findings against `origin/main` (`f952f6d`) plus `3ae136b`, in a read-only detached worktree. The worktree has since been removed.
4. **Draft (`2dfddcd`):**
   - D-026 to D-037 in DECISIONS.md;
   - the PLAN-004 contract with the S1 sheet;
   - PROGRESS lines that fit the SessionStart hook;
   - this handoff.
5. **Pre-review r1 (`baf1b26`).**
   - Three Claude subagents of this session reviewed the draft for accuracy, rules and completeness.
   - They reported 56 raw findings, merged into F1–F34: 2 High, 14 Medium and 18 Low.
   - All were accepted, and the fixes are in `22c91db`. Two changes need the owner's attention:
     - D-031's recommended option changed: the loader writes 240 into the bar, instead of making the spread `None`;
     - D-038 is new, as S1 item C10.

The session checked its own transcripts: no agent opened a MetaTrader or MetaQuotes folder. No one else has verified this (see "Not checked").

## Files on this branch
| File | Change |
|---|---|
| `DECISIONS.md` | PLAN-004 comment block and D-026–D-038, appended after D-025. No earlier entry changed. |
| `docs/contracts/PLAN-004-r1-roadmap.md` | New: Lite docs contract v1.1. A1 and A4 are High (Q6). Contains the findings on main, the task map, the S1 sheet and the ACs. |
| `PROGRESS.md` | Changes, with nothing removed: <ul><li>new lines in Current task, after the guard-bash notice;</li><li>new lines in Next safe action, Pending external operations and Authority;</li><li>a 2026-11-28 entry in Process deviations;</li><li>the header date.</li></ul> The diff against main also shows two lines changed by `3ae136b`: the 13:3x acknowledgements, which this branch carries. |
| `docs/reviews/PLAN-004-r1.md` | New: the pre-review and the maker's responses. |
| `docs/handoff/PLAN-004.md` | This file. |

## Checks (command → result → commit → time)
- `git rev-parse origin/main` → `f952f6d` → 2026-11-28 13:20:38 +07.
  - Local `main` on this PC is `1c5c5f8`, 252 commits behind, so every base below is `origin/main`.
- `bash scripts/controls/red-flags.sh origin/main` → PASS → `22c91db` → 13:20:38 +07.
  - 0 pattern groups with hits.
  - No control files touched, no deleted or renamed tests, no untracked files.
- `node scripts/controls/check-locked-paths.mjs origin/main` → PASS → `22c91db` → 13:20:40 +07.
  - "no locked path changed and no append-only file was rewritten"
  - 5 paths changed, 4 commits checked.
- Both scripts again, with this handoff staged → PASS (0 pattern groups with hits; no locked path changed) → `22c91db` plus this handoff → 13:22:30–13:22:31 +07.
  - That run saw the whole handoff except this line.
- `git diff --stat origin/main...HEAD` → 5 Markdown files → `22c91db` → 13:20:40 +07.
  - No `src/`, `tests/`, `docs/hypotheses/` or locked path changed (AC-02).
- `node .claude/hooks/session-context.mjs` → PASS (AC-05) → `22c91db` with a clean tree → 13:21:49 +07.
  - Output is 2,189 characters.
  - The guard-bash notice is the first Current task line, and both sections and the Reminders line are printed.
  - On main the output is 3,001 characters: the Next section is cut mid-line and the Reminders line is lost.
- `uv run --offline pytest tests -q -p no:cacheprovider` → FAIL → `3ae136b` (code = main) → 12:24:45–12:25:20 +07.
  - Result: 4 failed, 4276 passed in 34.54 s.
  - The 4 failures are ENV-002 darwin acceptance tests: `test_ac02_darwin_collect.py` (1) and `test_ac02_darwin_host_lines.py` (3).
  - Cause: on Windows the darwin reader prints `~/Library\PlayOnMac\wineprefix`, but the tests expect `/`.
  - The same code passes on Linux CI and on the Mac, and the darwin reader runs only on the Mac. This is test portability, not a production defect, and is recorded as a Low follow-up.
- `node scripts/controls/test-controls.mjs` → PASS 105/105 → working tree on `3ae136b` plus the staged draft → 12:28:56–12:31:52 +07.
  - 0 failed, 0 skipped, 176.6 s. The draft changed no control file.
- CI check-runs of `f952f6d`, read with `curl -s -o` and then `node` (GitHub API, no token) → success for both jobs, 2026-11-19.
  - python-tests: 06:35:01–06:35:35Z
  - control-plane: 06:35:02–06:35:44Z
- After `2dfddcd`, the branch changed only Markdown files, so pytest and the control tests were not run again.

## Not checked
- GitHub labels and the branch protection of main: UNKNOWN. Checking them needs an authenticated API call.
- CI on this branch: UNKNOWN until the owner opens the PR. `ci.yml` runs on pull_request and on push to main.
- The power figures in the contract (SE 0.08–0.12 R; Go needs about 0.2–0.3 R): these are estimates. SPIKE-003 measures them.
- Codex on the Mac: UNKNOWN. The CLI is not on PATH and P25 has not run (S1 item E6).
- The hook output, the four darwin tests and the control tests on the Mac at this revision: not run, because only this PC was available.
- "No agent opened MetaTrader or MetaQuotes folders": the authoring session states this from its own transcripts. No one else has checked it.
- An independent review of PLAN-004: none yet. The r1 pre-review was done by subagents of the authoring session, not by a fresh session or Codex, so AC-03 is still open.
- Whether `.claude/settings.local.json` on the old PC still holds the `git grep` allow rule: last seen with mtime 2026-11-28 09:20:33. The owner removes it (S1 item E4).

## Open items found on main
These are not fixed here; they belong to the owner, B2 or CHORE-004.
1. **ENV-001 runbook:**
   - The parenthetical in §5.3 is stale.
   - §6.2 sends the owner to main, where the placeholder `EXPECTED_UV` (`scripts/env/host_report.py:30`) can never PASS.
   - B2 fixes both in the EXPECTED_UV commit, which Claude makes after the owner sends the output of step 5.3.
2. **ENV-002 runbook:**
   - The parenthetical in §1.1 is stale (B2).
   - For §7(a), see B3. Dropping it amends ENV-002 v2.6 AC-03 item 7(a), the Recovery rule (contract line 638) and D-023 item 2, so it is not a runbook-only change.
3. **SPIKE-002 branch (`884d9c4`):**
   - It has none of main's v2 work.
   - Runbook line 9 still carries the pre-Mac rule, and line 12 gives the example valid-until 2026-11-30.
   - The OSV check is dated 2026-10-25.
   - B2 covers all of this, and adds a check of the probe hash `2002ffd5…`.
4. **Stale contract Status lines:** ENV-001 and ENV-002 are merged but not recorded as merged, and CORE-002 still says "approved by delegation". These go to CHORE-004.
5. **Session budgets:** see A5.
6. **Windows portability:** the four darwin acceptance tests above fail on Windows (Low follow-up).
7. **Hook budget:** keep each Current task and Next safe action line short. The hook prints 4 lines per section and cuts its output at 3,000 characters.

## Next
1. **Owner:** answer the S1 sheet in the contract with the labels in the file ("รับทั้งหมดยกเว้น…"). A1, A4, B3 and C6 are answered separately, by name.
2. **Fresh Claude session on the Mac:** re-check F1–F34 of `docs/reviews/PLAN-004-r1.md`. This session shaped the fixes, so it cannot close them.
3. **Claude session on the Mac:**
   - Record the status, time and verbatim quote of every S1 item (A1–A6, B1–B4, C1–C10, D1–D9, E1–E6):
     - the statuses of D-026 and D-028–D-038 go in DECISIONS.md;
     - D-027 changes only if A2 cancels or amends it;
     - D-034 stays proposed until SPIKE-003 has run (AC-04);
     - the answers to A3–A6, B1–B4, D and E go in PROGRESS.
   - Before A1 or A4 is accepted, get the review that `HANDBOOK-CORE.md:124` requires: Codex, or a binding switch recorded in PROGRESS.
   - If D-026 is accepted, replace any Claude memory entry on the Mac that allows approval by delegation with D-026's rule.
   - Record the pushed head of this branch, from `git ls-remote origin chore/PLAN-004-r1-roadmap`.
   - Prepare the PR body:
     - docs only, so no label is needed;
     - the owner opens the PR;
     - the PR also carries `3ae136b`.
   - Draft the accepted contracts in task-map order.
4. **ENV-1, on the owner's schedule.** Rent the VPS, and use the provider console and RDP, from the Mac only. Then:
   1. the owner does §0–§5;
   2. Claude commits EXPECTED_UV from the 5.3 output on the ENV-001 branch;
   3. the owner does §6–§9;
   4. Claude refreshes SPIKE-002 (B2), and the owner runs SPIKE-002;
   5. the Mac L4 rounds;
   6. §7 on the old PC, which only the owner does.

## Notes for the next session
- No market data, holdout or backtest before ENV-1 passes. D-027 allows R1 tooling on synthetic data only.
- `1ac3cb3` stays off main unless the owner chooses otherwise in A6. Its D-023–D-025, PLAN-004, SPIKE-003 and "D-026 ขึ้นไป" do not match main or this branch, so do not cite them.
- These commits supersede the plan file and the S1 draft in the old PC's session scratchpad.
