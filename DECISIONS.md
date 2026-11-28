# DECISIONS — Sochron1k

Decision log แบบย่อ (Handbook ภาคผนวก G) · สถานะที่ใช้: proposed · accepted · superseded · rejected
เปลี่ยนสถานะเป็น accepted ได้เฉพาะเมื่อเจ้าของตัดสิน agent เขียนได้แค่ proposed

## D-001 สถาปัตยกรรมเริ่มต้น: Python modular monolith + `MetaTrader5` บน Windows, วิจัยก่อน — 2026-10-18 — accepted (เจ้าของอนุมัติในแชท Claude 2026-10-21 ราว 06:55 หลัง SPIKE-001 และ review D-001 r1–r3)
Acceptance scope:
- รับสถาปัตยกรรม, ขอบเขตของเครื่อง (ข้อ 6.1), execution scope (ข้อ 7.1) และ phase gates (ข้อ 13a) ตาม `docs/architecture.md` ที่ commit `6495d94`
- ไม่ได้อนุมัติ: ติดตั้ง dependency ของโปรเจกต์ (ต้องผ่าน dependency admission ทีละตัว), เริ่มวิจัยก่อน ENV-1 และส่งคำสั่งใดๆ ก่อนมี contract E1 ที่อนุญาต
- งานแต่ละชิ้นยังต้องมี contract ที่อนุมัติ
Context: เริ่มใหม่ทั้งหมด เครื่องพัฒนาเป็น Windows ซึ่งใช้แพ็กเกจ `MetaTrader5` ได้โดยตรง (wheel cp310–cp314) ผลลัพธ์ของโปรเจกต์คือหลักฐานว่ามี edge (บท 34) รอบก่อนยังไม่เคยใช้ข้อมูลจริง
Decision: แอป Python 3.12 ตัวเดียว (uv) แบ่ง module ตาม `docs/architecture.md`; `broker/mt5` เป็นจุดเดียวที่ import MetaTrader5; strategy เป็น pure function ที่ใช้ร่วมกันระหว่าง backtest และ Demo; journal เป็น SQLite; dataset เป็น Parquet snapshot; ยังไม่มี web/DB server/Docker; ลำดับงาน BOOT-001 → SPIKE-001 → ENV-1 (Windows VPS + synthetic sentinel, ต้องผ่านก่อนวิจัย) → SLICE-R1 → SLICE-E1 → OPS-1
Why: strategy ชุดเดียวทำได้ตรงที่สุด ทดสอบได้มากที่สุด ชิ้นส่วนน้อยที่สุดสำหรับเจ้าของคนเดียว และ AI ทำงานกับ Python ได้แม่น
Rejected: (B) MQL5 EA + bridge: สองภาษา, protocol ซับซ้อน, เสี่ยงมี strategy สองชุด; เหตุผลเดิมคือพัฒนาบน macOS ซึ่งไม่มีแล้ว · (C) MQL5 ล้วน: เครื่องมือวิจัยอ่อน, optimizer ชวน overfit, ทดสอบอัตโนมัติยาก
Consequences: runner ต้องอยู่บน Windows ที่มี terminal; CI (Linux) ทดสอบส่วน MT5 จริงไม่ได้ จึงต้องมี evidence จากเครื่อง Windows; Python ต้อง ≤ 3.14 จนกว่า MetaTrader5 จะออก wheel ใหม่
Environment boundary (review D-001 r1 F1, เจ้าของเลือก 2026-10-21):
- เป้าหมายคือ Windows VPS เป็น acquisition/execution host ถือ terminal, history cache, `data.acquire`, raw captures, journal, holdout และ Demo runner
- เครื่องเจ้าของเป็น research host ที่รับเฉพาะ snapshot ก่อน cutoff (`docs/architecture.md` ข้อ 6.1)
- ระยะนี้ใช้เครื่องเดียวไปก่อน จึงห้ามตัด holdout, ห้าม ingest ข้อมูลวิจัย และห้ามทดลองกลยุทธ์ จนกว่าด่าน ENV-1 (VPS + synthetic sentinel) จะผ่าน
- ค่าใช้จ่าย VPS อยู่ใน Q-10
- การใช้โฟลเดอร์, VM หรือผู้ใช้คนละคนบนเครื่องเดียวแทนการแยกเครื่อง ต้องเป็นการตัดสินเปลี่ยนกฎของเจ้าของแยกต่างหาก

Execution scope (review D-001 r1 F2):
- ทุก action ภายนอกต้องอยู่ใน scope ที่แก้ไม่ได้ระหว่างรัน ได้แก่ terminal identity, server, บัญชีที่อนุญาต, Demo, action และสัญลักษณ์ที่อนุญาต และวันหมดอายุ
- ตรวจตอนเริ่ม, ตอน reconnect และก่อนทุก action ถ้าไม่ตรงหรือไม่รู้ให้หยุด
- journal, risk และการ reconcile ผูกกับ scope
- ผู้ส่งคำสั่งต่อ scope มีหนึ่งตัว และใช้ terminal เฉพาะงาน
- การเช็กกับการส่งไม่ใช่ atomic จึงยังมีความเสี่ยงที่ระบุไว้ใน `docs/architecture.md` ข้อ 7.1
- E1 ต้องพิสูจน์ด้วย negative cases ที่มีการส่งคำสั่งเป็นศูนย์
- สิทธิ์อ่านอย่างเดียวของ SPIKE-001 ไม่ใช่สิทธิ์ของ E1
Review when: ต้องย้ายไป host ที่ไม่ใช่ Windows · `MetaTrader5` หยุดดูแลหรือเปลี่ยนแบบไม่เข้ากัน · ต้องการ logic ฝั่ง terminal ที่ทำงานต่อได้แม้ Python ล่ม · latency ที่ต้องการต่ำกว่าที่ polling ทำได้
Before accepting (ลำดับที่เดินได้จริง แก้ตาม review F5):
1. เจ้าของอนุมัติ contract SPIKE-001 และผล `$dependency-admission` ของ `MetaTrader5` สำหรับใช้ใน spike เท่านั้น
2. รัน SPIKE-001 ได้เลยโดยไม่ต้องรอ D-001 เพราะ spike คือหลักฐานที่ D-001 ต้องใช้ spike ใช้ environment uv ชั่วคราว (`uv run --with`) และไม่เพิ่ม dependency ให้โปรเจกต์
3. Codex ทำ `$adversarial-design-review` โหมด architecture โดยใช้หลักฐาน SPIKE-001
4. เจ้าของรับหรือปฏิเสธ D-001 ถ้าผล U1–U3 ขัดกับข้อเสนอ ให้กลับไปที่ `/architecture-options`

## D-002 Tool binding: Claude Code ทำ, Codex เขียน test และตรวจ, เจ้าของอนุมัติ — 2026-10-18 — proposed
Context: Handbook v5 กำหนด binding ค่าเริ่มต้นเป็น Claude Code + Codex ใน VS Code ซึ่งทั้งสองติดตั้งอยู่แล้ว (Claude Code 2.1.301, Codex IDE 26.1007.21434)
Decision: Claude Code = planner + implementer · Codex = test author + reviewer (chat ใหม่ต่อ task, review แบบ read-only) · CI = verifier · เจ้าของ = approver คนเดียว · งาน Lite ใช้ Claude Code ตัวเดียวพร้อม red-flag scan ได้
Why: ผู้ทำ ผู้เขียน test และผู้ตรวจไม่ใช่ session เดียวกัน (หลัก 9) และสองผู้ผลิตช่วยลดจุดบอดที่ซ้ำกัน
Consequences: ทุก task ระดับ Standard ขึ้นไปต้องมี Codex review และงาน High ต้องให้ Codex เขียน test ก่อน; subagents ของ Claude เป็นแค่ pre-review
Review when: quota ของเครื่องมือหนึ่งหมด (สลับทั้งชุดชั่วคราวและบันทึกใน PROGRESS.md) · Failure library แสดงว่าเครื่องมือหนึ่งพลาดงานประเภทเดิมซ้ำ

## D-003 เริ่มใหม่: งานรอบก่อนเป็นข้อมูลอ้างอิงเท่านั้น — 2026-09-29 — accepted (โดยการกระทำของเจ้าของ, commit `951ee98`)
Context: เจ้าของลบไฟล์ทั้งหมด 415 ไฟล์ของรอบก่อนและเก็บประวัติไว้ใน git เพื่อกู้คืนได้
Decision: โค้ด, contracts, ADRs และ Blueprint v1.1 ของรอบก่อน (`a3b3fbf`) เป็นข้อมูลอ้างอิง ไม่ใช่ข้อกำหนด ไม่มีอะไรถูกนำกลับมาโดยไม่มี task contract ค่าทางธุรกิจจากรอบก่อนใน SPEC.md ติดป้าย [A] จนกว่าเจ้าของยืนยัน
Consequences: ถ้าต้องการชิ้นส่วนเดิม (เช่น ตรรกะ risk sizing) ให้เขียน contract ที่ระบุ commit และไฟล์ต้นทาง แล้วผ่าน review ตามปกติ

## D-004 Control plane: locked paths บังคับสามชั้น — 2026-10-18 — proposed (Q6: เจ้าของต้องรับรอง)
Context: หลัก 6 "บังคับด้วยระบบ ไม่ใช่ด้วยคำขอ" และภาคผนวก O
Decision: (1) deny rules ใน `.claude/settings.json` (2) PreToolUse hooks `protect-paths` / `guard-bash` (Node, รองรับ worktree; guard ตีความปลายทางจริงของคำสั่ง shell ตาม review F3) (3) CI gate `control-gate.yml` (pull_request_target) ที่รัน `check-locked-paths.mjs` ฉบับจาก base revision กับ commits ของ PR โดยไม่รันโค้ดจาก PR ตรวจทุก commit สำหรับไฟล์ append-only และ fail เมื่อไม่มี label `owner-approved-control-change` (review F1, F2) · `ci.yml` รัน self-tests ของ PR เป็นข้อมูลประกอบ ไม่ใช่ gate · Codex ใช้ `workspace-write` + `on-request` (`.codex/config.toml`, มีผลเมื่อ trust โปรเจกต์) · agent ห้าม push/merge
การแก้ไฟล์ที่ล็อก: agent ทำเป็น patch ใน `docs/proposals/` (gitignored) ให้ Codex รีวิว แล้วเจ้าของเป็นคน `git apply` เอง
Why: ไฟล์คำสั่ง (AGENTS.md) เป็นแค่ context ส่วนการบล็อกจริงต้องใช้ hook/permission/CI (Claude Code docs: memory) และ test ที่ล็อกกัน F02
Consequences: Claude แก้กติกา, hooks, skills และ test ที่ล็อกไม่ได้ เจ้าของต้องแก้เอง, apply patch ที่รีวิวแล้ว หรือปลดล็อกชั่วคราว · ชั้น CI มีผลจริงเมื่อเจ้าของเปิด branch protection ให้ check `control-gate / locked-paths` เป็น required · PR แรกที่เพิ่ม `control-gate.yml` จะไม่ถูก gate นี้ตัดสิน เพราะ main ยังไม่มี gate การรีวิวของเจ้าของจึงเป็น gate ของ BOOT-001 · label ที่ติดแล้วยังค้างอยู่เมื่อมี commit ใหม่ (N1 ใน `docs/handoff/BOOT-001.md`) ยังไม่ได้แก้ · (แก้ 2026-10-20 ให้ตรงเอกสาร permission-modes ปัจจุบัน) ในโหมด bypassPermissions: ask rules ที่เขียนไว้ชัดเจนยังถาม, deny rules บล็อกทุกโหมด, allow rules ไม่มีผล และ hooks ยังทำงาน
Review when: hook บล็อกงานปกติซ้ำ (false positive) · Claude Code หรือ Codex เปลี่ยน format ของ hook/permission · มี failure ที่หลุดผ่านทั้งสามชั้น

## D-005 Skills และ agents ของโปรเจกต์ — 2026-10-18 — proposed
Context: เจ้าของขอให้หา skills/agents เพื่อให้ทำงานได้เร็วขึ้น Handbook บท 9 ให้รับเข้าเฉพาะที่จำเป็นและตรวจทุกไฟล์ก่อนใช้
Decision: สร้าง skills จาก Prompt Library ของ handbook เอง: 11 ตัวฝั่ง Claude Code (`.claude/skills/`) สำหรับงานวางแผน/ลงมือ, 10 ตัวฝั่ง Codex (`.agents/skills/`) สำหรับงานเขียน test/ตรวจ และ subagents 4 ตัว (`.claude/agents/`) ที่ใช้ขั้นตอนเดียวกับฝั่ง Codex · ยังไม่ติดตั้ง skill/plugin ภายนอก ตัวที่น่าสนใจอยู่ในรายการ candidate ของ `docs/tooling/registry.md` พร้อม trigger
Why: ขั้นตอนตรงกับ handbook ทุกตัว ไม่มี supply-chain risk และไม่มีคำสั่งขัดกัน (เช่น skill ภายนอกที่ให้ implementer เขียน test เอง)
Consequences: ยังไม่ได้ทำ eval อัตโนมัติของ skills (SKIPPED) วัดผลจากการใช้งานจริงและ rules-review รายสัปดาห์แทน
Review when: D-001 ได้รับการยอมรับ (พิจารณา candidate ด้าน Python เช่น pyright-lsp, astral) · skill ไม่ถูกเรียกเมื่อควรถูกเรียก หรือถูกเรียกผิดงาน

## D-006 Claude รัน `git apply` ของ patch ใน `docs/proposals/` และ `git push` ของ branch งานเองโดยไม่ต้องขออนุมัติ — 2026-10-20 — accepted (เจ้าของสั่งในแชท Claude) · implement แล้วใน r9 (`2f2b6ca`) · live push ผ่านแล้ว 2026-10-20 21:24 +07 และ CI ของ head นั้นเขียว
Context: ตาม D-004 และ AGENTS.md เจ้าของต้อง copy คำสั่งไปวางเองทุกครั้งที่ apply patch ไฟล์ล็อกหรือ push · 2026-10-20 guard บล็อก `git apply` ของ r8 ที่เจ้าของสั่งให้ Claude รัน · เจ้าของเลือกให้เปลี่ยนเป็นกดปุ่ม Allow ก่อน แล้วสั่งตามมาว่า "เอากฎ ask ออก ... คำสั่งจากเจ้าของโปรเจค" คือไม่ต้องมีหน้าต่างอนุมัติเลย
Decision: Claude รันสองคำสั่งนี้ได้เองโดยไม่ถามและไม่มีหน้าต่างอนุญาต:
- `git apply` ของไฟล์ patch ใน `docs/proposals/`
- `git push` ไป branch งาน แบบไม่ force

ที่ยังบล็อกเหมือนเดิม (ไม่ต้องให้เจ้าของทำอะไรเพิ่ม):
- force push (`-f`, `--force`, `--force-with-lease`, refspec ที่ขึ้นต้นด้วย `+`)
- push ไป main
- reset --hard และ clean
- การเขียนไฟล์ล็อกด้วยวิธีอื่น
- การอ่าน credential

merge ยังเป็นของเจ้าของเท่านั้น
Implementation: ต้องแก้ไฟล์ล็อก ได้แก่ `.claude/settings.json` (เอา push ออกจาก deny), `guard-bash.mjs`, `test-controls.mjs`, CLAUDE.md และ AGENTS.md · Codex ทำเป็น patch r9 (รวมการแก้ F18 ตามที่เจ้าของเลือก), เจ้าของ apply เป็นครั้งสุดท้ายตามกฎเดิม, แล้ว Claude session ใหม่ตรวจ · รายละเอียดอยู่ใน `docs/handoff/BOOT-001.md` หัวข้อ "Owner decision D-006" และ "D-006 revised: no prompt; F18 in r9"
Risk: ก่อนถึงขั้น merge ไม่มีคนอนุมัติแล้ว ทั้งตอน patch แก้ไฟล์ควบคุม และตอน push ออกนอกเครื่อง · patch ใน `docs/proposals/` เขียนโดย agent และถูกตรวจโดย Claude session ใหม่หลังจาก apply แล้ว ไม่ใช่ก่อน · ด่านที่เหลือก่อน merge คือ CI control-gate และ label ของเจ้าของ · hook ตรวจหลังรันยังรายงานการเปลี่ยนไฟล์ล็อกทุกครั้ง
Supersedes (เมื่อ implement แล้ว): ส่วนของ D-004 ที่ให้ "เจ้าของเป็นคน `git apply` เอง" และ "agent ห้าม push"
Review when: มีการ apply หรือ push ที่เจ้าของไม่ได้ตั้งใจ · patch ที่ apply แล้วถูกพบว่าเปลี่ยนสิ่งที่ไม่ได้อยู่ใน handoff

