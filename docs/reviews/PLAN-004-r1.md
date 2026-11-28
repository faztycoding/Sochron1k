# Review PLAN-004 round 1 · base `3ae136b` + draft `2dfddcd` · reviewers: three Claude subagents (accuracy, rules, completeness) started by the authoring session

- **Label:** pre-review by Claude subagents of the authoring session, on the old Windows PC. It is not the Codex review, and PROGRESS.md records no binding switch for PLAN-004. AC-03 still needs a fresh-session review on the Mac.
- **Inputs:**
  - the four draft documents, uncommitted at review time and committed unchanged as `2dfddcd`;
  - main `f952f6d` and checkpoint `3ae136b`, H001 and DECISIONS D-014–D-025;
  - the contracts, runbooks, code and tests cited below.
- **Raw output:** 56 findings: accuracy 20, rules 15, completeness 21.
  - Duplicates are merged into F1–F34. Each finding lists its sources and takes the highest severity among them.
  - The saved text of completeness F1 is cut off after "(3) :123 → 'A1 = D-026 (ต". The rest of that finding was applied from its problem statement.
- **Line numbers** refer to `2dfddcd` unless a file outside PLAN-004 is named.
- **Responses** are written by the maker (the same session):
  - all 34 findings are accepted and none is disputed;
  - one recommendation changed (F2) and one decision entry was added (F14 → D-038);
  - the fixes are in the commit after this file, and its message lists every ID.
- **Status of every finding:** fixed, awaiting re-check. A finding closes only on reviewer confirmation (`docs/HANDBOOK-CORE.md:185`). The re-check goes to a fresh session on the Mac, because this session shaped the fixes.
- **Deviation from fix-findings "one commit per finding":** the findings were against an uncommitted draft, and many of them change the same lines. One fix commit lists each ID with its change.

## Findings

### F1 · High · The S1 sheet cannot be answered from the file
- **Sources:** completeness F1, accuracy F4, rules F1
- **Where:** contract :91, :123, :128, :150, :152, :162 · handoff :66 · PROGRESS :374-375
- **Problem:**
  - Sections C and D have no item labels, and C has no option text.
  - The chat summary the owner read uses C1–C9 and D1–D7: D5 is FIX-003 there, and TZ-001 is missing. In the file, the fifth name in D is ACQ-001, so "ยกเว้น D5" points at a different task. "D5" can also be read as D-005.
  - :150 says every entry D-029–D-037 has a recommended option. D-034 has none and D-032 has no alternative, so "accept all" means nothing for them and AC-01 (:162) cannot pass.
  - The SPIKE-003 row depends on "D1", which the contract never defines.
- **Response:** accepted.
  - Every item now has a label (A1–A6, B1–B4, C1–C10, D1–D9, E1–E6), with its recommended option and alternative written inline.
  - The sheet says these labels are not D-0xx numbers, and names the items that must be answered separately (A1, A4, B3, C6).
  - C6 (D-034) is outside "accept all". This round asks only whether to drop its option 3. AC-01 excludes C6.
  - The SPIKE-003 dependency reads "S1 D1". D8 (TZ-001) and D9 (TIME-001) are marked as added after the chat summary.
  - The handoff and PROGRESS name every label.

### F2 · High · D-031 option 1 is ambiguous and hides an effect that blocks entries
- **Sources:** completeness F2, accuracy F1, rules F3
- **Where:** DECISIONS :430-442 · contract :150
- **Problem:** "ถือ 0 เป็นค่าว่าง ใช้ 240 points" does not say whether the bar's spread becomes `None` or 240. If it becomes `None`:
  - `validate_m1` adds `missing_spread` (`src/sochron/data/snapshot/validate.py:96-97`);
  - `aggregate` copies it into the M15 flags (`aggregate.py:57`), `lookback_flags` keeps it (`src/sochron/strategy/indicators.py:13`, `:31`), and `data_flag` blocks entries for at least 97 M15 bars (`src/sochron/strategy/h001.py:89-90`);
  - if that M1 bar is the last of its M15 bar, `spread_median_96` is `None` for 96 bars (`indicators.py:139-140`; `spread_unknown`, `h001.py:80-81`).

  One zero a day, about 0.07% of bars, then blocks almost every entry. The 1%-per-month rule does not limit this.
