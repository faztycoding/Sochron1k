# Handoff — PLAN-004 (R1 roadmap and the S1 decision sheet)

Branch `chore/PLAN-004-r1-roadmap`. Base `3ae136b`: main `f952f6d` plus the 13:3x checkpoint of 2026-11-19, which exists only on `chore/ENV-001-vps-acquisition-host`. Documents only. Written 2026-11-28 by Claude Code.

## Where and why this was done on the old Windows PC
- The owner opened a Claude session on the old Windows PC. Its clone was last fetched on 2026-11-05.
- D-023 item 2 and CLAUDE.md line 30 on main say no agent session runs on that PC. The stale CLAUDE.md in that clone did not say so, so the session only learned the rule after `git fetch`.
- The owner was told. They then ordered, in the same session: "ตรวจให้ครบ เสร็จพร้อมคอมมิทและบันทึก" (check everything, finish, commit and record). This branch is that commit.
- The deviation is recorded in PROGRESS.md "Process deviations" 2026-11-28, and the owner's acknowledgement is item A6 of the S1 sheet.
- Do all further work on the Mac.

## What the session did
1. **Read-only survey on the stale clone.** 12 subagents covered:
   - the path to ENV-1 and R1;
   - code quality;
   - review economics;
   - controls;
   - unknowns;
   - follow-ups;
   - PROGRESS against git.

   Then 9 adversarial verifiers and 3 plan agents worked on the results. Nothing was written in the repo during the survey.
2. **Mistake on the stale clone.** It committed and pushed `1ac3cb3` (PROGRESS only) to `feat/ENV-002-research-host-separation`. That branch is frozen by ENV-002 v2.6 line 3. The commit's content is stale: it says no PR or CI exists, and it plans D-023–D-025, which main already uses.
3. **Re-verification against main.** After `git fetch`, the survey findings were re-checked by 3 verifiers against a read-only detached worktree of `origin/main` (`f952f6d`), plus `3ae136b`. The worktree has since been removed. Results are summarised in the contract.
4. **This commit.** Planned D-026 to D-037 in DECISIONS.md; D-027 is accepted per the owner's answer and the rest are proposed. Also the PLAN-004 contract with the S1 sheet, PROGRESS lines that fit the SessionStart hook, and this handoff.

Transcripts were checked: no agent opened MetaTrader or MetaQuotes folders.

## Files in this commit
| File | Change |
|---|---|
| `DECISIONS.md` | PLAN-004 comment block and D-026–D-037 appended after D-025. No earlier entry changed. |
| `docs/contracts/PLAN-004-r1-roadmap.md` | New: Lite docs contract with the findings on main, the task map, the S1 sheet, ACs. |
| `PROGRESS.md` | New first lines in Current task (after the guard-bash notice, which D-025 item 3 keeps first), Next safe action, Pending external operations and Authority; a 2026-11-28 entry in Process deviations; header date. Nothing removed. |
| `docs/handoff/PLAN-004.md` | This file. |

## Checks (command → result → commit → time)
- `node .claude/hooks/session-context.mjs` → PASS. 2,105 characters; both sections and the Reminders line are printed. On main the output is 3,001 characters, the Next section is cut mid-line and Reminders is lost. → working tree on `3ae136b` → 2026-11-28 ~12:3x +07.
- `uv run --offline pytest tests -q -p no:cacheprovider` → FAIL: 4 failed, 4276 passed in 34.54 s. → `3ae136b` (= main code) → 12:24:45–12:25:20 +07.
  - The 4 failures are ENV-002 darwin acceptance tests: `test_ac02_darwin_collect.py` (1) and `test_ac02_darwin_host_lines.py` (3).
  - Cause: on Windows the darwin reader prints `~/Library\PlayOnMac\wineprefix`, but the tests expect `/`.
  - The same code passes on Linux CI and on the Mac. The darwin reader runs only on the Mac, so this is test portability, not a production defect. Recorded as a follow-up (Low).
- CI check-runs of `f952f6d`, read with `curl -s -o` and then `node` (GitHub API, no token) → python-tests success (06:35:01–06:35:35Z), control-plane success (06:35:02–06:35:44Z, 2026-11-19).
- `node scripts/controls/test-controls.mjs` → see the commit message for the result on this machine.
- `bash scripts/controls/red-flags.sh main` and `node scripts/controls/check-locked-paths.mjs main` → see the commit message.

## Open items found on main (not fixed here; listed for the owner or CHORE-004)
1. **ENV-001 runbook:**
   - The §5.3 parenthetical says host_report is not in main yet. That is stale: PR #25 merged it.
   - §6.2 says to run from main, but main ships the placeholder `EXPECTED_UV` (`scripts/env/host_report.py:30`), which can never PASS. Use the hash Claude hands over after the EXPECTED_UV commit.
2. **ENV-002 runbook:**
   - §1.1 and §3.1 fetch `chore/ENV-002-macos-research-host`, which is merged.
   - §7(a) wants `docs/proposals` and the Claude memory moved before the old clone is deleted. The 13:3x checkpoint says they are lost, but they are still on the old PC (S1 item B3).
3. **SPIKE-002 branch** (`884d9c4`):
   - It has none of main's v2 work.
   - Runbook line 9 still carries the pre-Mac rule, and line 12 gives the example valid-until 2026-11-30.
   - The OSV check is dated 2026-10-25 (S1 item B2).
4. **Stale contract Status lines:** ENV-001 and ENV-002 are merged but not recorded as merged; CORE-002 still says "approved by delegation". Assigned to CHORE-004.
5. **Session budgets:** ENV-002 has used 13 fresh sessions. The SPIKE-002 evidence review rested on the 2026-11-05 delegation (S1 item A5).
6. **Windows portability:** the four darwin acceptance tests above fail on Windows.
7. **Hook budget:** keep each Current task and Next safe action line short. The hook prints 4 lines per section and cuts the output at 3,000 characters.

## Next
1. The owner answers the S1 sheet in `docs/contracts/PLAN-004-r1-roadmap.md` ("รับทั้งหมดยกเว้น…"), A1 first.
2. A Claude session on the Mac:
   - records the answers: status and quote of D-026 and D-028–D-037, and A3–A6 and B1–B4 in PROGRESS;
   - prepares the PR body (docs only, no label needed, the owner opens the PR);
   - drafts the accepted contracts in the order of the task map.
3. ENV-1 continues on the owner's schedule: EXPECTED_UV on the ENV-001 branch; refresh SPIKE-002; the VPS steps; the Mac L4 rounds; then §7 on the old PC.

## Notes for the next session
- No market data, holdout or backtest is allowed before ENV-1 passes. D-027 allows R1 tooling on synthetic data only.
- `1ac3cb3` stays off main unless the owner deletes that branch.
- The plan file and the S1 draft written in the old PC's session scratchpad are superseded by this commit. Their ENV-1 parts were stale.