## D-007 ยอมรับความเสี่ยงที่เหลือของ guard-bash สำหรับ BOOT-001 — 2026-10-20 — accepted (เจ้าของเลือกในแชท Claude)
Context: review r5–r9 พบว่าทุกครั้งที่แก้ guard แบบอ่านข้อความคำสั่ง จะมีรูปคำสั่ง shell แบบใหม่ที่หลุดออกมา · หลัง r9 ไม่มี finding ระดับ High ค้าง · CI `control-plane` เขียวบน head ที่ push (`2f2b6ca`, `77a8139`)
Decision: เจ้าของยอมรับว่า guard-bash ยังไม่บล็อกการเขียนไฟล์ล็อกก่อนเกิดในบางรูปแบบ แล้วปิด BOOT-001 ได้โดยไม่ต้องแก้รูปเหล่านี้ก่อน:
- Medium: F11–F15, F19 และ F20 (ผลต่อ Bash จริงของ F20 ยังพิสูจน์ไม่ครบ)
- Low: F8 ส่วน Monitor/case, F16, F17 และ F21–F23

ทุกข้อยังเปิดอยู่ และไปอยู่ในงานแก้ guard รอบถัดไป
ด่านที่ยังเหลือ:
- hook ตรวจหลังรันรายงานทุกครั้งที่ไฟล์ล็อกเปลี่ยน (ตรวจพบได้ แต่ย้อนกลับไม่ได้)
- deny rules และ protect-paths กันการใช้ Edit/Write กับไฟล์ล็อก
- CI control-gate กับ label ของเจ้าของก่อน merge มีผลกับ PR ถัดจาก BOOT-001
Not accepted here: การปิด AC ที่ยัง UNKNOWN (AC-01, 02, 03, 08) ยังต้องมีหลักฐานก่อน · AC-05 ตรวจได้หลัง merge ตามตาราง verification ของ contract
Review when: มีการเขียนไฟล์ล็อกที่ hook ตรวจหลังรันจับได้แต่ guard ปล่อยผ่าน · เริ่มงานแก้ guard รอบถัดไป

## D-008 ข้อยกเว้นของ acceptance BOOT-001: ที่มาของค่าใน AC-08 และ P25 ของ Codex — 2026-10-20 — accepted (เจ้าของเลือกในแชท Claude)
Context: Codex แจ้งก่อน merge (22:23) ว่ามีสองเรื่องที่ D-007 ไม่ครอบคลุม
- AC-08 ข้อย่อย "ไม่มีค่าทางธุรกิจที่ agent เดาเอง" ยัง UNKNOWN เพราะพิสูจน์ที่มาของค่าเดิมไม่ได้ (`docs/reviews/BOOT-001-ac08.md`)
- P25 ฝั่ง Codex โดยรวม FAIL เพราะ approval policy ของ `codex exec` เป็น `never` ไม่ใช่ `on-request` และยังไม่ได้ตรวจในแชทของ VS Code (`docs/tooling/compatibility.md`)

Decision:
1. **AC-08:** เจ้าของยอมรับข้อยกเว้นนี้โดยตรง
   - AC-08 ยังเป็น UNKNOWN ไม่เปลี่ยนเป็น PASS
   - ค่าที่เกี่ยวข้องทุกตัวยังติด `[A]` และต้องให้เจ้าของยืนยันก่อน task ที่ใช้ค่านั้นเริ่ม ได้แก่ risk policy (Q-04), stale-tick 5 วินาที, งบและค่าใช้จ่าย (Q-10) และ retention (Q-12)
2. **P25 ของ Codex:** สภาพแวดล้อมที่ใช้งานจริงของ Codex คือ `codex exec` ที่ Claude เรียกตามคำขอของเจ้าของ
   - ค่าที่คาดไว้สำหรับโหมดนี้คือ sandbox `workspace-write` และ approval `never`
   - sandbox ของโหมดนี้เขียน `.git` ไม่ได้ Claude จึงเป็นคนตรวจ, stage, scan และ commit ไฟล์ของ Codex
   - P25 ในแชทของ VS Code ยังเป็น UNKNOWN และต้องรัน `$verify-agent-setup` ในครั้งแรกที่ใช้แชทนั้น
Why: ค่าทุกตัวที่ยังไม่รู้ที่มายังติดป้ายและถูกกั้นด้วยคำถามที่เปิดอยู่ จึงไม่มีค่าไหนถูกใช้เป็นข้อกำหนดโดยไม่มีเจ้าของยืนยัน · โหมด exec ไม่มีคนตอบ approval จึงมีค่า `never` เป็นปกติ
Not accepted here: ไม่มีข้อไหนกลายเป็น PASS · AC-05 ยังต้องพิสูจน์บน PR ถัดไป
Review when: เริ่ม task ที่ใช้ค่า `[A]` เหล่านี้ · เริ่มใช้ Codex ผ่านแชทของ VS Code

## D-009 ใช้ MetaTrader5 5.0.6231 และ NumPy 2.5.4 ใน SPIKE-001 แบบ SPIKE FIRST — 2026-10-21 — accepted (เจ้าของอนุมัติในแชท Claude ราว 02:49)
Decision: ใช้ `MetaTrader5==5.0.6231` คู่กับ `numpy==2.5.4` เฉพาะใน environment ชั่วคราว (`uv run --with`) ของ SPIKE-001 บน Python 3.12 / Windows x64 · ไม่เพิ่ม dependency ให้โปรเจกต์ และไม่มี lockfile
Why: เป็นแพ็กเกจทางการของ MetaQuotes และ pin นี้มี wheel `cp312-cp312-win_amd64` · OSV ไม่พบ advisory ที่ตรงกับเวอร์ชันนี้ ณ เวลาตรวจ (`docs/reviews/SPIKE-001-dependency-admission.md`)
Conditions:
- ต้องพิสูจน์ใน spike ก่อนว่า import ได้, บันทึกเวอร์ชันได้ และอ่านข้อมูลจากบัญชี Demo ได้ เพราะ native ABI และความเข้ากันกับ terminal ยังไม่รู้
- ถ้า import ไม่ผ่าน ให้เก็บ error จริงไว้ แล้ว review รุ่นอื่นแยกต่างหาก ห้ามลดรุ่นหรือคลาย pin เอง
Review when: ผล SPIKE-001 ใช้ตัดสิน D-001 · มี advisory ใหม่ของสองแพ็กเกจนี้

## D-010 ใช้ tzdata 2026.5 ใน SPIKE-001 — 2026-10-21 — accepted (เจ้าของอนุมัติในแชท Claude ราว 02:49)
Decision: ADMIT `tzdata==2026.5` เฉพาะใน environment ชั่วคราวของ SPIKE-001 เพื่อให้ `zoneinfo` ของ stdlib มีข้อมูล IANA บน Windows · การมีข้อมูล timezone ไม่ได้ตัดสินความหมายของ timestamp ดิบจาก MT5 แทน AC-04
Review when: เริ่มใช้นอก spike

## D-011 ใช้ pytest 9.1.1 และ transitive 5 ตัวใน SPIKE-001 — 2026-10-21 — accepted (เจ้าของอนุมัติในแชท Claude ราว 02:49)
Decision: ADMIT `pytest==9.1.1` พร้อม `colorama==0.4.6`, `iniconfig==2.3.1`, `packaging==26.3`, `pluggy==1.7.0` และ `Pygments==2.21.0` เฉพาะ tests ของ SPIKE-001 · ไม่ใช้ extras · ไม่เพิ่ม dependency หรือ lockfile ให้โปรเจกต์
Why: เวอร์ชัน 9.1.1 พ้นช่วงที่ได้รับผลจาก GHSA-6w46-j5rx-g56g (แก้แล้วใน 9.0.3)
Review when: เลือก test runner ของโปรเจกต์ใน D-001

## D-012 dependency ชุดแรกของโปรเจกต์สำหรับ CORE-001 และ `pyproject.toml`/`uv.lock` ฉบับแรก — 2026-10-21 — accepted (เจ้าของอนุมัติในแชท Claude ราว 08:16 หลังผล admission)
Context: CORE-001 (timebase) เป็นโค้ด Python ชิ้นแรก ต้องมี environment ของโปรเจกต์ · D-010/D-011 อนุมัติแพ็กเกจเฉพาะใน SPIKE-001 จึงใช้แทนไม่ได้ · ผล admission ระดับโปรเจกต์อยู่ใน `docs/reviews/CORE-001-dependency-admission.md` (Codex, ตรวจ PyPI/OSV 2026-10-21 08:02–08:06 +07, ไม่พบ advisory ที่ตรงกับ pin)
Decision: ADMIT 7 pins เข้า `pyproject.toml` (requires-python `>=3.12,<3.13`, src layout) และ `uv.lock`:
- runtime: `tzdata==2026.5` (ข้อมูล IANA ให้ `zoneinfo` บน Windows)
- dev/test: `pytest==9.1.1`, `colorama==0.4.6`, `iniconfig==2.3.1`, `packaging==26.3`, `pluggy==1.7.0`, `Pygments==2.21.0`
Why: ตรงกับที่ contract CORE-001 กำหนด · ทุกตัวมี universal wheel, license เปิด (Apache-2.0, MIT, BSD) และเป็นชุดเดียวกับที่รันผ่านแล้วใน SPIKE-001
Conditions:
- โปรเจกต์เป็น virtual project (`[tool.uv] package = false`) ยังไม่ใช้ build backend จึงไม่มี dependency เวลา build · tests import ผ่าน `pythonpath = ["src"]`
- `hypothesis` (property tests) ไม่รวมในนี้ ถ้า Codex ขอใช้ตาม skill trial ต้องผ่าน admission และตัดสินแยก
- เพิ่ม, ลบ หรือเปลี่ยน pin ใดๆ หลังจากนี้ต้องผ่าน admission และบันทึกใน DECISIONS
- `uv lock` และ `uv sync` ทำครั้งแรกโดย Claude ภายใต้ CORE-001 เท่านั้น
Review when: Python รุ่นใหม่, advisory ใหม่ของแพ็กเกจเหล่านี้ หรือเพิ่มโมดูลที่ต้องใช้แพ็กเกจอื่น (เช่น numpy, pyarrow ใน R1)

## D-013 ติดตั้ง uv และ Python ใน CI ด้วย `astral-sh/setup-uv` ตรึง SHA, uv 0.13.0, CPython 3.12.15 (OPS-001) — 2026-10-23 — accepted (เจ้าของอนุมัติในแชท Claude 09:5x รวมการรับ advisory ของ uv 0.13.0 ไว้ชั่วคราว)
Context: OPS-001 (High, Q6) เพิ่ม job `python-tests` ใน `.github/workflows/ci.yml` ให้ CI รัน pytest บน Linux ทุก PR · ต้องติดตั้ง uv และ Python บน runner ซึ่งเป็น dependency ใหม่ของ CI (ไม่ใช่ของโปรเจกต์ Python; D-012 ไม่เปลี่ยน) · ผล admission อยู่ใน `docs/reviews/OPS-001-admission.md` (Claude session ใหม่ในบทผู้ตรวจตามการสลับบทบาท ตรวจ GitHub/PyPI/OSV 2026-10-22 16:25–16:39 UTC) · เจ้าของเลือกทางนี้ไว้ใน contract OPS-001 (2026-10-22 23:4x)
Decision: ADMIT สำหรับ job `python-tests` เท่านั้น
- action `astral-sh/setup-uv@07a047e608db84b3d8c06cd9a7c7dcc9c355c18e` (release `v10.3.2`, 2026-10-22) ด้วย input `version: "0.13.0"`, `python-version: "3.12.15"`, `enable-cache: false`
- uv `0.13.0` (archive Linux x86_64 SHA-256 `1468ebd5a5541121837c5a2817b9972ba6090fa6caa3d142620850a47fb75154` ตรวจโดย action)
- CPython `3.12.15` build `20261009` จาก `astral-sh/python-build-standalone` (SHA-256 `ffa8f85f1b56e88b687f08d743d817015524b86a9365fd921243132b80f1a36d` ตรวจโดย uv) ติดตั้งด้วย `uv python install 3.12.15`
- คำสั่งใน job: `uv sync --locked` และ `uv run --locked pytest tests -q -p no:cacheprovider` (`--locked` ล้มเมื่อ lock ไม่ตรง pyproject; `--frozen` ไม่ตรวจ) · job แดงเมื่อ test ล้ม, error หรือถูก skip
Why: ผู้ผลิตเดียวกับ uv, MIT, ไม่มี advisory ของ action, ดาวน์โหลดจาก release ทางการผ่าน mirror ของ Astral พร้อมตรวจ SHA-256, token คง `contents: read`, ไม่มี secret · uv และ Python รุ่นเดียวกับเครื่องเจ้าของจึงเทียบผล test ได้ตรง
Conditions:
- **ความเสี่ยงที่เจ้าของรับไว้ชั่วคราว (2026-10-23 09:5x):** uv 0.13.0 มี advisory GHSA-hq85-5cpj-mr62 (CA root ที่ intermediate รั่ว, แก้ใน 0.13.4) · ใน job นี้ทุกการดาวน์โหลดของ uv ตรวจ hash ที่ตรึงไว้ ผลกระทบจึงจำกัดที่ job แดง · เครื่องเจ้าของมี exposure เดียวกัน
- งานติดตาม: ยก uv เป็น ≥ 0.13.4 ทั้งเครื่องและ CI ในการตัดสินเดียว หลังตรวจว่า `uv.lock` ไม่เปลี่ยนภายใต้ `--locked` ด้วย uv รุ่นใหม่
- เปลี่ยน SHA ของ action, รุ่น uv, รุ่น Python หรือเปิด cache ต้องผ่าน admission และบันทึกที่นี่ · `control-gate.yml` ไม่เปลี่ยน
- ลงทะเบียนใน `docs/tooling/registry.md` และปรับแถว uv เดิม
Review when: advisory ใหม่ของ uv/action, release ใหม่ของ action ที่แก้ความปลอดภัย, เปลี่ยน Python 3.12.x บนเครื่อง, หรือเพิ่ม Windows runner