- **Response:** accepted. D-031 now gives each option's mechanism and its effect.
  - The recommended option changes. The R1 loader writes 240 points into the M1 spread field before `validate_m1`, so the bar gets no flag and no entry is blocked. Every replacement is counted in the data-quality report. Months where more than 1% of open-market bars have zero spread stay unusable (D-032).
  - The `None` reading is kept as option 2, with its blocking effect stated.
  - Why the recommendation changed: under `None`, sporadic zeros could push H001 to Insufficient through how the data is stored, not through the strategy.
  - The replacement is registered before any data is seen and reported every run, and it matches H001:67 ("ถ้าฟิลด์ว่างใช้ 240 points").

### F3 · Medium · D-026 undercounts the blanket delegations it replaces
- **Sources:** accuracy F2
- **Where:** DECISIONS :311-315, :322 · contract :123
- **Problem:** D-026 lists 4 delegations. The repo records at least 7: contract CORE-002 :4; PROGRESS :9, :19, :40, :42, :60; contract ENV-002 :606. A later session could still cite one that D-026 does not name.
- **Response:** accepted. D-026 lists all 7 with their quotes and sources. Option 1 replaces "every blanket delegation recorded before 2026-11-28".

### F4 · Medium · Q6 is answered "no" although D-026 and D-028 change controls
- **Sources:** accuracy F5, rules F5, completeness F7 (tier part)
- **Where:** contract :3, :18, :123, :128
- **Problem:**
  - D-026 sets what Claude may do without the owner (agent permissions, policy). D-028 changes when a re-review is required.
  - `docs/HANDBOOK-CORE.md:64` makes that Q6: at least High and a task of its own. `:124` requires a Codex review for any "yes".
  - Marking the task Lite with Q6 "no" lets "accept all" pass control changes through a docs task.
- **Response:** accepted.
  - Q6 is now "yes" for D-026 and D-028. The tier line reads Lite, except A1/D-026 and A4/D-028, which are High (Q6).
  - A1 and A4 are answered separately by name, outside "accept all".
  - Before acceptance, both need the review that `HANDBOOK-CORE.md:124` requires: Codex, or a binding switch the owner records in PROGRESS.
  - Any locked text they need goes into FIX-003, which is High and a task of its own. D-028 takes effect only after that patch merges.

### F5 · Medium · D-028 option 1 lets the maker close Low findings
- **Sources:** rules F6, completeness F7
- **Where:** DECISIONS :359-375
- **Problem:** option 1 closes Low findings on the maker's own fail-before/pass-after evidence. The rules say otherwise:
  - `HANDBOOK-CORE.md:185` closes a finding only on reviewer confirmation, and `:28` says nobody certifies their own work;
  - CLAUDE.md lines 5–6 forbid it;
  - `.claude/skills/fix-findings/SKILL.md:27-28` says "Never declare a finding closed yourself";
  - skipping a MUST needs a recorded exception with owner and expiry (`HANDBOOK-CORE.md:37`).

  D-028 does not tell the owner that it departs from the baseline.
- **Response:** accepted.
  - Under option 1, a Low fix with fail-before/pass-after evidence is now "fixed, awaiting check", not closed. The next scheduled reviewer closes it from the ID list.
  - Context cites `:185`, `:28` and CLAUDE.md lines 5–6.
  - The note says the change is an exception with an owner and an expiry. It takes effect only after FIX-003 changes the locked skill, HANDBOOK-CORE and CLAUDE.md text through D-006.

### F6 · Medium · B3 is presented as a runbook-only edit
- **Sources:** accuracy F3, rules F2, completeness F8
- **Where:** contract :142-145 · handoff :53
- **Problem:** runbook step 7(a) is also:
  - AC-03 item 7(a) of ENV-002 v2.6 (contract :455), an approved High contract;
  - the Recovery rule of that contract (:638);
  - the first step of accepted D-023 item 2 (DECISIONS :264).

  So the recommended "edit 7(a)" amends an approved contract and an accepted decision. It removes a safeguard in front of an irreversible deletion, and the sheet offered it inside "accept all". The reason given, "every patch applied or merged", stretches the 13:3x claim, which covered only the patches that documents reference. The sheet also did not say that this session edited the old PC's Claude memory.
- **Response:** accepted. B3 is answered separately and has two options:
  1. As approved: the owner copies `docs/proposals/` (151 files) and the memory with SHA-256 lists, and notes the memory files this session changed.
  2. Claude's recommendation: do not move them. This needs a new D entry that amends D-023 item 2, and a contract revision ENV-002 v2.7 (AC-03 7(a), Recovery :638). The owner accepts both before the runbook changes.

  The handoff says the same.

### F7 · Medium · Checks run against the stale local `main`, and results deferred
- **Sources:** accuracy F6, completeness F6, rules F15, completeness F13 (part 1)
- **Where:** contract :175 · handoff :44-45
- **Problem:**
  - Local `main` on this PC is `1c5c5f8`, 252 commits behind origin/main. Both control scripts diff from merge-base(base, HEAD), so with `main` they report 16 locked files from merged PRs: a false FAIL for AC-02.
  - The handoff defers three results to "the commit message" instead of command → result → commit → time (AGENTS.md:148).
  - `red-flags.sh` skips untracked files (`:6`).
- **Response:** accepted.
  - AC-02 is verified against `origin/main`, after checking that `git rev-parse origin/main` = `f952f6d`.
  - The handoff gives every result in the required form, run on the committed fixes with the handoff staged.

### F8 · Medium · D-032 leaves the holdout's failing months to judgement after the data is seen
- **Sources:** rules F4, completeness F1 (D-032 part)
- **Where:** DECISIONS :455-469
- **Problem:**
  - D-032 applies the same calendar and `max_gap` to the holdout, but its month test (item 2) and range rule (item 3) cover only train and validation.
  - A holdout month that fails item 2 would be handled on the VPS after its quality is known, because the post-cutoff report stays in the vault (D-021, DECISIONS :242).
  - D-032 offers no alternative.
- **Response:** accepted. New item 4 covers the holdout:
  - it drops STOP/UNKNOWN days, as CORE-010 does;
  - a month that fails item 2 is excluded automatically (recommended). If fewer than 100 trades remain, evaluate returns Insufficient by itself (`src/sochron/research/evaluate.py:134`). The alternative is to end H001 at Insufficient;
  - the number of excluded months is reported after the evaluation, not before (D-017, D-021).

  D-032 now also has an options block: the proposed rules, or a calendar from [min, max) of the measured values, with no outliers trimmed.

### F9 · Medium · The task map is missing pieces that D-029 requires before the first started line
- **Sources:** accuracy F20, rules F8, completeness F4, completeness F10 (map part)
- **Where:** contract :51, :87-103
- **Problem:**
  - No task covers the SPIKE-002 follow-up: extending time rule version "1" to the VPS build, and any change to the triple-swap weekday. `src/sochron/timebase/rules.py:37` and the locked test `tests/acceptance/CORE-001/test_timebase_acceptance.py:46` pin build 6274.
  - No row names the sizer adapter (CORE-007 :128), the cross-file budget counter, or the single `ResearchRoots` shared with the loader (contract ENV-002 :405).
  - No row pulls the terminal's M15 bars for the 0.5% check in D-032.