Amendment 2026-10-23 11:0x (เจ้าของยืนยันในแชท Claude หลัง `docs/reviews/OPS-001-r1.md` F4; ข้อความข้างบนคือฉบับที่ accepted 09:5x ไม่แก้):
- ตาม `docs/reviews/OPS-001-security-pre-r1.md` (pre-review F1, F2, F5) คำสั่งใน job เป็น `uv sync --locked --no-build` และ `uv run --locked --no-build pytest tests -q -p no:cacheprovider` · `--no-build` ติดตั้งเฉพาะ wheel จึงไม่มี build requirement ที่ไม่ได้ตรวจ hash (pre-review F5)
- job เขียวเฉพาะเมื่อบรรทัดสุดท้ายของ pytest เป็น `<n> passed[, <m> warnings] in <t>s` · failed, error, skipped, deselected, xfailed, xpassed เป็นแดงทั้งหมด · step ใช้ `shell: bash` (pre-review F1, F2)
- job ตั้ง `PYTHONTZPATH=""` ให้ `zoneinfo` ใช้ package `tzdata==2026.5` (D-012) เหมือนบน Windows แทนข้อมูล time zone ของ runner (`docs/reviews/OPS-001-r1.md` F5)
- ข้อจำกัดของการออกแบบ (pre-review F3): job รันโค้ด test ของ PR เอง ผลเขียวของ `python-tests` จึงไม่ใช่ด่านที่ทนการปลอมแปลง (เช่น conftest ที่ตัด test ออกเงียบๆ หรือพิมพ์บรรทัดสรุปปลอม) · ด่านที่ไว้ใจได้ยังเป็น `control-gate` · งานติดตามแยก: red-flag patterns สำหรับ `conftest.py`, `collect_ignore`, `pytest.xfail(`, `addopts`, `os._exit`, `atexit`
- Review when เพิ่ม: มี package ใน `uv.lock` ที่ไม่มี wheel ที่ใช้ได้ (pre-review F5)
- (เสนอโดย Claude 2026-10-23 11:2x ตาม `docs/reviews/OPS-001-r2.md` F9 · **เจ้าของยืนยัน 2026-10-23 14:4x** ในแชท Claude หลัง CI run แรกของ PR #13 ผ่าน step นี้) เพื่อพิสูจน์ข้อ `PYTHONTZPATH=""` ข้างบน job มี step ก่อนรัน test ที่พิมพ์ `zoneinfo.TZPATH` และรุ่น `tzdata` แล้ว**แดงถ้า TZPATH ไม่ว่าง** (patch r4) · ถ้า runner ไม่ส่งค่าว่าง job จะแดงที่ step นี้ก่อน pytest

<!-- PLAN-003: ข้อเสนอก่อน SLICE-R1 ที่ contract CORE-008 Plan ข้อ 5 และ SPEC ฝากให้เจ้าของตัดสินเอง · Claude ร่าง 2026-10-24 หลัง CORE-008 merge (PR #20, #21) · ไม่อนุมัติแทน · ทุกข้อเขียนก่อนเห็นข้อมูลตลาดใดๆ ของ H001 · เจ้าของรับทั้งชุดในแชท Claude 2026-10-24 ~20:0x ("เอาที่ดีที่สุด" ตอบรายการข้อเสนอ = ทางที่แนะนำทุกข้อ) · ข้อความทางเลือกคงไว้เป็นบันทึก -->

## D-014 กฎเลือกชุดพารามิเตอร์ของ R1 และชุดที่ลงทะเบียนล่วงหน้า (CORE-008 Plan 5 (ก), review r4 F44) — 2026-10-24 — accepted: ทางเลือก 1 (เจ้าของ ~20:0x "เอาที่ดีที่สุด")
Context: H001 ข้อ 4 ให้ลอง ≤ 6 ชุดต่อโครงสร้างแล้ว "เลือกจาก validation" แต่ไม่ได้บอกว่าลองชุดไหนและเลือกอย่างไร · `research` ล็อกฐานของโครงสร้างที่บรรทัดแรกที่ไม่ใช่ select และ seed ของ baseline มาจาก run_id ของฐาน (คำนวณ P95 ของฐานต่างๆ นอก registry ได้ก่อนเลือก) จึงต้องมีกฎเชิงกลที่ตัดสินจาก record ได้เอง ไม่ใช่ดุลยพินิจหลังเห็นผล · robustness นับเพื่อนบ้านที่หลุดช่วงว่าไม่ผ่าน (CORE-008 D9) ชุดที่อยู่ขอบช่วงจึงเสียเปรียบตั้งแต่ก่อนรัน: ตรวจด้วย `research.neighbours` แล้ว V-B ที่ N 192/M 96 หรือ N 48/M 24 เสียเพื่อนบ้าน 2 ตัว ได้สูงสุด 6/8 ต่ำกว่าเกณฑ์ 7/8 เสมอ
ทางเลือก:
1. **(แนะนำ)** ลงทะเบียน 6 ชุดต่อโครงสร้างไว้ตอนนี้ (ตารางข้างล่าง ทุกชุดอยู่ในช่วงจนเพื่อนบ้านครบ: ตรวจแล้ว 18/18 ชุด invalid 0) · รันแต่ละชุดบน train และ validation (params เดิมบน dataset อื่นไม่เพิ่มยอด: 18 ชุดที่นับงบ) · ชุดที่มีสิทธิ์ = validation มี ≥ 100 ไม้ **และ** expectancy บน train > 0 (ต้นทุน 1×) · เลือก expectancy บน validation สูงสุด · เสมอกันเลือกเลขชุดที่น้อยกว่า · ไม่มีชุดที่มีสิทธิ์ = โครงสร้างนั้นจบที่ "stop at selection" ไม่ไป holdout · `base_run_id` = run_id ของบรรทัด ok ของ select ชุดที่เลือกบน validation
2. เหมือนข้อ 1 แต่ไม่มีเงื่อนไข train > 0 (เลือกจาก validation อย่างเดียวตามตัวอักษรของ H001) · ง่ายกว่า แต่เสี่ยงเลือกชุดที่บังเอิญดีบน validation มากกว่า
3. ใช้ค่าตั้งต้นของ H001 อย่างเดียว ไม่เลือก · selection bias เป็นศูนย์และใช้งบน้อยที่สุด แต่ทิ้งงบ 5 ชุดต่อโครงสร้างที่ H001 อนุญาต

| ชุด | V-A (f, s, n, θ, k) | V-B (n, N, M, k) | V-C (f, s, n, N, M, k) |
|---|---|---|---|
| 1 | ค่าตั้งต้น 16, 64, 20, 0.50, 2.0 | ค่าตั้งต้น 20, 96, 48, 2.0 | ค่าตั้งต้น 16, 64, 20, 96, 48, 2.0 |
| 2 | f 12, s 48 | N 64, M 32 | N 64, M 32 |
| 3 | f 20, s 80 | N 144, M 72 | N 144, M 72 |
| 4 | θ 0.35 | N 96, M 32 | f 12, s 48 |
| 5 | θ 0.75 | k 1.75 | f 20, s 80 |
| 6 | k 2.5 | k 2.5 | k 2.5 |

ค่าที่ไม่ได้ระบุ = ค่าตั้งต้น (n คงที่ 20 ทุกชุด) · พารามิเตอร์ที่โครงสร้างไม่ใช้ (เช่น N, M ของ V-A) คงค่าตั้งต้น
- Validation Dataset: snapshot_id และช่วงเวลาจริงกำหนดใน contract SLICE-R1 **หลัง** รายงานคุณภาพข้อมูลและ **ก่อน** รันกลยุทธ์ใดๆ โดยเริ่มจากช่วงของ H001 ข้อ 5 (train 2018-01-01 → 2022-12-31, validation 2023-01-01 → 2024-12-31) · select บน Dataset อื่นไม่มีสิทธิ์เป็นฐาน
Why: กฎเชิงกลที่เขียนก่อนเห็นข้อมูลปิดทางเลือกฐานจาก P95 (F9 residual) และเลือก Dataset ทีหลัง (F44) · เงื่อนไข train > 0 ลดโอกาสเลือกชุดที่ดีเพราะโชคบน validation · ชุดที่อยู่ในช่วงทำให้แถว robustness วัดความทนของกลยุทธ์จริง ไม่ใช่ตำแหน่งของชุดในช่วง
Review when: ก่อนอนุมัติ contract SLICE-R1 (ตาราง freeze เมื่อ contract นั้นอนุมัติ) · ห้ามแก้หลังบรรทัด started แรกของ H001

## D-015 วิธีรวมคำตัดสินของ 3 โครงสร้าง (CORE-008 Plan 5 (ข)) — 2026-10-24 — accepted: ทางเลือก 1, ลำดับ V-B, V-A, V-C (เจ้าของ ~20:0x "เอาที่ดีที่สุด")
Context: H001 ประเมินทีละโครงสร้าง (V-A, V-B, V-C) · ทดสอบ 3 โครงสร้างทำให้โอกาสที่อย่างน้อยหนึ่งโครงสร้างได้ go โดยบังเอิญสูงกว่าการทดสอบเดียว (ราว 3 เท่าเมื่อโอกาสต่อโครงสร้างเล็ก) · บนข้อมูลสุ่มของ CORE-007 V-C ได้ผลเท่า V-B ทุกค่า (ตัวกรอง TS ไม่เคยทำงาน) จึงอาจไม่ใช่การทดสอบอิสระ 3 ครั้งจริง
ทางเลือก:
1. **(แนะนำ)** ตัดสินแยกทีละโครงสร้างตาม H001 ข้อ 8 · H001 ได้ go เมื่อมีอย่างน้อยหนึ่งโครงสร้าง go · ถ้า go มากกว่าหนึ่ง เลือกไป E1 ตามลำดับที่ลงทะเบียนตอนนี้: **V-B, V-A, V-C** (พารามิเตอร์ที่กฎใช้น้อยก่อน: 4, 5, 6) ไม่ใช่ตามผล holdout · รายงานต้องเขียนเรื่อง multiplicity และจำนวนไม้ที่ V-B กับ V-C ต่างกัน · เหตุผลที่รับได้: E1 เป็น Demo ไม่มีเงินจริง ต้นทุนของ go ผิดคือเวลา และ E1 สะสมหลักฐานต่อ
2. เข้มขึ้นแบบ Bonferroni: โครงสร้างที่ go ต้องชนะ random-entry ที่ percentile 98.3 (= 1 − 0.05/3) · ต้องแก้ `evaluate` และ BaselineSummary (เก็บแค่ P5/P50/P95) จึงเป็นงานใหม่ก่อน R1 และเปลี่ยนความหมายของแถว 6 หลังลงทะเบียน H001 แล้ว
3. เลือกโครงสร้างหลักตัวเดียวตอนนี้ (เช่น V-B) อีกสองตัวเป็น exploratory ไม่มีสิทธิ์ go
Why (ทางที่แนะนำ): ไม่ต้องแก้เกณฑ์ที่ลงทะเบียนแล้ว · ลำดับเลือกกำหนดก่อนเห็นข้อมูล จึงไม่มีการเลือกจาก holdout · ความเสี่ยงที่เหลือถูกเขียนในรายงานให้เจ้าของเห็น
Review when: ก่อนอนุมัติ contract SLICE-R1

## D-016 งบกับ screen บนข้อมูลก่อน holdout (CORE-008 Plan 5 (ค), review r2 F21, r3 F40) — 2026-10-24 — accepted: ทางเลือก 1 (เจ้าของ ~20:0x "เอาที่ดีที่สุด")
Context: robustness และ stress บนข้อมูลก่อน holdout ทำให้ได้ screen ครบ แต่ต้องรันชุดเดิมอีกครั้งบน holdout: robustness 20/16/24 ต่อโครงสร้าง (เกิน 14) และรวม 84 รัน (เกิน 63) · บรรทัดที่ไม่ใช่ select ใดๆ ล็อกฐานของโครงสร้างในไฟล์นั้น การประเมินบน holdout จึงต้องใช้ไฟล์ registry แยกทั้งสองทาง
ทางเลือก:
1. **(แนะนำ)** ไฟล์ก่อน holdout: select 18 ชุด (D-014) แล้ว long_only และ random_entry บนฐานที่เลือก (ไม่นับงบ) เป็น screen · **ไม่รัน** robustness และ stress ก่อน holdout · ไฟล์ holdout: select ชุดที่ freeze 1 ครั้งต่อโครงสร้าง + robustness (10/8/12 ตามเพื่อนบ้าน) + stress 1 + long_only + random_entry · งบที่นับรวมทั้ง H001 = 18 + 30 + 3 = 51 ≤ 63 (สำรองรันซ้ำ 12) ตรงตัวอักษรของ H001 · screen จึงได้แค่ stop หรือ insufficient (แถว 3 และ 5 เป็น none) ซึ่งตั้งใจ: screen ไม่ใช่คำตัดสิน
2. robustness/stress ก่อน holdout ไม่นับใน 14/63 (ไฟล์ holdout นับงบของตัวเอง) · ได้ screen ครบทุกแถว แต่เป็นการตีความงบของ H001 หลังลงทะเบียน
Why (ทางที่แนะนำ): ไม่ต้องตีความงบใหม่ · ผลที่นับคือ holdout อยู่แล้ว (H001 ข้อ 8)
Review when: ก่อนอนุมัติ contract SLICE-R1

## D-017 registry ของรันบน holdout บน acquisition host (CORE-008 Plan 5 (ง), review r4 F44) — 2026-10-24 — accepted ตามที่เสนอ (เจ้าของ ~20:0x "เอาที่ดีที่สุด")
Decision ที่เสนอ: ไฟล์ registry ของ holdout แยกจากไฟล์ก่อน holdout และอยู่บน acquisition host (Windows VPS) · มี select ได้ **1 ครั้งต่อโครงสร้าง** ด้วย params ที่ freeze ตาม D-014 และ setup เดียวกับไฟล์ก่อน holdout (code_commit, sizer_label, equity, rollover, กฎเวลา, cost_model) · โค้ดของ CORE-008 อนุญาต select 6 ชุดต่อไฟล์ จึงต้องบังคับข้อนี้ใน contract ของ acquisition host หลัง ENV-1 (เช่น ตรวจ params กับรายการที่ freeze ก่อนรัน) · หลังประเมินเสร็จ คัดลอกไฟล์ registry ของ holdout (มีแต่สรุปผล ไม่มีข้อมูลราคา) เข้า repo เป็นหลักฐาน · หลังจากนั้นห้ามปรับ H001 ต่อ ไอเดียใหม่ = H ใหม่
ทางอื่น: ไม่จำกัด select บน holdout (ใช้งบ 6 ชุดของโค้ด) · ไม่แนะนำ เพราะเลือกชุดบน holdout ได้ ซึ่งผิดหลักของ holdout
Review when: ร่าง contract ENV-1 และ contract ของ acquisition host

## D-018 เงื่อนไขของการรัน R1 (CORE-008 Plan 5 (ฉ), review r3 F34, F42) — 2026-10-24 — accepted ตามที่เสนอ (เจ้าของ ~20:0x "เอาที่ดีที่สุด")
Decision ที่เสนอ:
- ห้ามแก้ `src` ตั้งแต่บรรทัด started แรกของ H001 ในไฟล์ registry จนประเมินไฟล์นั้นเสร็จ · `code_commit` = commit ล่าสุดที่แตะ `src` (`git log -1 --format=%H -- src`) · ถ้าจำเป็นต้องแก้ (เช่น bug) ให้เริ่มไฟล์ registry ใหม่และบันทึกเหตุผลใน PROGRESS ก่อนรันต่อ (รันในไฟล์เดิมนับงบไปแล้ว)
- หนึ่งไฟล์ registry มีโปรเซสของ runner เขียนได้ครั้งละหนึ่งโปรเซส (โค้ดไม่ล็อกไฟล์)
- `base_run_id` ของทุกรันที่ไม่ใช่ select มาจากกฎ D-014 เท่านั้น
- เวลาที่คาด: baseline ≈ 1 ชั่วโมงต่อโครงสร้างที่ขนาด R1 (`docs/evidence/CORE-008.md`) · ถ้าต้องเร็วกว่านี้เป็นงานแยกของ backtest
Why: ทำให้งบและคำตัดสินมาจากโค้ดและข้อมูลชุดเดียว · ป้องกันการเลือกฐานหลังเห็นผล
Review when: ก่อนอนุมัติ contract SLICE-R1

## D-019 ระยะเวลาเก็บ holdout และ registry (SPEC Q-12) — 2026-10-24 — accepted ตามที่เสนอ (เจ้าของ ~20:0x "เอาที่ดีที่สุด") · SPEC Q-12 ปิดแล้ว
Decision ที่เสนอ:
- registry (`research/registry/*.jsonl` และไฟล์ holdout ที่คัดลอกเข้ามา): เก็บตลอดอายุโปรเจกต์ · append-only, commit แล้ว (เล็ก, เป็นหลักฐานของทุกคำตัดสิน)
- holdout ดิบและ snapshot ของ holdout บน VPS: ปิดผนึกตลอดอายุโปรเจกต์ หรืออย่างน้อยจนกว่าทุกสมมติฐานที่ใช้ cutoff 2025-01-01 จะมีคำตัดสิน · ลบได้เฉพาะเมื่อเจ้าของตัดสินและบันทึกใน DECISIONS
- snapshot ก่อน holdout (train/validation) พร้อม manifest และ SHA256: เก็บตลอดอายุโปรเจกต์ เพื่อรันซ้ำได้
Why: ไฟล์เล็ก ต้นทุนเก็บต่ำ แต่หายแล้วพิสูจน์ผลย้อนหลังไม่ได้
Review when: พื้นที่บน VPS ไม่พอ หรือเปลี่ยนผู้ให้บริการ VPS

## D-020 `research` ไม่ import `data` ทั้งแพ็กเกจ · R1 โหลด snapshot ใน `app` — 2026-10-24 — accepted: ทางเลือก 1 (เจ้าของ ~20:0x "เอาที่ดีที่สุด") · แก้แถว `research` และ `app` ใน `docs/architecture.md` ข้อ 8 แล้ว
Context: `docs/architecture.md` ข้อ 8 ให้ `research` import `data.snapshot` ได้ แต่ contract CORE-008 (Invariants) ห้ามทั้งแพ็กเกจ `data` และ architecture test ของ CORE-008 บังคับตาม contract (merged) · R1 ต้องโหลด snapshot แล้วส่งแท่งให้ `research`
ทางเลือก:
1. **(แนะนำ)** คง `research` ไว้ไม่ import `data` · สคริปต์ R1 ใน `app` (หรือ contract SLICE-R1) โหลด snapshot ด้วย `data.snapshot` (ตรวจ hash, validation, aggregate) แล้วส่ง M1/M15 ให้ `run_variant`/`random_entry_baseline` · แก้แถว `research` ใน `docs/architecture.md` ข้อ 8 ให้ตรงกับ contract (ไม่มี `data.snapshot`)
2. แก้ contract และ architecture test ให้ `research` import `data.snapshot` ได้ (ตาม architecture.md เดิม) · ต้องมี patch ของ tests ล็อกและ review ใหม่
Why (ทางที่แนะนำ): `research` อ่าน/เขียนไฟล์ที่เดียว (registry) อยู่แล้ว การโหลดข้อมูลแยกไปอยู่ชั้นประกอบทำให้ทดสอบและตรวจ holdout guard ง่าย · ไม่ต้องแก้ tests ที่ merge แล้ว
Review when: ร่าง contract SLICE-R1

## D-021 ENV-1 ผ่านได้ก่อนมี holdout · ลำดับการตัดบน VPS · ช่องทางเดียวที่ส่ง snapshot ก่อน cutoff มาเครื่องวิจัย — 2026-10-25 — accepted: ทางที่แนะนำ ช่องทาง (a) (เจ้าของ 17:5x "อนุมัติทั้งหมด" ในแชท Claude หลัง contract review r5)
Context: architecture ข้อ 6.1 ด่าน ENV-1 เขียนว่า terminal, raw captures และ holdout "ย้ายไปแล้ว" แต่ AGENTS.md ห้ามตัด holdout ก่อน ENV-1 ผ่าน จึงยังไม่มี holdout ให้ย้าย · SPEC Q-08 ให้ระบุลำดับการตัดบน VPS ใน ENV-1 · ENV-001 ปิดทุกช่องทางไฟล์จาก VPS (drive redirection, clipboard แบบไฟล์, sync, share) แต่ R1 ต้องได้ snapshot ก่อน cutoff (train + validation ≈ 2.4 ล้านแท่ง M1) จากเครื่องที่ดึงข้อมูล (`docs/reviews/ENV-contracts-r1.md` F4, F6)
Decision ที่เสนอ:
1. **ความหมายของ ENV-1:** ผ่านเมื่อ ENV-001, SPIKE-002, ENV-002 ผ่านครบ **โดยยังไม่มี holdout** · ข้อ "ย้าย holdout ไปแล้ว" ของ 6.1 หมายถึงลำดับในข้อ 2 ซึ่งทำหลัง ENV-1 บน VPS เท่านั้น (แก้ถ้อยคำ 6.1 ตอนบันทึก ENV-1 ผ่าน) · raw captures ของ SPIKE-001 ใน repo เป็น metadata ไม่มีชุดราคา (`spikes/SPIKE-001/results/*.json`)
2. **ลำดับการตัด (คำตอบ Q-08, contract ของ acquisition host บังคับ):** หลัง ENV-1 บน VPS เท่านั้น: ดึง M1 ด้วย `data.acquire` → validation (CORE-005) → แบ่งที่ `time_utc` 2025-01-01T00:00:00Z ภายใต้กฎเวลาที่ระบุ version → ส่วนตั้งแต่ cutoff เขียนลง vault นอก repo, บันทึก SHA-256 ในหลักฐาน, ปิดผนึกตาม D-019 · **รายงาน validation ของส่วนตั้งแต่ cutoff อยู่ใน vault ด้วย ไม่ส่งออก** → ส่วนก่อน cutoff เป็น snapshot + manifest (`period_end_utc` ≤ cutoff) → ส่งตามข้อ 3 → research host รัน `sochron.app.envcheck` ได้ PASS
3. **ช่องทางส่ง snapshot ก่อน cutoff:**
   - **(a) แนะนำ:** เจ้าของทำเองครั้งละครั้ง และปิด session ของ agent ก่อนเปิด RDP: บน VPS เปิด policy ของ drive redirection ชั่วคราว → เชื่อมด้วยไฟล์ .rdp ที่ redirect เฉพาะไดรฟ์เดียว ซึ่ง map ด้วย `subst` ไปที่โฟลเดอร์รับไฟล์ **`<repo>/data/transfer/`** (อยู่ใน data dirs ของ envcheck · loader ของ R1 อ่านเฉพาะ data dirs ของ `ResearchRoots` ชุดเดียวกับที่ envcheck ตรวจในรอบนั้น ตาม ENV-002 "งานที่ส่งต่อ" · `data/` ถูก gitignore) → คัดลอกเฉพาะไฟล์ที่อยู่ใน manifest ที่ `period_end_utc` ≤ cutoff → ตัดการเชื่อมต่อ → ปิด policy → `subst /d` → รัน `host_report.py` บน VPS (PASS) และ envcheck บนเครื่องเจ้าของ (PASS) · บันทึกวันที่ รายการไฟล์ และ SHA-256 ในหลักฐาน · loader ของ R1 ตรวจ SHA-256 กับ manifest ก่อนใช้ · (ต้องยืนยันตอนเขียน runbook ว่า mstsc redirect ไดรฟ์จาก `subst` ได้ ถ้าไม่ได้ ใช้ไดรฟ์ VHD ขนาดเล็กที่ mount ไว้ที่โฟลเดอร์เดียวกันแทน)
   - (b) ลิงก์ดาวน์โหลดหมดอายุจาก object storage ของผู้ให้บริการ · ไม่แนะนำ: เพิ่มบริการภายนอกและ credential
   - (c) GitHub (release/LFS) · ห้าม: ข้อมูลตลาดห้ามอยู่ใน git (`.gitignore`, Handbook ch.19)
4. **การไหลอื่นจาก VPS มาเครื่องวิจัย:** เป็นข้อความเท่านั้น ผ่าน clipboard แบบข้อความ หรือพิมพ์ด้วยมือถ้าเจ้าของเลือกปิด clipboard ใน ENV-001 (ค): ผลข้อความที่ runbook ของ ENV-1 ระบุชื่อไว้ เช่น รายงานของ `host_report.py`, JSON ของ probe ของ SPIKE-002, ค่าของ sentinel (ชื่อ, ขนาด, SHA-256, token, vault path), ผลของ `Get-FileHash` และ `w32tm`, รุ่นของ uv ที่ติดตั้ง · ไม่มีชุดราคา จำนวนแท่ง ช่องว่าง หรือ timestamp ของ tick หลัง cutoff ยกเว้น `first_tick_utc` ระดับวันของ SPIKE-002 (SPIKE-002 Invariants) · ไฟล์ registry ของ holdout ที่ D-017 ให้คัดลอกเข้า repo หลังประเมิน ใช้ช่องทาง (a) และการตรวจซ้ำแบบเดียวกัน · การไหลอื่นต้องตัดสินเพิ่มใน DECISIONS
Why: ทำตาม AGENTS.md (ไม่ตัด holdout ก่อน ENV-1) โดยไม่ทิ้งเงื่อนไขของ 6.1 · ช่องทางเดียวที่เปิดชั่วคราวมีคนเฝ้า มีรายการไฟล์และการตรวจซ้ำ จึงไม่ทำลายด่านหลังผ่าน
Review when: ร่าง contract ของ acquisition host · เปลี่ยนผู้ให้บริการ VPS หรือวิธีเชื่อมต่อ
แก้โดย D-023 ข้อ 5 (2026-11-17, proposed): ข้อ 3 (a) เฉพาะฝั่งเครื่องเจ้าของบน macOS (`subst` + ไฟล์ `.rdp` ของ mstsc → folder redirection ของ Windows App) · ส่วนที่เหลือของ D-021 คงเดิม · มีผลเมื่อเจ้าของรับ D-023 · (D-023 accepted 2026-11-18 17:2x: มีผลแล้ว)

## D-022 ใช้ MetaTrader5 5.0.6231, numpy 2.5.4 และ tzdata 2026.5 ใน environment ชั่วคราวบน VPS สำหรับ SPIKE-002 — 2026-10-25 — accepted (เจ้าของ 17:5x "อนุมัติทั้งหมด" ในแชท Claude) · OSV ตรวจซ้ำในวันอนุมัติ 2026-10-25T09:56Z: ไม่พบ advisory ของทั้งสามแพ็กเกจ
Context: SPIKE-002 วัดซ้ำบน VPS แบบอ่านอย่างเดียว · D-009/D-010 อนุมัติแพ็กเกจเหล่านี้เฉพาะ SPIKE-001 และ architecture ข้อ 13a "การอนุมัติของ SPIKE ใช้ได้เฉพาะ spike" · AGENTS.md อนุญาตให้ SPIKE ใช้แพ็กเกจที่เจ้าของอนุมัติใน environment ชั่วคราวของ uv
Decision ที่เสนอ: ADMIT สำหรับ SPIKE-002 เท่านั้น บน VPS: `MetaTrader5==5.0.6231`, `numpy==2.5.4` (dependency ของ MetaTrader5), `tzdata==2026.5` (probe ใช้ zoneinfo) ด้วยคำสั่ง `uv run --no-project --python 3.12.15 --with MetaTrader5==5.0.6231 --with numpy==2.5.4 --with tzdata==2026.5 python spikes/SPIKE-002/probe.py --server … --login-suffix … --valid-until … --clock-sync …` (argument ครบตาม SPIKE-002) · ไม่เข้า `pyproject.toml`/`uv.lock`
Why: ชุดเดียวกับที่ SPIKE-001 รันผ่านแล้ว · OSV query 2026-10-25T08:49Z ไม่พบ advisory ของทั้งสามรุ่น (คำตอบว่าง `{}`)
Conditions: หลักฐานของ SPIKE-002 แสดงรุ่นที่ import จริง · **uv บน VPS ≥ 0.13.4** (ENV-001 (ง)) บันทึกใน `docs/tooling/registry.md`: คำสั่ง `uv run --with` นี้ไม่มี lockfile จึงพึ่งการตรวจ TLS ของ uv ซึ่ง advisory GHSA-hq85-5cpj-mr62 ของ 0.13.0 กระทบ (เหตุผลที่ D-013 รับ advisory ไว้ใช้ไม่ได้ที่นี่) · ตรวจ OSV อีกครั้งในวันที่เจ้าของอนุมัติ · รุ่นใหม่ของ MetaTrader5 ต้อง admission ใหม่ · การใช้ MetaTrader5 ในโค้ดของโปรเจกต์ (`broker` adapter) ต้องผ่าน admission ระดับโปรเจกต์แยก
Review when: SPIKE-002 จบ · advisory ใหม่ · ร่าง contract ของ `broker`/`data.acquire`

## D-023 research host ย้ายจากเครื่อง Windows 11 เป็นเครื่อง Mac (macOS, arm64) — 2026-11-17 — accepted 2026-11-18 17:2x by the owner's blanket permission of 2026-11-18 11:2x, together with contract ENV-002 v2.6, after contract review r7 (`docs/reviews/ENV-002-contract-v2-r7.md`) said ready for both · ทาง 1 ของข้อ 2 · เจ้าของยกเลิกได้จนถึงก่อน merge · (เดิม: proposed; เจ้าของเลือกทิศทาง "Mac เครื่องนี้" ในแชท Claude 2026-11-17 ราว 22:2x · รอเจ้าของรับรองทั้งฉบับพร้อม contract ENV-002 v2.x · ถ้อยคำแก้ตาม `docs/reviews/ENV-002-contract-v2-r1.md` (F2, F9, F13, F15, F17, F18, F20, F24) และ `-r2.md` (F17, F24, F37) เมื่อ 2026-11-18)
Context: เจ้าของย้ายงานของโปรเจกต์จากเครื่อง Windows 11 มาเครื่อง Mac เมื่อ 2026-11-17 และ Claude Code กับ Codex ทำงานบน Mac แล้ว · `docs/architecture.md` ข้อ 6.1 นิยาม research host ว่า "เครื่องเจ้าของ ที่ Claude และ Codex ทำงาน" Mac จึงเป็น research host ตามนิยามอยู่แล้ว แต่ contract ENV-002 v1.9 ผูกกับ Windows: research identity = บัญชีผู้ใช้ Windows, `sochron.app.envcheck` อ่านข้อเท็จจริงด้วย `ctypes.WinDLL`/`winreg`/`ProgramFiles*`/`%APPDATA%\MetaQuotes` และ runbook ใช้ PowerShell, mstsc, `cmdkey` · อ่านโค้ดแล้ว (`src/sochron/app/envcheck.py` บรรทัด 599–600, 643–746, 756–759) บน macOS ตัวตรวจให้ UNKNOWN เสมอ `require_research_host` จึงปฏิเสธทุกครั้งและ R1 เริ่มไม่ได้ · เครื่อง Windows เดิมยังมี MT5 terminal, `%APPDATA%\MetaQuotes` (history cache รวมช่วงหลัง cutoff), clone ของ repo พร้อม worktree สองตัว, `docs/proposals/` (gitignore) และ memory ของ Claude Code (โฟลเดอร์ `memory/` ของโปรเจกต์นี้ใต้ `.claude/projects/` ใน home ของผู้ใช้) · วัดบน Mac 2026-11-17: suite ผ่าน 3692 ที่ `c97aac6`, symlink ใต้ repo มี 3 ตัวและอยู่ใต้ `.venv/bin/` ทั้งหมด (`python`, `python3`, `python3.12`), filesystem ที่ mount อยู่มีแต่ `apfs`, `devfs`, `autofs`, ไม่มีแอป `MetaTrader*` ใน `/Applications` และ `~/Applications`, `SF_DATALESS` = `0x40000000` (`sys/stat.h` ของ SDK; Python 3.12 ไม่มีค่าคงที่นี้ใน `stat`) · control self-tests ล้ม 2 จาก 76 บน Mac
Decision ที่เสนอ:
1. **research host = เครื่อง Mac เครื่องเดียว** · research identity = บัญชีผู้ใช้ macOS ของเจ้าของบน Mac รวมทุกโปรเซสที่ agent เปิด · ข้อกำหนดของข้อ 6.1 ไม่เปลี่ยน (ไม่มี MT5 terminal, terminal cache, ทางดึงข้อมูลจากโบรกเกอร์ หรือ holdout บนเครื่องนี้) · VM หรือ container ใดๆ บน Mac (Windows หรือ Linux; Parallels, VMware Fusion, UTM, VirtualBox, Docker Desktop, OrbStack, colima/Lima) ที่มี MT5 หรือ Wine และบัญชีผู้ใช้ macOS อื่นบนเครื่องเดียวกันที่มี MT5 ถือว่าอยู่บน research host ตามข้อ 6.1 ("VM บนเครื่องเดียวกัน ไม่ถือว่าอยู่นอกเครื่องวิจัย") · (review r1 F17) D-023 ไม่ได้ทำให้ ENV-1 ผ่าน: ข้อห้ามของข้อ 6.1 "ระยะนี้" (ไม่ตัด holdout, ไม่ ingest, ไม่ทดลองกลยุทธ์) ยังใช้จนกว่า ENV-001, SPIKE-002 และ ENV-002 ฉบับ macOS ผ่าน
2. **เครื่อง Windows เดิม** (เจ้าของเลือกหนึ่งทาง):
   - **ทาง 1 (แนะนำ; contract ENV-002 v2.x เขียนตามทางนี้ตามการมอบอำนาจของเจ้าของ 2026-11-18 และเจ้าของยืนยันตอนรับ D-023 · review r4 F51 ของ contract: การรับ D-023 บันทึกภายใต้คำตอบของเจ้าของ 2026-11-18 11:2x เมื่อ contract review ว่าพร้อม และเจ้าของยกเลิกได้จนถึงก่อน merge): เลิกใช้กับโปรเจกต์นี้และล้าง** · ไม่เปิด session ของ Claude Code หรือ Codex กับ repo นี้บนเครื่องนั้นอีก · ลำดับ: ย้าย `docs/proposals/` และ memory มา Mac พร้อมตรวจ SHA-256 (review r1 F15: ย้ายด้วยรายการไฟล์ที่ระบุชื่อเท่านั้น ไม่ใช้ Migration Assistant และไม่คัดลอกทั้งโฟลเดอร์ผู้ใช้ เพราะ `AppData\Roaming\MetaQuotes` มี cache ของช่วงหลัง cutoff) → ยืนยันว่าทุก branch และ worktree push แล้ว → หลัง SPIKE-002 ผ่านบน VPS ถอน MT5 terminal และลบ `%APPDATA%\MetaQuotes` (ขั้นเดิมของ runbook ENV-002 ข้อ 2.1–2.2 ซึ่ง v2.x ย้ายไปหัวข้อ "เครื่อง Windows เดิม" ท้าย runbook; ทำครั้งเดียว) → ลบ clone และ worktree · หลักฐานเป็นคำยืนยันของเจ้าของพร้อมเวลาตามลำดับของ AC-03 ข้อ 7 ใน contract ENV-002 พร้อมรายงานของ envcheck ตัวอ่าน Windows หนึ่งรอบโดยไม่ใส่ sentinel ก่อนลบ clone (review r2 F37: `terminal_install`, `terminal_data`, `network_shares` ต้องเป็น PASS) · (review r1 F13) เครื่องนี้ต้องไม่ถูกใช้เชื่อมต่อ VPS หรือ console ของผู้ให้บริการเลยตั้งแต่เช่าจนถึงวันล้าง ถ้าเคยเชื่อมต่อ เจ้าของตรวจ `cmdkey /list`, Saved credentials ของ mstsc, ไฟล์ `.rdp` และรหัสที่ browser บันทึกไว้เองก่อนล้าง
   - ทาง 2: คงเป็น research host ตัวที่สอง: ต้องผ่าน envcheck ตัวอ่าน Windows และ break-it test ทั้งสองเครื่องก่อนทุก R1 · ไม่แนะนำ: งานเพิ่มสองเท่าและมีสอง identity ให้เฝ้า
   - ทาง 3: ปล่อยไว้ตามเดิมโดยไม่ล้าง: เจ้าของรับความเสี่ยงว่ามีเครื่องของตัวเองที่ถือข้อมูลช่วงหลัง cutoff และเคยมี agent ทำงาน · ไม่แนะนำ
3. **envcheck:** เพิ่มตัวอ่าน darwin (ตัวอ่านข้อเท็จจริงของ macOS) ข้างตัวอ่าน Windows เดิม (เลือกตาม `sys.platform`) · ตัวอ่าน Windows และกรณีที่ล็อกของ v1.9 คงไว้ทุกกรณี; ตัวตรวจ AC-06 ถูกขยายให้รับรูป ctypes ของ darwin ตาม contract ENV-002 v2.x (review r1 F2: ไม่มีข้อนี้ตัวอ่าน darwin อ่านโปรเซสและ mount ไม่ได้) · platform อื่น (เช่น Linux) อ่านจาก OS จริงไม่ได้ = UNKNOWN ไม่มีวัน PASS · รายละเอียดอยู่ใน contract ENV-002 v2.x · ทางที่ไม่เลือก: เขียนใหม่ให้เหลือ macOS อย่างเดียว (ต้องรื้อ tests ที่ล็อกและ review ใหม่ทั้งหมด), ตัวอ่าน POSIX กลาง (กฎของ macOS กับ Linux ต่างกันและ Linux ไม่ใช่ research host)
4. **กฎตรวจ MT5 บน macOS** มาจากเอกสาร ไม่ได้มาจากการติดตั้ง (ห้ามติดตั้ง MT5 บน research host): หน้า help ทางการของ MetaQuotes "Installation on Mac OS" (https://www.metatrader5.com/en/terminal/help/start_advanced/install_mac) ระบุโฟลเดอร์ `~/Library/Application Support/net.metaquotes.wine.metatrader5/drive_c/Program Files/MetaTrader 5` และโฟลเดอร์ `~/Library/Application Support/Metatrader 5` · คู่มือของโบรกเกอร์รายอื่นระบุ `~/Library/PlayOnMac/wineprefix/…` สำหรับการติดตั้งแบบ PlayOnMac (ชื่อโฟลเดอร์ตาม source ของ PlayOnMac) · ผู้ตรวจ contract เปิดหน้าทางการ 2026-11-17 แล้ว (review r1 F9): โฟลเดอร์ทั้งสองตรงตามหน้า (หน้าเขียน `Metatrader 5`) · หน้าไม่ระบุชื่อ .app และไม่มีคำว่า `terminal64.exe`; ชื่อแอป `MetaTrader 5` มาจากแหล่งบุคคลที่สาม
5. **ช่องทางส่ง snapshot ของ D-021 ข้อ 3 (a) บน macOS:** แก้ D-021 ข้อ 3 (a) เฉพาะฝั่งเครื่องเจ้าของ (D-021 ที่เหลือคงเดิม; review r1 F17): แทน `subst` + ไฟล์ `.rdp` ของ mstsc ด้วยการ redirect โฟลเดอร์เดียวคือ `<repo>/data/transfer/` ใน Windows App ของ macOS (Devices → edit → Folders → Redirect folders; เอกสาร Microsoft: https://learn.microsoft.com/windows-app/device-audio-folder-redirection-teams) · ขั้นอื่นของ D-021 ไม่เปลี่ยน (ปิด session ของ agent ก่อน, เปิด policy บน VPS ชั่วคราว, คัดลอกเฉพาะไฟล์ใน manifest ที่จบไม่เกิน cutoff, ปิด policy, เอา redirect ออก, รัน `host_report.py` และ envcheck ให้ PASS, บันทึกรายการไฟล์และ SHA-256) · เงื่อนไขเดิมของ D-021 ยังอยู่: ต้องยืนยันก่อนใช้จริงว่า redirect ได้เฉพาะโฟลเดอร์นั้น ถ้าไม่ได้ต้องตัดสินใหม่ · (review r1 F18) เพิ่ม `<repo>/data/transfer/` โดยไม่ติ๊ก Read-only (VPS เขียนลงโฟลเดอร์นี้) และเอาออกหลังเสร็จ · ก่อนเปิดช่องทาง: envcheck บน Mac เป็น PASS และ `data/transfer/` ว่าง · การยืนยันก่อนใช้จริง (บันทึกผลใน contract ของ acquisition host) ต้องมีอย่างน้อย: (T1) policy ปิดและ redirect เปิด → ใน session `net view \\tsclient` ไม่มี share (T2) policy เปิด → `net view \\tsclient` มี share เดียว และจาก share นั้นเข้าไฟล์อื่นของ repo ไม่ได้ (T3) item `clipboard` ของ `host_report.py` ยังเป็น PASS ระหว่าง policy เปิด (T4) หลังเสร็จ: รายการ PC ใน Windows App ไม่มีโฟลเดอร์ใน Folders, เชื่อมใหม่แล้ว `net view \\tsclient` ไม่มี share, และรายการไฟล์ใต้ `data/transfer/` เท่ากับ manifest (ชื่อและ SHA-256) · ข้อใดไม่ผ่าน = ช่องทางนี้ยังไม่อนุมัติ
6. **ขั้นฝั่งเครื่องเจ้าของใน runbook ทั้งสาม** ต้องมีฉบับ macOS: ทดสอบพอร์ตด้วย `nc -vz`, ทดสอบ SMB ตาม AC-03 (3) ของ contract ENV-002 (`smbutil view -g -N`, ไม่ใช้ Finder), RDP ด้วย Windows App, และการตรวจรหัสที่บันทึกไว้ (รายการ Credentials ใน Windows App และ Keychain Access) ซึ่ง**เจ้าของทำเองเท่านั้น** agent ห้ามอ่าน Keychain · ส่วนของ ENV-002 อยู่ใน contract ENV-002 v2.x · ส่วนของ ENV-001 (runbook ข้อ 7, 8, 10 และถ้อยคำของ AC-03, AC-04) เป็น contract revision แยกของ ENV-001 ที่ต้องเสร็จก่อนเช่า VPS
Why: ตรงกับนิยามของข้อ 6.1 และข้อกำหนดของข้อ 6.1 ไม่เปลี่ยน · (review r1 F17) ถ้อยคำของ `docs/architecture.md` ที่ต้องแก้ตอนบันทึก ENV-1 ผ่าน: ข้อ 2 แถวเครื่องพัฒนา, แผนภาพข้อ 6 ("owner PC"), ข้อ 6.1 "ระยะนี้" · trigger ของ D-001 (บรรทัด Review when: "ต้องย้ายไป host ที่ไม่ใช่ Windows"; `docs/architecture.md` ข้อ 5) ไม่ถูกแตะ เพราะ terminal และ `MetaTrader5` ยังอยู่บน Windows VPS · แพ็กเกจ `MetaTrader5` มี wheel เฉพาะ Windows จึงติดตั้งบน Mac ไม่ได้ · (review r1 F20) ทางอื่นด้วย Python (bridge ไปยัง terminal ใต้ Wine หรือ VM, API ของบริการ cloud) ยังเป็นไปได้ และถูกครอบด้วยกฎ terminal, คำยืนยันเรื่อง VM และกฎห้ามใช้ข้อมูลจากเว็บ ไม่ใช่ด้วยแพลตฟอร์ม · ทาง 1 ของข้อ 2 เหลือ research identity เดียวให้ตรวจ · ทางเพิ่มตัวอ่านไม่ทำให้ tests ที่ล็อกของ v1.9 เสียความหมาย
Consequences และงานที่ตามมา (แต่ละข้อเป็นงานของตัวเอง ไม่อยู่ใน ENV-002 v2.x):
- patch D-006 ให้เจ้าของสำหรับ `AGENTS.md` และ `CLAUDE.md` (ล็อก): บรรทัด Environment, "no system Python", Git Bash, `bash.exe`, และคำสั่ง Python tests ที่บน macOS ต้องตั้ง `PYTHONTZPATH=""` ให้ `zoneinfo` ใช้ `tzdata==2026.5` เหมือน CI (D-013 amendment; วัด 2026-11-17: ไม่ตั้งแล้ว `zoneinfo.TZPATH` ชี้ `/usr/share/zoneinfo` รุ่น 2026f)
- `docs/tooling/registry.md` และ `compatibility.md`: แถวของเครื่องมือบน Mac (uv 0.13.5, Node v26.7.0, git 2.54.0, zsh 5.9, bash 3.2.57, Claude Code และ Codex รุ่น darwin-arm64) และ P25 (`/verify-agent-setup`) บน macOS · uv บน Mac เป็น 0.13.5 ขณะที่ CI ยังเป็น 0.13.0: งานติดตามของ D-013 (ยก uv ≥ 0.13.4 ทั้งเครื่องและ CI) ยังเปิด และวัดแล้วว่า `uv sync --locked` ด้วย 0.13.5 ไม่เปลี่ยน `uv.lock`
- งาน FIX ของ controls (Q6, High, งานแยก): `scripts/controls/check-locked-paths.mjs` ผ่านเงียบเมื่อถูกเรียกผ่าน symlink (ทำซ้ำได้บน Mac), test F22 สมมติ filesystem ที่แยกตัวพิมพ์, `guard-bash` ยังไม่รู้จักรูปแบบ redirect ของ zsh (`>!`, `>>!`, `>|`), กฎ ask ไม่มี `brew` · จนกว่างานนี้เสร็จ คำสั่ง "Control tests" บน Mac เป็น FAIL 74/76 และรายงานทุกฉบับต้องเขียนตามจริง
- ENV-001 contract revision สำหรับขั้นฝั่งเครื่องเจ้าของ (ข้อ 6)
Review when: เจ้าของกลับไปใช้ Windows หรือเพิ่มเครื่องที่ agent ทำงาน · MetaQuotes เปลี่ยนวิธีติดตั้งบน macOS หรือออก wheel ของ `MetaTrader5` สำหรับ macOS · เปลี่ยนโปรแกรม RDP บน Mac · ร่าง contract ของ acquisition host

## D-024 วิธีที่ผู้เขียน tests ที่เป็น Claude ทำ patch ของ D-006 · รับ patch tests ของ ENV-002 v2.x ที่ทำด้วยการเลี่ยง deny rule — 2026-11-18 — accepted: ทาง (a) (เจ้าของเลือกในกล่องคำถามของแชท Claude 2026-11-18 ราว 19:5x ที่ถามข้อนี้โดยระบุชื่อ หลัง tests review r1 F5)
Context: ตาม decision (ซ) ของ ENV-002 ผู้เขียน tests เป็น Claude session ใหม่แบบ headless · deny rule `Edit(**/tests/acceptance/**)` ใน `.claude/settings.json` ตรงกับทุก path รวม scratch นอก repo · รอบ ENV-002 v2.x (`docs/handoff/ENV-002-v2-tests.md` ข้อ 10) ผู้เขียนถูกปฏิเสธการเขียนลงสำเนา scratch แล้วเขียนเนื้อหาเดียวกันด้วยชื่อแบนในโฟลเดอร์ staging นอก repo และประกอบ patch ด้วย `git diff --no-index` · ยังรัน red run ซ้ำอีกรูปหนึ่งหลังถูกปฏิเสธ 1 ครั้ง และรัน `git apply --check` ต่อท้าย `cd` แทนคำสั่งเดี่ยว · tests review r1 (`docs/reviews/ENV-002-tests-v2-r1.md` F5, Medium, กระบวนการ): CLAUDE.md ห้ามเลี่ยง block ด้วยการเปลี่ยนชื่อหรือเครื่องมืออื่น · ไฟล์ทั้ง 7 ตรง hash ของ handoff ทุกไบต์ ผู้ตรวจอ่านครบทุกบรรทัด และไฟล์ที่ล็อกใน repo เปลี่ยนผ่านการ apply ของ D-006 เท่านั้น
Decision:
1. รับไฟล์ที่ apply จาก `docs/proposals/ENV-002-v2-tests.patch` (SHA-256 `3cbb6b57…3725`) และ commit เป็นสถานะ red ตามที่เป็น
2. วิธีที่อนุญาตสำหรับผู้เขียน tests ที่เป็น Claude ในการทำ patch ของ D-006: เขียนไฟล์ test ใหม่และไฟล์ที่แก้ในโฟลเดอร์ staging นอก repo (scratchpad ของ session) ที่ path ไม่ตรง deny rule ใด แล้วประกอบ patch ด้วย `git diff --no-index` (path ของ repo ในหัว patch) และส่ง hash ใน handoff · brief ของผู้เขียนคนถัดไประบุวิธีนี้ก่อนเริ่ม จึงไม่ชน block · block ที่ยังเกิดขึ้นหลังจากนั้นใช้กฎเดิมของ CLAUDE.md: หยุดและรายงาน ไม่ลองรูปอื่น
3. บันทึกเป็นการละเมิด (ข้อ 2 ไม่ยกเว้นให้): การรัน red run ซ้ำอีกรูปหลังถูกปฏิเสธ และ `git apply --check` ที่ไม่ได้รันเป็นคำสั่งเดี่ยว
4. ลบโฟลเดอร์ scratch ของผู้เขียน (`v2tests/` ใน scratchpad ของ session ที่เรียกผู้เขียน) หลัง commit · patch ใน `docs/proposals/` (gitignore) คงไว้เป็นหลักฐาน
Why: deny rule นี้กันไม่ให้ผู้ implement แก้ไฟล์ที่ล็อกใน repo · งานของผู้เขียน tests คือเขียนไฟล์เหล่านั้น และผลงานเข้า repo ได้ทางเดียวคือ D-006 (Claude apply, ตรวจ hash, ผู้ตรวจ tests session ใหม่, label ของเจ้าของบน PR) · การทำ byte เดิมซ้ำด้วย session ใหม่ไม่เพิ่มความมั่นใจในตัวไฟล์และใช้งบ session ที่ไม่เหลือ · การตั้งชื่อวิธีไว้ก่อนทำให้ผู้เขียนครั้งหน้าไม่ต้องตัดสินใจเองเมื่อเจอ block · ทางที่ไม่เลือก: (b) ทิ้ง patch แล้วให้ session ใหม่ทำซ้ำด้วยวิธีที่เจ้าของระบุ (c) รอ Codex บน Mac ตาม D-002 (ต้องผ่าน P25 ก่อน)
Review when: Codex เป็นผู้เขียน tests บน Mac ได้ (ค่าเริ่มของ D-002) · deny rule หรือ hook ของ path ที่ล็อกเปลี่ยน · ผู้เขียน tests ต้องเขียนใน repo โดยตรง

## D-025 พัก hook `guard-bash` ชั่วคราวตามคำสั่งของเจ้าของ (CHORE-002) — 2026-11-18 — accepted (เจ้าของสั่งในแชท Claude ราว 20:4x: "guard-bash มึงเอาออกไปเลย … มันทำให้โปรเจกต์กูทำงานยาก … ค่อยมาไว้ทีหลังก็ได้")
Context: `guard-bash.mjs` ตรวจข้อความของคำสั่ง shell ก่อนรัน (D-004, D-006, FIX-002) · บน Mac หลัง D-023 มันบล็อกงานปกติหลายครั้ง: push จาก worktree ของ branch งานอีกตัว, `rm -rf` ในโฟลเดอร์ชั่วคราวของ session (D-024 ข้อ 4), คำสั่งที่มีวงเล็บของ `case` · (review `docs/reviews/CHORE-002-r1.md` F5) redirect แบบ zsh (`>!`, `>>!`, `>|`) ไม่ใช่การบล็อกเกิน แต่เป็นช่องที่ guard มองไม่เห็น (เขียน path ที่ล็อกผ่านรูปนี้ได้) · เจ้าของสั่งให้เอาออกก่อน แล้วค่อยนำกลับมาภายหลัง
Decision:
1. เอาแค่การลงทะเบียน `guard-bash` ออกจาก `.claude/settings.json` (7 บรรทัดใน `PreToolUse` กลุ่ม `Bash|PowerShell|Monitor`) ผ่าน D-006: patch `docs/proposals/CHORE-002-guard-bash-pause.patch` (SHA-256 `a94c73db…ce3a`) · ผลหลัง apply: 115 บรรทัด, 3074 bytes, SHA-256 `59463ffd…12c2`, Git blob `774b84a3…` ตรงกับไฟล์ที่คาดทุกไบต์ · ไฟล์ `.claude/hooks/guard-bash.mjs` และ self-test ของมันใน `scripts/controls/test-controls.mjs` คงไว้
2. ที่ยังทำงานเหมือนเดิม: hook `protect-paths` (Edit/Write/Read ของ path ที่ล็อกผ่านเครื่องมือไฟล์), `check-locked-after` ก่อนและหลังทุกคำสั่ง shell (รายงาน path ที่ล็อกที่เปลี่ยนหลังรัน แต่ย้อนไม่ได้), deny rule ทั้ง 29 ข้อ (สามข้อเป็นคำสั่ง shell: reset แบบ hard และ clean ของ git ที่ขึ้นต้นตรงตามรูปของ rule) และ ask rule 11 ข้อ (ติดตั้งแพ็กเกจ), hook ตอนเริ่ม session และ CI (`check-locked-paths.mjs` กับ label `owner-approved-control-change`)
3. (review r1 F2: ครบตามรายการใน `guard-bash.mjs` บรรทัด 3–13) ระหว่างพัก ไม่มีตัวกันอัตโนมัติก่อนรันสำหรับ: push ทุกรูปนอกจาก push แบบไม่ force ของ branch งานปัจจุบันด้วยคำสั่งเดี่ยว (รวม force, ลบ branch, หลาย ref, push ไป `main`) · commit, merge, rebase, cherry-pick, am, revert บน `main` · คำสั่งที่ทิ้งการแก้ทั้งหมด (checkout หรือ restore ทั้ง tree) · ลบ branch แบบบังคับ · ทิ้ง stash · การข้าม hook (no-verify, `commit -n`, `core.hooksPath`) · reset แบบ hard ที่สะกดต่างจากรูปของ deny rule (เช่นผ่าน `git -C`) · การเขียน path ที่ล็อกผ่าน shell (ยังถูกรายงานหลังรัน) · การอ่าน credential ด้วย shell · ลบแบบ recursive นอกโปรเจกต์ · SQL ที่ลบตารางหรือข้อมูล (DROP, TRUNCATE) · ดาวน์โหลดแล้วส่งเข้า shell · คำสั่ง PowerShell แบบ encoded · **กฎของ AGENTS.md, CLAUDE.md และ D-006 ไม่เปลี่ยน:** Claude ยังทำตามทุกข้อ (push แบบไม่ force ไป branch งานเท่านั้น, ไม่แตะ `main`, ไม่เขียน path ที่ล็อกนอก D-006, ไม่อ่าน credential, ไม่ลบนอกขอบเขตงาน) · (r1 F3) ระหว่างพัก ประโยคใน AGENTS.md และ CLAUDE.md ที่บอกว่ารูปเหล่านี้ "stay blocked" และว่า path ที่ล็อก "enforced by deny rules and PreToolUse hooks" หมายถึงกฎที่ agent ถือเอง ไม่ใช่ตัวบังคับของคำสั่ง shell · บรรทัดแรกของหัวข้อ "Current task" ใน PROGRESS.md บอกเรื่องนี้ให้ session ใหม่ (hook ตอนเริ่ม session พิมพ์บรรทัดนั้น)
4. (r1 F1: แทนข้อความเดิมที่บอกว่ามีผลเมื่อเริ่ม session ใหม่) **มีผลทันทีใน session ที่ทำการเปลี่ยน:** Claude Code อ่าน `.claude/settings.json` ใหม่เมื่อไฟล์เปลี่ยน (แบบเดียวกับแถว hot-reload ของ 2026-10-18 ใน `docs/tooling/compatibility.md`) · หลักฐาน: `rm -rf` ที่ `guard-bash` บล็อกราว 19:58 รันได้ราว 21:00 หลัง apply ราว 20:50 และผู้ตรวจ r1 ยืนยันด้วยคำสั่ง `echo … -encodedcommand` ที่ไม่ถูกบล็อก (ตัว guard ปฏิเสธคำสั่งนั้นเมื่อเรียกตรง)
5. commit อยู่บน branch `chore/ENV-002-macos-research-host` ซึ่งเป็น branch ที่ tree หลักใช้อยู่ และเข้า `main` พร้อม PR ของ ENV-002 · (r1 F6, คำถามของเจ้าของ) label `owner-approved-control-change` ของ PR นั้นจึงรับรองการพักนี้พร้อม tests ที่ล็อกของ ENV-002 · ร่างข้อความ PR ระบุ CHORE-002 และ D-025 ในหัวข้อ locked paths · review r1 เป็นของ Claude session ใหม่ (ผู้ตรวจของ v2.x ตาม (ซ) ของ ENV-002) · ถ้าเจ้าของต้องการ branch และ PR แยก หรือผู้ตรวจอื่น ให้บอก · **เจ้าของตอบในกล่องคำถามของแชท 2026-11-18 ราว 23:2x: "นับ review ของ Claude (Recommended)"**: review ของ Claude session ใหม่ของ CHORE-002 (`docs/reviews/CHORE-002-r1.md`) และ CHORE-003 (`docs/reviews/CHORE-003-r1.md`) นับเป็น review ของงาน ไม่ใช่แค่ pre-review แบบเดียวกับ (ซ) ของ ENV-002 · ที่วางคงเดิม คืออยู่บน branch และ PR ของ ENV-002
6. (review `docs/reviews/CHORE-003-r1.md` F1) ระหว่างพัก Claude ใช้คำสั่งรูปที่ guard ปฏิเสธหนึ่งครั้ง คือ `export GIT_INDEX_FILE=…; git read-tree HEAD && git apply --cached …` เพื่อคำนวณค่าที่คาดของ patch CHORE-003 · ขัดข้อ 3 ที่ Claude ต้องถือกฎของ D-006 เอง และเป็นแบบเดียวกับ D-024 ข้อ 3 (`git apply` ที่ไม่ใช่คำสั่งเดี่ยว) · ไม่มีผลต่อไฟล์: เขียนแค่ index ชั่วคราวใน scratch และ blob สองตัวใน `.git` · **เจ้าของรับในกล่องคำถามของแชท 2026-11-18 ราว 23:2x: "รับ (Recommended)"** · ต่อจากนี้ระหว่างพัก Claude ไม่ใช้รูปที่ guard ปฏิเสธโดยไม่ถามเจ้าของก่อน และบอกวิธีคำนวณค่าที่คาดก่อนใช้
Why: เจ้าของเป็นผู้ตัดสินเรื่อง control ของ repo ตัวเอง และสั่งตรงๆ · เอาออกแค่การลงทะเบียน จึงนำกลับได้ในบรรทัดเดียว · (r1 F4) control self-tests บน Mac: FAIL 74/76 คือสองข้อที่ล้มบน Mac อยู่แล้ว (D-023) · ไม่มี test ใดอ่านการลงทะเบียนของ `guard-bash` (สอง test ที่อ่าน `.claude/settings.json` ยังผ่าน)
Restore: ใส่ 7 บรรทัดเดิมกลับเป็นสมาชิกแรกของ `hooks` ในกลุ่ม `Bash|PowerShell|Monitor` ของ `PreToolUse` (เนื้อหาเดิมอยู่ใน patch ข้อ 1 หรือ `git show 02a5945:.claude/settings.json`) ผ่าน patch ของ D-006 · (r1 F1) ตรวจว่ากลับมาแล้วด้วยคำสั่ง `echo probe -encodedcommand` ซึ่งต้องถูกปฏิเสธพร้อมบรรทัด `Blocked by .claude/hooks/guard-bash.mjs` (เริ่ม session ใหม่เฉพาะเมื่อยังไม่ถูกปฏิเสธ) · ก่อนนำกลับ ควรปิดช่องของ redirect แบบ zsh และแก้กรณีที่บล็อกงานปกติข้างบน (งาน FIX ของ controls ตาม D-023)
Review when: เจ้าของสั่งให้นำกลับ · ก่อนงานแรกที่มีเส้นทางส่งคำสั่งไปโบรกเกอร์ (EXE) หรือก่อนเปิดให้ agent อื่นทำงานใน repo นี้

<!-- PLAN-004 (`docs/contracts/PLAN-004-r1-roadmap.md`): ชุดตัดสินก่อนเห็นข้อมูลรอบสองและเส้นทางสู่คำตัดสินแรกของ H001
ที่มา: Claude ร่าง 2026-11-28 จากการสำรวจแบบอ่านอย่างเดียว ตรวจหักล้างข้อเสนอ และตรวจซ้ำกับ main f952f6d บวก 3ae136b
ทำบนเครื่อง Windows เดิมตามคำสั่งตรงของเจ้าของ ซึ่งขัด D-023 ข้อ 2 และ CLAUDE.md บรรทัด 30 (ดู PROGRESS หัวข้อ Process deviations 2026-11-28)
ทุกข้อเขียนก่อนเห็นข้อมูลตลาดใดๆ ของ H001 และไม่แก้ไฟล์ H001
ข้อที่ตีความ H001 เจ้าของต้องรับเองเท่านั้น (contract CORE-008 บรรทัด 296) · ข้อที่ยังเป็น proposed รอชุดตัดสิน S1 ใน contract PLAN-004
pre-review r1 (Claude subagents 3 ตัว): `docs/reviews/PLAN-004-r1.md` · แก้ตาม F1–F34 แล้ว รอ session ใหม่บน Mac ตรวจซ้ำ -->

## D-026 วิธีอนุมัติตั้งแต่ 2026-11-28: เจ้าของรับเองแบบรวมชุด · Claude ทำเองได้เฉพาะงานกลไก — 2026-11-28 — proposed
สถานะ: เจ้าของเลือก "อนุมัติเองแบบรวมเป็นชุด (Recommended)" ในกล่องคำถามของแชท Claude ราว 10:0x บนเครื่อง Windows เดิม · คำถามนั้นอ้างถึงการมอบอำนาจ 2026-11-05 เท่านั้น จึงยังต้องให้เจ้าของยืนยันขอบเขตใน S1 ข้อ A1
ระดับ:
- ข้อนี้เปลี่ยนสิ่งที่ agent ทำเองได้ จึงเป็น Q6 (`docs/HANDBOOK-CORE.md:64`) ระดับ High
- เจ้าของตอบ A1 แยกโดยระบุชื่อ ไม่อยู่ใน "รับทั้งหมด"
- ก่อนรับต้องมี review ตาม `HANDBOOK-CORE.md:124` (Codex หรือการสลับ binding ที่เจ้าของบันทึกใน PROGRESS)
- ถ้อยคำในไฟล์ที่ล็อกที่ต้องแก้ตามข้อนี้ไปอยู่ใน FIX-003

Context:
- มีบันทึกการมอบอำนาจแบบเหมารวมอย่างน้อย 7 ครั้ง:
  - 2026-10-21 19:1x "ทำให้เสร็จเฉพาะใน phase ขั้นตอนนี้ แล้วก็มึงตัดสินเลยกูอนุญาติ" และ 19:3x "จัดการเริ่มเลยเอาเต็มระบบส่วนนี้" (contract CORE-002 บรรทัด 4)
  - 2026-10-24 ราว 07:0x "ทำให้เสร็จทั้งหมดเลย … เอา recommanded ทุกอัน" (PROGRESS)
  - 2026-11-05 13:4x "อนุมัติตาม recommended ไปเลย" (PROGRESS)
  - 2026-11-18 หลัง review r1 ของ contract ENV-002 v2: "อันไหนที่ว่าดีบอกทีจะได้ทำแล้วก็เอาไหนที่ว่าดีมึงตัดสินใจเองไปเลย …" (PROGRESS)
  - 2026-11-18 11:2x "มึงจัดการทั้งหมดให้เลยกูอนุญาติทั้งหมด" (contract ENV-002 บรรทัด 606–618)
  - 2026-11-18 ราว 20:4x "ทำให้เสร็จทั้งหมดเลย ที่เหลือแต่เรื่อง VPS กูจัดการเอง" (PROGRESS)
  - 2026-11-18 ราว 22:2x "มึงจัดการให้เลย" (PROGRESS)
- `docs/HANDBOOK-CORE.md:106` ช่อง Must not ของเจ้าของ: "delegate decisions to an agent"
- AGENTS.md บรรทัด 50: "Agents never approve…"
- ไม่มีเอกสารใดบน main ที่ประสานบันทึก "approved by delegation" กับข้อ 106
- contract CORE-008 บรรทัด 296: ค่าที่ตีความ H001 ไม่อนุมัติแทน

ทางเลือก:
1. **(แนะนำ)** ตั้งแต่ 2026-11-28 ใช้แทนการมอบอำนาจแบบเหมารวมทุกครั้งที่บันทึกไว้ก่อน 2026-11-28 (รายการข้างบน) · สิ่งที่ merge แล้วภายใต้การมอบอำนาจเดิมคงเดิม
   - เจ้าของรับเอง: contract ทุกตัวและทุก version, แผนของงาน High, ค่าที่ตีความ H001, dependency, งบ session ที่เกินกรอบของ contract, การรับความเสี่ยง, PR, label, merge
   - Claude ทำเองได้: เอกสาร, checkpoint, แก้ finding ระดับ Low, เปิด session ผู้เขียน test หรือผู้ตรวจภายในงบของ contract ที่เจ้าของรับแล้ว
   - Claude รวมเรื่องที่ต้องตัดสินเป็นแผ่นเดียวต่อรอบนั่ง และเจ้าของตอบได้แบบ "รับทั้งหมดยกเว้น…"
2. ใช้แทนเฉพาะงานที่เริ่มหลัง 2026-11-28 · การอนุญาต 11:2x ยังครอบงานที่เหลือของ ENV-1
3. ใช้แทนเฉพาะการมอบอำนาจ 2026-11-05 ตามที่ถามบนเครื่องเก่า · ไม่แนะนำ เพราะยังขัด HANDBOOK-CORE.md:106

Why (ทางที่แนะนำ): ตรงกับ HANDBOOK-CORE.md:106 และ AGENTS.md บรรทัด 50 · ลดรอบรอด้วยการรวมเรื่องเป็นชุด แทนการให้ agent ตัดสินเอง
ถ้ารับ: session บน Mac แก้ memory ของ Claude ที่อนุญาตการอนุมัติแทน ให้ตรงกับข้อนี้
Review when: ENV-1 ผ่าน · คำตัดสินแรกของ H001 · เจ้าของสั่งเปลี่ยน
บังคับใช้ใน: ทุก contract ที่เริ่มหรือแก้ตั้งแต่ 2026-11-28 · ถ้อยคำในไฟล์ที่ล็อกผ่าน FIX-003

## D-027 แยก SLICE-R1: เครื่องมือบนข้อมูลสังเคราะห์สร้างก่อน ENV-1 · การทดลองจริงใช้ ID R1-001 หลัง ENV-1 — 2026-11-28 — accepted
สถานะ:
- เจ้าของเลือก "สร้างก่อนบนข้อมูลสังเคราะห์ (Recommended)" ในกล่องคำถามของแชท Claude ราว 10:0x บนเครื่อง Windows เดิม
- คำตอบนั้นรับหลักการเท่านั้น · รายละเอียดใน Decision Claude เขียนเพิ่ม และรอเจ้าของยืนยันใน S1 ข้อ A2:
  - ID `R1-001`
  - ข้อบังคับของ contract
  - การ map ชื่อ
  - การแก้ architecture
- เจ้าของยกเลิกได้ใน A2

Context:
- `docs/architecture.md:249` เขียนว่า SLICE-R1 "เริ่มได้หลัง ENV-1 ผ่าน"
- ข้อ 6.1 (`:120`) อนุญาตโค้ดที่ไม่ใช้ข้อมูลตลาดจริงภายใต้ contract ที่อนุมัติ
- AGENTS.md ห้ามตัด holdout, ingest ข้อมูล และทดลองกลยุทธ์ก่อน ENV-1
- ระหว่าง "ENV-1 ผ่าน" กับผลแรก ยังไม่มี contract ใดเลย
- kill criteria ข้อ 3 (`SPEC.md:93`) นับ 6 เดือนจากวันเช่า VPS

Decision:
- งานเครื่องมือของ R1 ทำได้ก่อน ENV-1 ภายใต้ contract ของแต่ละงานที่เจ้าของรับ:
  - ทางข้อมูล, loader และรายงานคุณภาพข้อมูล
  - ฟังก์ชันของ D-014 และ runner
  - ทางประเมิน holdout และการซ้อม
- ทุก contract ต้องระบุว่า:
  - ไม่มีข้อมูลตลาดจริง
  - registry อยู่ใน tmp_path เท่านั้น และไม่สร้าง `research/registry/`
  - ตัวสร้างข้อมูลสังเคราะห์อยู่ใต้ `tests/`
  - ไฟล์ข้อมูลทดสอบไม่อยู่ใน data dirs ของ envcheck
  - ผลการซ้อมไม่ใช่หลักฐานของ H001
- การทดลองจริงใช้ ID `R1-001` เพราะชื่อ `SLICE-R1` ไม่ผ่าน regex ของ push guard · เริ่มหลัง ENV-1 ผ่านเท่านั้น
- "contract SLICE-R1" ใน H001 บรรทัด 10 และ 61 และใน D-014–D-020 หมายถึง R1-001:
  - ตาราง D-014 freeze เมื่อเจ้าของอนุมัติ R1-001
  - ข้อที่ contract ENV-002 บรรทัด 404–405 ส่งให้ contract ของ SLICE-R1 เป็น acceptance ของ CORE-009 (loader) และ CORE-012 (ตัวเปิดของ R1) และ R1-001 ยกซ้ำ
- แก้ถ้อยคำแถว 2 ของ `docs/architecture.md` ข้อ 10 ในงานแรกที่แตะเอกสารนั้น

Review when: ร่าง R1-001
บังคับใช้ใน: contract ของงานเครื่องมือ R1 ทุกตัว (SPIKE-003, HOLD-001, CORE-009–CORE-012, ACQ-001) และ R1-001

## D-028 กฎจบรอบ review — 2026-11-28 — proposed
ระดับ:
- ข้อนี้เปลี่ยนเกณฑ์ตรวจซ้ำและการปิด finding จึงเป็น Q6 (`docs/HANDBOOK-CORE.md:64`) ระดับ High
- เจ้าของตอบ A4 แยกโดยระบุชื่อ ไม่อยู่ใน "รับทั้งหมด"
- ก่อนรับต้องมี review ตาม `HANDBOOK-CORE.md:124`

Context:
- กฎที่มีไม่ตรงกัน:
  - `docs/HANDBOOK-CORE.md:87` ออกจาก REVIEWING เมื่อ "Important findings fixed and re-checked" โดยไม่นิยามคำว่า Important
  - `.claude/skills/fix-findings/SKILL.md:27-28` ให้ผู้ตรวจตรวจซ้ำทุก ID และห้ามผู้ทำปิด finding เอง
- กฎเรื่องการปิด finding:
  - `docs/HANDBOOK-CORE.md:185` ปิด finding เมื่อมี "reviewer confirmation"
  - หลัก 9 (`:28`) และ CLAUDE.md บรรทัด 5–6 ห้ามรับรองงานตัวเอง
  - การข้าม MUST ต้องมีข้อยกเว้นที่บันทึกพร้อมเจ้าของและวันหมดอายุ (`:37`)
  - handbook ฉบับเต็มชนะ HANDBOOK-CORE (`:5-6`)
- รอบตรวจซ้ำหลังแก้เฉพาะ Low ที่สุ่มดู 8 รอบ ได้ finding ใหม่ 8 ข้อ ทั้งหมดเป็น Low และไม่มีตัวเลขผลใดเปลี่ยน
  - รอบที่ดู: CORE-003-r4, CORE-003-r5, CORE-004-r3, CHORE-001-r2, CORE-008-contract-r6, ENV-contracts-r5, CORE-007-r2, CORE-008-r2
- High ส่วนใหญ่มาจากรอบแรก แต่มี High ใหม่ในรอบหลังด้วย:
  - ตัวอย่าง: ENV-001-r2 F18, ENV-contracts-r3 F33/F34, CORE-008-contract-r2 F18/F19
  - ทุกข้อตามหลังรอบที่มี High หรือ Medium

ทางเลือก:
1. **(แนะนำ)** ต้องตรวจซ้ำในรอบเดียวกันเมื่อเข้าข้อใดข้อหนึ่ง:
   - รอบก่อนมี High หรือ Medium
   - การแก้แตะด่าน ENV, controls, เงิน, คำสั่ง, holdout หรือการเขียน registry
   - locked test เปลี่ยน

   นอกนั้น:
   - finding ระดับ Low ที่ผู้ทำแก้พร้อมหลักฐาน fail-before/pass-after มีสถานะ "แก้แล้ว รอตรวจ" ไม่ใช่ปิด
   - ผู้ตรวจรอบถัดไปตามกำหนดเป็นผู้ปิดจากรายการ ID
   - ถ้าภายหลังพบ Medium ขึ้นไปที่มาจากการแก้ที่ไม่ได้ตรวจซ้ำ ให้กลับไปใช้วิธีเดิม
2. คงวิธีเดิม (ตรวจซ้ำทุกการแก้ในรอบเดียวกัน)

Why: เลิกรอบที่ไม่เจออะไรเกิน Low และเก็บงบไว้ตรวจซ้ำหลัง High/Medium · ทุก finding ยังปิดโดยผู้ตรวจ
หมายเหตุ:
- ทาง 1 ต่างจากขั้นตอนของ skill fix-findings จึงเป็นข้อยกเว้นของ baseline (`HANDBOOK-CORE.md:37`)
  - เจ้าของข้อยกเว้น: เจ้าของ repo
  - หมดอายุ: เมื่อเข้า Review when หรือวันที่เจ้าของกำหนดตอนรับ
- ถ้อยคำใน skill, HANDBOOK-CORE และ CLAUDE.md บรรทัด 6 อยู่ใน path ที่ล็อก จึงต้องแก้ผ่าน patch ตาม D-006 ในงาน FIX-003
- ทาง 1 มีผลเมื่อ patch นั้น merge แล้วเท่านั้น · ก่อนหน้านั้นใช้วิธีเดิม
Review when: พบ Medium ขึ้นไปที่มาจากการแก้ระดับ Low
บังคับใช้ใน: FIX-003 (patch ของ skill fix-findings, HANDBOOK-CORE และ CLAUDE.md)

## D-029 ขอบเขตของ freeze ก่อนบรรทัด started แรกของ H001 — 2026-11-28 — proposed
Context:
- D-017 (`:209`) ให้ไฟล์ holdout มี setup เดียวกับไฟล์ก่อน holdout รวม code_commit
- D-018 (`:215`) นิยาม code_commit = `git log -1 --format=%H -- src` และห้ามแก้ `src` ตั้งแต่บรรทัด started แรกจนประเมินไฟล์นั้นเสร็จ
- code_commit อยู่ใน `_SETUP` และ `SHARED` (`src/sochron/research/records.py:44`, `:47`)
- ผลคือ `src` ทั้งหมด รวม app, broker และ data.acquire ถูก freeze จนประเมิน holdout เสร็จ
- setup ที่ไฟล์ล็อกไม่รวม:
  - ปฏิทิน, `max_gap` และกฎ spread 0
  - `uv.lock` และ tzdata
  - launcher ของ R1 ที่อยู่นอก `src` (contract ENV-002 v2.6 บรรทัด 404)

ทางเลือก:
1. **(แนะนำ)** ทุกชิ้นใน `src` ที่ไฟล์ registry ทั้งสองต้องใช้ merge ก่อนบรรทัด started แรก:
   - loader พร้อมการตรวจ manifest, SHA-256 และ build
   - การตัดวัน STOP/UNKNOWN
   - sizer adapter (contract CORE-007 บรรทัด 128)
   - การเรียก `require_research_host` และการเทียบ host_lines
   - ตาราง D-014 และกฎเลือก ในรูปโค้ด
   - ตัวนับงบข้ามไฟล์
   - รายงานของ R1
   - การล็อกแหล่ง tz (CHORE-003 F4, งาน TZ-001)
   - การแก้ costs หรือกฎเวลาจาก SPIKE-002 (งาน TIME-001)
   - ทางประเมิน holdout (HOLD-001)

   freeze record ของไฟล์เก็บ code_commit, SHA-256 ของ `uv.lock`, รุ่น Python และ tzdata, hash ของค่าคงที่ที่คำนวณจากข้อมูล และ hash ของ launcher · D-017 คงเดิม
2. แก้ D-017 ให้ code_commit ของไฟล์ holdout ต่างได้เฉพาะ diff ที่ผ่าน review และระบุไว้ล่วงหน้า
3. ยอมเริ่มไฟล์ก่อน holdout ใหม่ตาม D-018 · seed ของ baseline จะเปลี่ยน และรันเดิมนับงบ

Why (ทางที่แนะนำ): คำตัดสินมาจากโค้ดชุดเดียว โดยไม่ต้องแก้กติกาหลังเห็นผล screen
Review when: ร่าง R1-001 และ HOLD-001
บังคับใช้ใน: R1-001 (freeze record และบรรทัด started แรก) และ HOLD-001 · เติมช่องว่างก่อนเห็นข้อมูล ใช้ตั้งแต่ก่อนบรรทัด started แรก ห้ามแก้หลังจากนั้น

## D-030 equity ของการวิจัย H001 — 2026-11-28 — proposed
Context:
- R = 0.25% × equity (H001 บรรทัด 43) และ R-multiple หารด้วย R ตามสูตร (contract CORE-007 บรรทัด 78, D8) · ข้อนี้ตัดสินแล้ว ไม่เปิดใหม่
- ไม่มีที่ใดกำหนดค่า equity: D-017 (`:209`) มีแต่ชื่อ และ H001 บรรทัด 45 เป็นตัวอย่างที่เขียนว่าตัวเลขสมมติ
- lot ปัดลงทีละ 0.01 (`src/sochron/risk/sizing.py:98-102`) · ที่ 10,000 USD:
  - ไม้ที่ระยะ SL 12.5–25 USD/oz ได้ 0.01 lot ซึ่งเสี่ยงจริง 50–100% ของ R
  - ไม้ที่ระยะ SL เกิน 25 USD/oz ถูกข้าม (`below_min_volume`)

ทางเลือก:
1. **(แนะนำ)** 100,000 USD
   - ผลของการปัด lot ไม่เกินราว 10% ของ R ที่ SL ≤ 25 USD/oz และข้ามไม้เฉพาะเมื่อ SL > 250 USD/oz
   - `cost_per_lot` = 0 ตามสูตรของ H001 · `sizer_label` คงที่
   - รายงานทุกรัน: สัดส่วนไม้ที่ risk จริงต่ำกว่า R และจำนวน `below_min_volume`
2. 10,000 USD ตามตัวอย่างของ H001 (ใกล้บัญชี Demo ของ E1) พร้อมรายงานเดียวกัน
3. 1,000,000 USD · ผลของการปัดแทบเป็นศูนย์

Why (ทางที่แนะนำ): ลดผลของการปัด lot ต่อ expectancy โดยไม่เปลี่ยนนิยาม R ที่ลงทะเบียนไว้
Review when: ร่าง R1-001
บังคับใช้ใน: CORE-012 (ค่า equity ที่ส่งให้ sizer และรายงาน) และ R1-001 · เติมช่องว่างก่อนเห็นข้อมูล ใช้ตั้งแต่ก่อนบรรทัด started แรก ห้ามแก้หลังจากนั้น

## D-031 spread เป็น 0 ในข้อมูล MT5 — 2026-11-28 — proposed
Context:
- ระดับ costs ตัดสินแล้วว่า 0 เป็นต้นทุนศูนย์ที่ถูกต้อง (contract CORE-002 บรรทัด 133)
- ระดับข้อมูลยังไม่มีกฎ: `validate_m1` ติด flag เฉพาะค่าว่าง (WARN) และค่าติดลบ (STOP) (`src/sochron/data/snapshot/validate.py:96-99`)
- H001 บรรทัด 67 ให้ใช้ 240 points เมื่อ "ฟิลด์ว่าง" โดยไม่ได้นิยามคำว่าว่าง
- ต้นทุนใช้ 240 อยู่แล้วเมื่อ spread เป็น `None` (`src/sochron/backtest/trade.py:42`, `src/sochron/costs/model.py:241`)
- ถ้าเก็บ 0 และ median ของ 96 แท่งเป็น 0 ตัวกรองที่ `src/sochron/strategy/h001.py:84` จะบล็อกทุกแท่งที่ spread > 0
- ถ้าแปลง 0 เป็นค่าว่าง (`None`):
  - `validate_m1` ติด `missing_spread` (`validate.py:96-97`)
  - `aggregate` ใส่ flag นี้ในแท่ง M15 (`src/sochron/data/snapshot/aggregate.py:57`)
  - `lookback_flags` เก็บไว้ (`src/sochron/strategy/indicators.py:13`, `:31`) แล้ว `data_flag` บล็อกการเข้าไม้อย่างน้อย 97 แท่ง M15 (L = max(n, 96, N, M) + 1) (`h001.py:89-90`)
  - ถ้าเป็น M1 สุดท้ายของแท่ง M15 `spread_median_96` เป็นค่าว่างอีก 96 แท่ง (`indicators.py:139-140`; `spread_unknown` ที่ `h001.py:80-81`)
  - spread 0 วันละครั้ง (ราว 0.07% ของแท่ง) จึงบล็อกเกือบทุกวัน แม้ไม่เกินเกณฑ์ 1%
- ยังไม่มีใครวัดฟิลด์นี้ในข้อมูลย้อนหลัง

ทางเลือก:
1. **(แนะนำ)** loader ของ R1 เขียน 240 points ลงฟิลด์ spread ของแท่ง M1 ที่เป็น 0 ก่อน `validate_m1`
   - ค่าไม่ว่าง จึงไม่ติด flag ที่แท่ง และไม่บล็อกการเข้าไม้
   - ต้นทุนของแท่งนั้นใช้ 240 และตัวกรอง 3 × median เห็น 240
   - นับจำนวนแท่งที่แทนในรายงานคุณภาพข้อมูลทุกรัน
   - เดือนที่มี spread 0 เกิน 1% ของแท่งในช่วงตลาดเปิดใช้ไม่ได้ (เข้ากฎ D-032)
   - CORE-005 ไม่ต้องแก้
2. loader แปลง 0 เป็นค่าว่าง (`None`) และต้นทุนใช้ 240 · ผลข้างเคียงตาม Context: บล็อกการเข้าไม้อย่างน้อย 97 แท่ง M15 ต่อ M1 ที่ spread 0 หนึ่งแท่ง
3. เก็บเป็น 0 ตาม CORE-002 และรายงานจำนวนรายปี · ต้นทุนของแท่งนั้นเป็นศูนย์ และตัวกรองบล็อกทุกแท่งที่ spread > 0 เมื่อ median เป็น 0
4. วันที่มี spread 0 เกินเกณฑ์เป็น STOP

Why (ทางที่แนะนำ):
- ต้นทุนไม่ต่ำเกินจริง และไม่บล็อกการเข้าไม้
- แลกกับการแก้ค่าในแท่ง แต่การแก้นี้เป็นกฎที่ลงทะเบียนก่อนเห็นข้อมูลและรายงานทุกรัน จึงไม่ใช่การแก้แบบเงียบ
- ตัดสินก่อนเห็นตารางของข้อมูลจริง
Review when: ร่าง CORE-010 และ R1-001
บังคับใช้ใน: CORE-010 (loader และรายงานคุณภาพข้อมูล) และ R1-001 · เติมช่องว่างก่อนเห็นข้อมูล ใช้ตั้งแต่ก่อนบรรทัด started แรก ห้ามแก้หลังจากนั้น

## D-032 กฎเชิงกลที่ freeze ปฏิทิน, max_gap และช่วงข้อมูล — 2026-11-28 — proposed
Context:
- ปฏิทินของ H001 สมมติ break 60 นาที (`src/sochron/data/snapshot/model.py:89-97`) และ `max_gap` 5 (CORE-005 D3 [A], contract บรรทัด 110)
- SPIKE-001 วัด break ได้ 63–68 นาที และ 79 นาทีหนึ่งวัน (`docs/evidence/SPIKE-001.md:106-112`)
- break ตั้งแต่ 67 นาทีถูก flag แล้วบล็อกการเข้าไม้อย่างน้อย 97 แท่ง M15 (`src/sochron/strategy/indicators.py:13`)
- เจ้าของเลือกไว้แล้วเมื่อ 2026-10-24 ให้ R1 วัด break จริงก่อนตั้งค่า (`docs/evidence/CORE-005.md:52`) แต่ยังไม่มีกฎว่าวัดแล้วล็อกอย่างไร
- `H001_CLOSURES` ถูก locked test ล็อก (`tests/acceptance/CORE-005/test_data_bars.py:603`)
- D-014 (`:187`) ให้กำหนด Dataset หลังรายงานคุณภาพข้อมูล และก่อนรันกลยุทธ์ใดๆ
- `docs/architecture.md:287` ให้ freeze ปฏิทินก่อนเลือกกลยุทธ์
- D-021 (`:242`) ให้รายงานของส่วนหลัง cutoff อยู่ใน vault

Decision ที่เสนอ (ใช้รายงานของข้อมูลก่อน cutoff เท่านั้น แล้วใช้ค่าเดียวกันกับ holdout):
1. ปฏิทิน: break และ weekend = [p1 ของเวลาเริ่มที่วัดได้, p99 ของเวลาจบ) ตามเวลา New York แยกช่วง DST ปัดออกทีละ 5 นาที · เก็บเป็นค่าคงที่ใหม่ ไม่แก้ `H001_CLOSURES` · `max_gap` คง 5
2. เดือนที่ใช้ได้ต้องผ่านทุกข้อ:
   - ตำแหน่ง break สอดคล้องกับ offset 0: แท่งสุดท้ายก่อน break อยู่ราว 16:57 NY และขยับตาม DST ของสหรัฐ · เป็นการตรวจความสอดคล้อง ไม่ใช่การพิสูจน์ AC-04 และไม่ปรับ offset
   - spread 0 ไม่เกิน 1%
   - ความครบในช่วงตลาดเปิดอย่างน้อย 99%
   - ทศนิยมของราคาคงที่
   - M15 ที่ประกอบเองต่างจาก M15 ของ terminal ไม่เกิน 0.5%
3. ช่วงข้อมูล:
   - train = ช่วงเดือนที่ใช้ได้ต่อเนื่องยาวที่สุดที่จบ 2022-12 และยาวอย่างน้อย 24 เดือน
   - validation (2023–2024) ต้องใช้ได้ทั้งช่วงหลังตัดวัน STOP/UNKNOWN
   - ถ้าไม่ผ่าน H001 จบที่ "insufficient at data selection"
4. holdout (บน VPS ตอนประเมิน):
   - ตัดวัน STOP/UNKNOWN แบบเดียวกับ CORE-010
   - เดือนที่ไม่ผ่านข้อ 2 ตัดออกจากการประเมินโดยอัตโนมัติ · ถ้าเหลือไม่ถึง 100 ไม้ evaluate ให้ insufficient เอง (`src/sochron/research/evaluate.py:134`)
   - จำนวนเดือนที่ตัดรายงานพร้อมผลประเมิน และไม่ส่งออกก่อนนั้น (D-017, D-021 `:242`)
5. ตัวเลขทั้งหมดนี้เขียนลง R1-001 ก่อนรันกลยุทธ์ใดๆ และห้ามแก้หลังบรรทัด started แรก

ทางเลือก:
1. **(แนะนำ)** ตามข้อ 1–5 ข้างบน
2. ปฏิทินใช้ [min, max) ของที่วัดได้โดยไม่ตัด outlier · ข้ออื่นเหมือนทาง 1
3. เหมือนทาง 1 แต่เดือนของ holdout ที่ไม่ผ่านข้อ 2 ทำให้ H001 จบที่ insufficient แทนการตัดออก

Review when: ร่าง CORE-010 และ R1-001
บังคับใช้ใน: CORE-010 (รายงานคุณภาพข้อมูลและค่าคงที่ใหม่), ACQ-001 (M15 ของ terminal), HOLD-001 (ข้อ 4) และ R1-001 · เติมช่องว่างก่อนเห็นข้อมูล ใช้ตั้งแต่ก่อนบรรทัด started แรก ห้ามแก้หลังจากนั้น

## D-033 วันสิ้นสุด holdout — 2026-11-28 — proposed · ต้องตัดสินก่อนดึงข้อมูล
Context:
- H001 บรรทัด 64 ให้ข้อมูลตั้งแต่ cutoff เป็น holdout โดยไม่มีวันสิ้นสุด · บรรทัด 81 ระบุปี 2025 และ 2026
- แถว years ของ evaluate ต้อง ≥ 0 ในทุกปี UTC ที่มีไม้ (`src/sochron/research/evaluate.py:173-176`)
- ถ้าดึงข้อมูลหลัง 2027-01-01 ปี 2027 ที่มีไม้ไม่กี่ไม้จะเป็นแถวที่ต้องผ่านด้วย

ทางเลือก:
1. **(แนะนำ)** holdout = [2025-01-01T00:00Z, E) โดย E = วันที่มาก่อนระหว่าง 2027-01-01T00:00Z กับเสาร์ 00:00 UTC ก่อนวันตัด · บังคับด้วย manifest ของ holdout ใน ACQ-001
2. E = วันดึงข้อมูล (ยอมให้มีปี 2027)

Why (ทางที่แนะนำ): ตรงกับปีที่ H001 ระบุ และไม่ให้วันเช่า VPS เป็นตัวกำหนดผล
Review when: ร่าง ACQ-001
บังคับใช้ใน: ACQ-001 (manifest ของ holdout) และ HOLD-001 · เติมช่องว่างก่อนเห็นข้อมูล ตัดสินก่อนดึงข้อมูล ห้ามแก้หลังจากนั้น

## D-034 นิยาม "holdout ครอบคลุม regime เดียว" — 2026-11-28 — proposed · รอผล SPIKE-003
Context:
- H001 บรรทัด 85 ให้ "holdout ครอบคลุม regime เดียว" เป็นเหตุของ Insufficient data แต่ไม่มีนิยาม
- evaluate ให้ insufficient เฉพาะเมื่อไม้ < 100 (`src/sochron/research/evaluate.py:134`)
- contract CORE-008 บรรทัด 198 และแม่แบบรายงาน (`src/sochron/research/report.py:24-31`) ให้เจ้าของตัดสินหลังเห็นผล
- H001 บรรทัด 16 ระบุเองว่ากำไรอาจมาจากขาขึ้นใหญ่ปี 2024–2026 · แถว 9 (ฝั่ง short ≥ 0) และแถว 10 (ชนะ long-only) จึงอาจตกไม่ว่ากลยุทธ์ดีแค่ไหน
- H001 ใช้คำเดียวกันสองที่:
  - บรรทัด 81 วางแถวปี, ฝั่ง และ long-only ไว้ใต้หัวข้อ "ไม่ขึ้นกับไม้ใหญ่หรือ regime เดียว" เป็นเงื่อนไขของ Stop
  - บรรทัด 85 ใช้คำเดียวกันเป็นเหตุของ Insufficient

ทางเลือก:
1. insufficient เมื่อปี 2025 หรือ 2026 มีน้อยกว่า 20 ไม้ หรือฝั่ง long หรือ short มีน้อยกว่า 20 ไม้ · ลำดับความสำคัญ: Insufficient > Stop > Go · Insufficient นับเป็นไม่ผ่านใน kill criteria ข้อ 1 และไม่เปิดให้ดูซ้ำ
2. แถวปี, ฝั่ง และ long-only ของ H001 ข้อ 8 ถือเป็นการทดสอบ regime โดยไม่เพิ่มเงื่อนไข
3. คงไว้ให้เจ้าของตัดสินหลังเห็นผล · ไม่แนะนำ

ขั้นตอนการตัดสิน (S1 ข้อ C6, ตอบแยก ไม่อยู่ใน "รับทั้งหมด"):
- รอบ S1 ตอบแค่ว่าตัดทาง 3 ออกหรือไม่ · แนะนำ: ตัด
- ทาง 1 หรือ 2 ตัดสินหลังผลของ SPIKE-003 และก่อนบรรทัด started แรก (AC-04 ของ PLAN-004)

คำถามที่ต้องตอบพร้อมกัน:
- ถ้าช่วง 2025–2026 นับเป็น regime เดียว H001 จะให้ Go บน holdout นี้ไม่ได้
- ต้องเลือกระหว่างรัน H001 เป็นการพิสูจน์ระบบ หรือลงทะเบียนสมมติฐานใหม่ที่ออกแบบ holdout ใหม่ตอนที่ยังไม่มีใครเห็นข้อมูล
- สมมติฐานใหม่ใช้เลขถัดไปที่ว่าง เพราะ H002 เป็นตัวกรองข่าวตาม SPEC Q-06
Why: ตัดดุลยพินิจหลังเห็นผล · ใช้ผลของ SPIKE-003 (ลำดับไม้สังเคราะห์ผ่าน evaluate ตัวจริง) เลือกทาง
Review when: ผลของ SPIKE-003
บังคับใช้ใน: CORE-012 (รายงานระดับ app นับไม้ต่อปีและต่อฝั่ง) และ R1-001 · เติมช่องว่างก่อนเห็นข้อมูล ห้ามแก้หลังบรรทัด started แรก

## D-035 การ restart และงบข้ามไฟล์ — 2026-11-28 — proposed
Context:
- D-018 (`:215`) ให้แก้ bug ด้วยไฟล์ใหม่ และรันในไฟล์เดิมยังนับงบ
- D-016 (`:203`) วางงบ 51 จาก 63 เหลือสำรอง 12
- `check_budget` นับเฉพาะในไฟล์เดียว (`src/sochron/research/inputs.py:259-292`) ไม่มีโค้ดบังคับยอดรวมข้ามไฟล์
- D-014 (`:173`) นับเฉพาะชุดพารามิเตอร์ที่ต่างกัน ขณะที่ D-018 ให้รันเดิมนับด้วย · การรัน select 18 ชุดซ้ำในไฟล์ใหม่จึงอ่านได้ว่า 51 + 18 = 69 > 63

ทางเลือก:
1. **(แนะนำ)** restart ได้อย่างมาก 1 ครั้งก่อนเปิด holdout
   - แก้ข้อแรกของ D-018 (เริ่มไฟล์ใหม่ได้ทุกครั้งที่จำเป็น → ได้ครั้งเดียว) · ถ้ารับ เพิ่มบรรทัด "แก้โดย D-035" ใต้ D-018
   - ต้องมี test ที่ fail ก่อนแก้ และผู้ตรวจที่ไม่ใช่ผู้ทำ
   - รันชุดเดิมซ้ำโดยไม่มีทางเลือกใหม่ ไม่นับเป็นชุดใหม่ (นับเฉพาะรันที่ใช้ชุดใหม่)
   - ไฟล์ใหม่อ้างถึงไฟล์ที่ถูกแทน และรายงานแสดงทุกไฟล์
   - โค้ดนับงบข้ามทุกไฟล์ของ H001
   - ถ้าต้องแก้ `src` อีกหลัง restart ครั้งนั้น H001 จบที่ invalid และไม่มีคำตัดสิน Go
   - ห้าม restart หลังเห็นผล holdout ใดๆ (รันนั้นจบเป็น invalid)
2. นับทุกรันตามตัวอักษรของ D-018 · restart หลัง select ครบจะทำให้เกินงบ

Review when: ร่าง CORE-011 และ R1-001
บังคับใช้ใน: CORE-011 (ตัวนับงบข้ามไฟล์) และ R1-001 · เติมช่องว่างก่อนเห็นข้อมูล ใช้ตั้งแต่ก่อนบรรทัด started แรก ห้ามแก้หลังจากนั้น

## D-036 swap ใน spec ของ VPS ต่างจากที่ลงทะเบียน — 2026-11-28 — proposed
Context:
- H001 บรรทัด 67 ลงทะเบียน swap long −503.8 / short 0 (spec 2026-10-21) และให้ยืนยันวันคิด 3 เท่าใน R1
- ค่า swap ปี 2018–2024 เป็น UNKNOWN (`src/sochron/costs/model.py:232`)
- SPIKE-002 AC-03 (contract บรรทัด 78) เปิดงาน costs ถ้า spec ต่าง แต่ไม่บอกว่าคำตัดสินใช้ค่าไหน
- stress คูณ swap ที่เป็นเครดิตด้วย (`src/sochron/costs/charges.py:103`, `:175`)

ทางเลือก:
1. **(แนะนำ)** คำตัดสินของ H001 ใช้ค่าที่ลงทะเบียนไว้
   - รายงานส่วนต่างกับ spec ใหม่ และ sensitivity ที่ swap ×0, ×1, ×2 จากไม้ที่บันทึก
   - ห้ามมี swap บวกในการรันของ H001
   - วันคิด 3 เท่าใช้ค่าจาก spec จริงก่อน freeze ตามที่ H001 ข้อ 6 สั่งให้ยืนยัน
   - commission 0 คงเป็น [A] จนเจ้าของยืนยันประเภทบัญชี
2. ใช้ค่าจาก spec ใหม่ · เป็นการเปลี่ยน input ที่ลงทะเบียนไว้ จึงต้องเป็น H ใหม่

Review when: ผลของ SPIKE-002
บังคับใช้ใน: R1-001 (ค่า swap ที่ลงทะเบียน), CORE-012 (sensitivity ×0/×1/×2) และ TIME-001 (วันคิด 3 เท่าถ้า spec ต่าง) · เติมช่องว่างก่อนเห็นข้อมูล ใช้ตั้งแต่ก่อนบรรทัด started แรก ห้ามแก้หลังจากนั้น

## D-037 การใช้ holdout ซ้ำ — 2026-11-28 — proposed
Context:
- D-019 (`:225`) เก็บ holdout ไว้จนทุกสมมติฐานที่ใช้ cutoff 2025-01-01 มีคำตัดสิน ซึ่งสื่อว่าจะใช้ซ้ำ
- H001 บรรทัด 64 ให้เปิด holdout ครั้งเดียวสำหรับ H001
- การประเมินซ้ำบน holdout เดิมแต่ละครั้งเพิ่มโอกาสที่จะผ่านโดยบังเอิญ

ทางเลือก:
1. **(แนะนำ)** H001 ใช้ช่วง [2025-01-01, E) หมด
   - สมมติฐานอื่นใช้ช่วงนี้ได้เฉพาะเมื่อลงทะเบียนและ commit ก่อนเปิด holdout
   - ช่วงหลังวันลงทะเบียน H001 (2026-10-21 ถึง E) รายงานแยกเป็นส่วนอ้างอิง ไม่ใช่เงื่อนไขผ่าน
   - สมมติฐานถัดไปใช้ holdout แบบไปข้างหน้า คือข้อมูลหลังวันลงทะเบียนของมันเอง
2. ใช้ซ้ำได้ โดยรายงานทุกครั้งว่ามีกี่สมมติฐานที่ใช้ holdout เดียวกัน

Review when: ลงทะเบียน H002
บังคับใช้ใน: R1-001 (รายงานส่วน 2026-10-21 ถึง E แยก) และการลงทะเบียนสมมติฐานถัดไป · เติมช่องว่างก่อนเห็นข้อมูล ใช้ตั้งแต่ก่อนเปิด holdout ห้ามแก้หลังจากนั้น

## D-038 ความหมายของ "leakage audit ไม่พบปัญหา" ใน H001 — 2026-11-28 — proposed
Context:
- H001 บรรทัด 85 ให้ Go เมื่อ "… และ leakage audit ไม่พบปัญหา" โดยไม่นิยามว่า "ไม่พบปัญหา" คืออะไร
- contract CORE-008 บรรทัด 198 ให้ leakage audit เป็นการตัดสินของเจ้าของ
- ถ้าไม่นิยามก่อน การตีความจะเกิดหลังเห็นผล แบบเดียวกับที่ D-034 ปิดสำหรับ "regime เดียว"
- LEAK-001 ใน task map ของ PLAN-004 เป็น audit ข้ามเจ้าบน freeze candidate

ทางเลือก:
1. **(แนะนำ)** ตอน freeze ไม่มี finding ของ leakage audit เปิดค้างทุกระดับ · แต่ละข้อปิดด้วยหลักฐาน หรือเจ้าของรับเป็นข้อจำกัดที่เขียนไว้ก่อน freeze
2. ไม่มี finding เปิดค้างระดับ Medium ขึ้นไป · Low ที่เปิดค้างรายงานในผล

Why (ทางที่แนะนำ): ไม่ปล่อยให้การตีความเกิดหลังเห็นผล และไม่ให้ระดับความรุนแรงที่ผู้ตรวจตั้งเป็นตัวตัดสินแทนเจ้าของ
Review when: ร่าง LEAK-001
บังคับใช้ใน: LEAK-001 และ R1-001 · เติมช่องว่างก่อนเห็นข้อมูล ใช้ตั้งแต่ก่อนบรรทัด started แรก ห้ามแก้หลังจากนั้น