- **Response:** accepted.
  - New row TIME-001, conditional on the SPIKE-002 result. It is High because it patches a locked test through D-006, and it must merge before any data is fetched and before the first started line.
  - CORE-011 adds the cross-file counter (D-035). CORE-012 adds the sizer adapter and the single `ResearchRoots`. ACQ-001 adds the pull of the terminal's M15 bars.
  - TIME-001 is item D9 of the sheet and is in A3's list for Codex.

### F10 · Medium · Not every entry from D-029 to D-037 names the contract that enforces it
- **Sources:** accuracy F15, completeness F10
- **Where:** DECISIONS :442, :498, :533, :548 · contract :164-167
- **Problem:** AC-03 requires a named contract. D-034, D-036 and D-037 name events instead. D-031 points to CORE-009, while the task map gives it to CORE-010.
- **Response:** accepted.
  - Every entry from D-029 to D-038 now ends with a "บังคับใช้ใน:" line. The line names the contracts and states that the entry fills a gap before any data is seen and may not change after the first started line. For D-033 the point of no change is the data pull.
  - D-031 names CORE-010.

### F11 · Medium · A3 assumes Codex works on the Mac and leaves High tasks unassigned
- **Sources:** completeness F5, accuracy F12, rules F7
- **Where:** contract :125-127, :154-159, :188
- **Problem:**
  - `docs/tooling/registry.md:19` says the Codex CLI is not on PATH on the Mac and P25 has not run. No step sets it up and no fallback is named.
  - DEP-001 (High), the holdout part of R1-001 and CORE-012 (if High) are missing from the Codex list.
  - The alternative does not say that it departs from `HANDBOOK-CORE.md:124` for High tasks, or that LEAK-001 would no longer be cross-vendor.
  - A3 is in effect the answer to SPEC Q-11, which is still open.
- **Response:** accepted.
  - A3's recommended option lists every High task (HOLD-001, DEP-001, CORE-009, ACQ-001, CORE-012, TIME-001, FIX-003 and the holdout part of R1-001) plus LEAK-001.
  - It states the precondition, new item E6: the owner installs the Codex CLI on the Mac and runs P25 (`$verify-agent-setup`). If that has not passed by the first High task, Claude stops and asks.
  - The alternative states both departures, and A3 closes SPEC Q-11 for the tasks in the map.

### F12 · Medium · A5 gives no options, and its numbers fit only ENV-002
- **Sources:** completeness F9
- **Where:** contract :129-131
- **Problem:** each task's use against its budget is different:
  - ENV-001 used 6 sessions against a budget of 4 (contract :332; PROGRESS :17);
  - SPIKE-002 has reviews r1–r3 against a headless budget of 2 (contract :111; `git ls-tree 884d9c4 docs/reviews/`), and r3 ran under the 2026-11-05 delegation;
  - ENV-002 used 13 sessions against 12 (contract :614).

  Under D-026, budgets beyond a contract are the owner's call.
- **Response:** accepted. A5 now gives each task's budget and use, a recommendation (one new Claude session per task for the evidence review, plus one spare for an ENV-1 re-check), and an alternative (ask each time).

### F13 · Medium · CORE-012's tier is left open, with no S1 item to settle it
- **Sources:** completeness F11
- **Where:** contract :98
- **Problem:**
  - CORE-012 carries the R1 launcher checks from contract ENV-002 :404, which enforce the research-host boundary. ENV-002 itself is High under Q1 (:10).
  - The handbook says to answer "yes" when unsure (`HANDBOOK-CORE.md:55`, `:75`).
  - With no S1 item, "accept all" would leave CORE-012 at Standard.
- **Response:** accepted. The row says High (Q1). S1 item D4 names the alternative: split the launcher and host checks into a High task, and keep the runner and reports Standard.

### F14 · Medium · LEAK-001's done criterion is an unregistered reading of H001
- **Sources:** completeness F12
- **Where:** contract :101
- **Problem:**
  - H001 :85 gives Go only if the "leakage audit ไม่พบปัญหา", and CORE-008 :198 leaves that judgement to the owner.
  - "No open Medium or higher" settles that reading inside a task row, against the contract's own invariant (:84).
  - The row's dependencies also miss ACQ-001 and the constants derived from data.
- **Response:** accepted.
  - New proposed entry D-038 and S1 item C10 define the phrase before any data is seen. Recommended: no open finding of any severity at the freeze; each is closed with evidence, or the owner accepts it as a stated limitation before the freeze. Alternative: no open finding of Medium or higher.
  - The row cites C10 and depends on CORE-012, HOLD-001, ACQ-001 and the commit of the constants derived from data.

### F15 · Medium · Renting the VPS, the provider console and RDP from the old PC are not ruled out
- **Sources:** completeness F3
- **Where:** contract :146-148, :155, :159 · PROGRESS :376
- **Problem:**
  - D-023 item 2 forbids using the old PC to connect to the VPS or the provider console (DECISIONS :264; runbook ENV-002 :214, item (g)).
  - The ENV-001 runbook's rules assume the Mac (:8, C9).
  - The Demo check names no device or page. On the Mac, the broker's web terminal or price charts would be a broker data path on the research host (D-023 item 1, :262).
- **Response:** accepted.
  - B4, E5 and PROGRESS say to rent the VPS, open the provider console and use RDP from the Mac only, never from the old PC or its browser. If that has already happened, the owner tells Claude and does runbook step 7(g).
  - E1 says to check the last four digits in the broker's Personal Area, without opening the web terminal or price charts on the Mac.

### F16 · Medium · The handoff has no "Not checked" list, and its Next step is incomplete
- **Sources:** completeness F13 (parts 2–4), accuracy F19, rules F1 (handoff part)
- **Where:** handoff :44-45, :63-69
- **Problem:**
  - There is no "Not checked" section. It should cover labels and branch protection, the power estimates, Codex on the Mac, the hook and the darwin tests on the Mac, and the claim about transcripts.
  - The Next step leaves out A2/D-027, D-034 staying proposed, the D and E answers, and aligning the Claude memory on the Mac with D-026.
- **Response:** accepted. Both are added.

### F17 · Low · D-028's Context misstates the rule and the round-by-round record
- **Sources:** accuracy F7
- **Where:** DECISIONS :360, :363, :375
- **Problem:**
  - `HANDBOOK-CORE.md:87` is the rule. The real gap is that "Important" is undefined, while the skill re-checks every ID.
  - New High findings did come in later rounds, for example ENV-001-r2 F18, ENV-contracts-r3 F33/F34 and CORE-008-contract-r2 F18/F19. Each followed a round that had High or Medium findings.
  - The note leaves out CLAUDE.md line 6.
- **Response:** accepted, with the examples checked in `docs/reviews/`.

### F18 · Low · The FIX-003 bullet misstates the queued OPS-001 follow-up
- **Sources:** accuracy F8, rules F13
- **Where:** contract :113
- **Problem:**
  - DECISIONS :164 queues red-flag patterns. The bullet instead says to count tests and lock `conftest.py` and `pyproject.toml`.
  - Locking `pyproject.toml` is not among the OPS-001 reviewer's options (`docs/handoff/OPS-001.md:372-383`). It is a new control that would make every dependency change need the owner's label.
- **Response:** accepted. The bullet quotes the queued patterns and the reviewer's options, and marks locking `pyproject.toml` as a new proposal.

### F19 · Low · The PLAN-004 push is recorded before it happened
- **Sources:** accuracy F9, completeness F21, rules F9 (a)
- **Where:** PROGRESS :341, :352-354 · contract :132
- **Problem:**
  - "commit และ push" and "push … สองครั้ง" claim a push that had not happened. AGENTS.md says never to claim a later state without evidence.
  - The owner's order did not mention push. The push rests on D-006, which does not lift D-023 item 2.
- **Response:** accepted. PROGRESS now says:
  - the push follows this commit, under D-006;
  - the order did not mention push;
  - the pushed head is recorded at the next checkpoint.

### F20 · Low · The owner's order is quoted with silent spelling fixes
- **Sources:** accuracy F10, completeness F18
- **Where:** contract :8 · PROGRESS :341 · handoff :8
- **Problem:** the session transcript shows the order was typed "ตรวจให้ครบเซ็จพร้อมคอมมิทและบันทึดก". The documents quote a corrected form without saying so, which ENV-002 review r2 F39 ruled against (contract ENV-002 :572).
- **Response:** accepted. All three places quote the order as typed and add "(ยกตามที่พิมพ์)".

### F21 · Low · Line 4 of the Next safe action makes the old-PC ban sound temporary
- **Sources:** accuracy F11, rules F10, completeness F15
- **Where:** PROGRESS :377
- **Problem:**
  - "จนกว่าจะทำข้อ 7" implies that sessions on the old PC are allowed afterwards.
  - D-023 item 2 (DECISIONS :264), runbook ENV-002 step 7(f) (:213) and CLAUDE.md line 30 all say never again.
  - The SessionStart hook prints this line to every session.
- **Response:** accepted. The line states the ban as permanent, and says the remaining steps on that PC are the owner's.

### F22 · Low · The Parent line gives PLAN-003 the wrong range
- **Sources:** accuracy F13
- **Where:** contract :3
- **Problem:** PLAN-003 covered D-014–D-020. D-021 and D-022 came from the ENV-1 contracts (DECISIONS :168, :238).
- **Response:** accepted. The line reads "D-014–D-020 (PLAN-003), D-021–D-022 (ENV-1)".

### F23 · Low · "At least 129 files" undercounts `docs/proposals`
- **Sources:** accuracy F14, completeness F8 (count part)
- **Where:** PROGRESS :345
- **Problem:** `git ls-files --others --ignored --exclude-standard -- docs/proposals` lists 151 files. That is the same number the 13:3x checkpoint gives (PROGRESS :378).
- **Response:** accepted. The entry says 151 and gives the command and the date.

### F24 · Low · B4's reason implies the SPIKE-002 probe is on main
- **Sources:** accuracy F16
- **Where:** contract :147
- **Problem:** `git merge-base 884d9c4 f952f6d` = `67bb4df`. The probe exists only on its reviewed branch.
- **Response:** accepted. B4 says the ENV-001 and ENV-002 code is merged, and the probe is on its reviewed branch, to be refreshed as B2 says.

### F25 · Low · EXPECTED_UV appears as a mechanical commit made before the VPS steps
- **Sources:** accuracy F17
- **Where:** contract :139 · PROGRESS :376 · handoff :69
- **Problem:** the value comes from the output of the owner's step 5.3 (runbook ENV-001 :103; `scripts/env/host_report.py:28-29`). The handoff placed it before the VPS steps.
- **Response:** accepted. B2, PROGRESS and the handoff give this order:
  1. the owner does steps §0–§5;
  2. Claude commits EXPECTED_UV from the 5.3 output;
  3. the owner does steps §6–§9.

### F26 · Low · D-034's Context leaves out H001 line 81
- **Sources:** accuracy F18
- **Where:** DECISIONS :486-489
- **Response:** accepted. A Context bullet compares the two lines:
  - H001 :81 already lists the year, side and long-only rows as Stop conditions under "ไม่ขึ้นกับไม้ใหญ่หรือ regime เดียว";
  - :85 uses the same words as a reason for Insufficient.

### F27 · Low · The deviation record is incomplete, and A6's options lack consequences
- **Sources:** rules F9 (b, c), completeness F20
- **Where:** PROGRESS :336-341 · contract :132-134
- **Problem:**
  - The four answers the owner gave in the chat box, on stale data, are not listed, and neither is what became of each.
  - `1ac3cb3` also uses PLAN-004, SPIKE-003 and "D-026 ขึ้นไป" with a numbering different from this branch's.
  - A6 states no consequences. It also omits resetting the branch to `c97aac6`, the only option that makes contract ENV-002 :3 true again.
- **Response:** accepted.
  - PROGRESS lists the four answers and what became of each.
  - A6 states each option's consequence and adds the reset option. The reset needs a force push, so only the owner can do it.

### F28 · Low · D-027 does not map "contract SLICE-R1" to R1-001
- **Sources:** rules F11
- **Where:** DECISIONS :353 · contract :124
- **Problem:**
  - H001 :10 and :61, and D-014 (DECISIONS :189), use "contract SLICE-R1" as a gate. Contract ENV-002 :404-405 hands acceptance items to it.
  - The accepted text goes beyond the owner's one-option answer.
- **Response:** accepted.
  - D-027 maps the name: R1-001 is "contract SLICE-R1", and the D-014 table freezes when R1-001 is approved. The items from ENV-002 :404-405 become acceptance criteria of CORE-009 and CORE-012, and R1-001 repeats them.
  - D-027 says its details were written by Claude and await the owner's confirmation in A2.

### F29 · Low · D-035 narrows D-018 without saying so
- **Sources:** rules F12
- **Where:** DECISIONS :508-513
- **Response:** accepted. Option 1 now states:
  - it amends D-018's rule of "a new file whenever needed" to a single restart;
  - a second fix to `src` after that restart ends H001 as invalid, with no Go verdict;
  - on acceptance, a "แก้โดย D-035" line goes under D-018.

### F30 · Low · D-034 gives "H002" a second meaning
- **Sources:** rules F14
- **Where:** DECISIONS :496
- **Problem:** SPEC Q-06 (:89, :106) already assigns H002 to the strong-news filter.
- **Response:** accepted. The text says "the next free hypothesis number" instead.

### F31 · Low · Some task-map dependencies are missing
- **Sources:** completeness F14
- **Where:** contract :92, :95, :98, :119
- **Response:** accepted. Each row now names what it waits for:
  - ACQ-001: C5 (D-033), TIME-001, and either FIX-003's default-deny or an architecture test for `broker` and `data.acquire` in its own contract;
  - HOLD-001: CORE-012, and a VPS that has passed ENV-001;
  - CORE-012: either FIX-003's default-deny or its own architecture test.

### F32 · Low · The E items are not explained, and B1 mixes a rule with an action
- **Sources:** completeness F16
- **Where:** contract :137, :154-159 · PROGRESS :374
- **Response:** accepted.
  - E2 says what Q-07 needs back: yes, no or not stated, with a link.
  - E3 explains Q-01 (a yes/no answer) and Q-04: R1 uses only the 0.25% that H001 registers, and the other values are answered before SLICE-E1.
  - B1 is now a recommended rule, and the Demo check moved to E1.
  - PROGRESS names Q-01 and Q-04.

### F33 · Low · B2 misses runbook fixes and the probe hash check
- **Sources:** completeness F17
- **Where:** contract :139-141 · handoff :47-53
- **Problem:**
  - Runbook ENV-001 §5.3 (:103) and §6.2 (:118), and runbook ENV-002 §1.1 (:15), still say the scripts are not in main, or tell the owner to use main.
  - Merging main into SPIKE-002 changes the reviewed commit, and no step checks the probe's hash.
- **Response:** accepted.
  - B2 makes the runbook fixes in the same commits.
  - It adds a check that `Get-FileHash spikes/SPIKE-002/probe.py` matches `2002ffd5…`.
  - No new review is needed, because the probe does not change. The owner accepts this as part of B2.

### F34 · Low · No record of who added the `git grep` rule or why it should go
- **Sources:** completeness F19
- **Where:** contract :158
- **Response:** accepted. E4 now records both:
  - who: the owner's answer at about 10:0x ("ผมเพิ่มเอง จะลบออกเอง (Recommended)");
  - why: the rule lets every form of `git grep` run without asking. That includes `-O<program>`, which starts another program, and `--no-index`, which reads files outside the repository.
