# TASK PLAN-004 — เส้นทางจากด่าน ENV-1 สู่คำตัดสินแรกของ H001 และชุดตัดสินก่อนเห็นข้อมูล (ชุดตัดสิน S1)

Version v1 · Owner เจ้าของ repository · Parent SPEC J2, `docs/architecture.md` ข้อ 10 และ 13a, D-014–D-022 (PLAN-003) · Tier **Lite (เอกสาร)** · Branch `chore/PLAN-004-r1-roadmap`
Status: **draft (2026-11-28)** · D-027 accepted ตามคำตอบของเจ้าของ · D-026, D-028–D-037 และรายการในหัวข้อ "ชุดตัดสิน S1" รอเจ้าของรับเอง
Hypothesis (research tasks): ไม่ใช่งานวิจัย · งานนี้ไม่รันอะไรบน H001 และไม่แก้ไฟล์ H001

สถานที่ทำ:
- ร่างบนเครื่อง Windows เดิมตามคำสั่งตรงของเจ้าของ 2026-11-28 ("ตรวจให้ครบ เสร็จพร้อมคอมมิทและบันทึก")
- การทำที่นี่ขัด D-023 ข้อ 2 และ CLAUDE.md บรรทัด 30 จึงบันทึกเป็น process deviation ใน PROGRESS
- งานถัดจากนี้ทำบน Mac

## Risk tier (Q1–Q6)
- Q1 auth/permissions/isolation: no · เอกสารเท่านั้น
- Q2 real money: no
- Q3 new storage/transfer of personal or confidential data: no
- Q4 schema change or deletion of real data: no
- Q5 hard-to-reverse external effect: no · push branch งานตาม D-006 เท่านั้น
- Q6 changes controls: no · เสนองาน controls เป็นงานแยก (FIX-003) และไม่แตะ path ที่ล็อก

## Goal / user outcome (Thai)
เจ้าของเห็นสามอย่างบนหน้าเดียว:
1. งานที่เหลือทั้งหมดระหว่างวันนี้กับคำตัดสินแรกของ H001
2. ค่าที่ต้องตัดสินก่อนเห็นข้อมูลตลาด
3. ลำดับที่ทำให้ไม่ต้องแก้โค้ดหรือกติกาหลังบรรทัด started แรก

เจ้าของตอบชุดตัดสิน S1 แบบ "รับทั้งหมดยกเว้น…" ได้ในรอบนั่งเดียว แล้ว Claude ร่าง contract ของงานถัดไปตามคำตอบ

## Current behavior and evidence (ตรวจกับ main `f952f6d` และ checkpoint `3ae136b`, 2026-11-28)
ไฟล์ฝั่งวิจัยไม่ถูกแก้ระหว่าง `1c5c5f8` กับ `f952f6d` (diff ว่าง):
- `src/sochron/{research,backtest,strategy,costs,risk,data,timebase,core}`
- H001
- contracts CORE-002, CORE-005, CORE-006, CORE-007, CORE-008
- `docs/architecture.md`, SPEC, `.github`, `scripts/controls`

ผลตรวจ:
1. **ทาง holdout:** โค้ดยังผลิตผลบน holdout ไม่ได้ · ยืนยันแล้ว
   - guard ปฏิเสธทุกแท่งตั้งแต่ 2025-01-01: `src/sochron/research/inputs.py:60-70`, `runner.py:59`, `baseline.py:154`
   - locked test ล็อกการปฏิเสธไว้: CORE-008 `test_research.py:1044`, `:1845` และ `tests/acceptance/ENV-002/test_ac04_holdout_refused.py`
   - evaluate รับ holdout ได้ (`evaluate.py:136`) แต่ไม่มีโค้ดผลิตบรรทัด holdout
   - `append_record` (`registry.py:30`) เปิดให้เรียกจากนอก package และไม่ตรวจวันที่
   - contract ENV-002 v2.6 บรรทัด 406 ส่งการแก้ guard ไปให้ contract ของมันเอง
   - D-017 (`DECISIONS.md:209`) + D-018 (`:215`) ทำให้ `src` ทั้งหมดถูก freeze ตั้งแต่บรรทัด started แรกจนประเมิน holdout เสร็จ
2. **โค้ดประกอบ R1 ยังไม่มี:** ยืนยันแล้ว
   - ไม่มีการเรียกฟังก์ชันเหล่านี้ใน `src`: `run_variant`, `random_entry_baseline`, `evaluate`, `render_report`, `validate_m1`, `rule_for`, `size_position`, `unknowns()` และ `require_research_host` (`envcheck.py:1598`)
   - D-014 ยังเป็นข้อความ
   - ไม่มี sizer adapter (CORE-007 `:128`) และไม่มีการตัดวัน STOP (`:57`)
   - locked test ล็อกชุด field ของ Summary และ RunRecord (`test_research.py:72-90`, `:521-527`) รายงานไม้ที่ข้ามและต้นทุนแยกส่วนจึงต้องทำในระดับ app
   - ENV-002 v2.6 บรรทัด 404 กำหนดสิ่งที่ launcher ของ R1 บน Mac ต้องทำ
3. **ค่าที่ยังไม่ลงทะเบียน:** equity, spread 0 ในข้อมูล, กฎ freeze ปฏิทิน, วันสิ้นสุด holdout, "regime เดียว", กติกาของ restart และงบข้ามไฟล์, swap ที่เปลี่ยน, การใช้ holdout ซ้ำ (D-030–D-037)
   - ตัดสินแล้ว: วิธีคิด R (H001:43 + CORE-007:78) และ build ≠ 6274 เมื่อ offset 0 (SPIKE-002 (ข))
   - ยังค้างในโค้ด: locked test ของ CORE-001 ล็อก build 6274 ไว้ (`test_timebase_acceptance.py:40-52`)
4. **พลังของการทดสอบ (ประเมินคร่าวๆ ไม่ได้วัด):**
   - verdict ใช้ครบ 10 แถว (`evaluate.py:134`, `:141`)
   - SE ราว 0.08–0.12 R ซึ่งใกล้เกณฑ์ +0.10 R
   - การเลือกชุดที่ดีที่สุดทำให้ผล holdout หดลง
   - ดังนั้น Go ต้องการ edge จริงราว 0.2–0.3 R → ใช้ SPIKE-003 วัดจริง
5. **Controls:** ส่วนใหญ่อยู่ในคิวงานเดิมแล้ว (ดู FIX-003 ด้านล่าง) · ที่ใหม่มีสองข้อ
   - architecture checker ไม่มี default-deny: app ถูกตรวจด้วยรายการไฟล์คงที่ (`test_imports.py:3466-3470`) และ `data/acquire` กับ broker ไม่มีตัวตรวจเลย
   - ยังไม่มี leakage audit
6. **hook ตอนเริ่ม session:**
   - ข้อความถูกตัดที่ 3,001 ตัวอักษร
   - Next safe action ถูกตัดกลางบรรทัด และบรรทัด Reminders หาย
   - บรรทัดแรกของ Current task ต้องเป็นประกาศ guard-bash ตาม D-025 ข้อ 3
7. **ผลที่รันวันนี้:**
   - CI ของ main ที่ `f952f6d`: python-tests success, control-plane success (2026-11-19 06:35Z, อ่านจาก GitHub API)
   - test ทั้งชุดบนเครื่อง Windows: 4 failed, 4276 passed · ทั้ง 4 ข้อเป็น acceptance test ของตัวอ่าน darwin ที่คาด path แบบ `/` แต่ Windows พิมพ์ `\` · ตัวอ่าน darwin ทำงานจริงบน Mac เท่านั้น จึงเป็น follow-up ระดับ Low

## Scope
- **In scope:**
  - DECISIONS.md D-026–D-037 (proposed ยกเว้น D-027)
  - contract นี้ (รวมชุดตัดสิน S1)
  - checkpoint ใน PROGRESS.md
  - `docs/handoff/PLAN-004.md`
- **Exclusions:**
  - การแก้ `src`, tests หรือ path ที่ล็อก
  - การแก้บรรทัด Status ของ contract อื่น (เป็นของ CHORE-004)
  - การรัน SPIKE-003 (รออนุมัติ)
  - การเชื่อม MT5, ดึงข้อมูล หรือรัน backtest
- **Allowed files:** `DECISIONS.md`, `PROGRESS.md`, `docs/contracts/PLAN-004-r1-roadmap.md`, `docs/handoff/PLAN-004.md`
- **Must not touch:** `docs/hypotheses/*` และ path ที่ล็อกทั้งหมด

## Invariants
- ไม่แก้ไฟล์ H001 และไม่แก้เงื่อนไขผ่าน/ไม่ผ่านของมัน · ทุกข้อเป็นการเติมช่องว่างก่อนเห็นข้อมูล
- ค่าที่ตีความ H001 เจ้าของรับเองเท่านั้น
- ไม่มีข้อใดในงานนี้อนุญาตให้ดึงข้อมูล, ตัด holdout หรือทดลองกลยุทธ์ก่อน ENV-1

## งานทั้งหมดจนถึงคำตัดสินแรก (task map)
| ID | งาน | Tier | ขึ้นกับ | หลักฐานว่าเสร็จ |
|---|---|---|---|---|
| ENV-1 | ขั้นของเจ้าของบน VPS: ENV-001 runbook ข้อ 0–9 → SPIKE-002 → รอบ L4 ของ ENV-002 บน Mac → ข้อ 7 ของเครื่อง Windows เดิม | High (มีอยู่แล้ว) | B1–B4 ใน S1 | evidence + review ของแต่ละงาน · บันทึก "ENV-1 ผ่าน" |
| SPIKE-003 | ลำดับไม้สังเคราะห์ผ่าน `evaluate()` ตัวจริง วัด P(Go/Stop/Insufficient) ของกฎตัดสินใน H001 | Standard | D1 | ตารางผล · เกณฑ์ที่บันทึกก่อนรัน: false Go ≤ 10%, P(Go \| +0.3 R) ≥ 50% |
| HOLD-001 | ทางเข้าใหม่ของการประเมิน holdout แบบ additive + ตัวกั้นใน app/launcher บน VPS (`host_report.py --role acquisition` PASS) + บังคับ D-017 + ปิดการเขียนไฟล์ holdout ผ่าน `append_record` · แก้ CORE-008 บรรทัด 248 และ 290 | High | D-029 | locked tests ใหม่เขียว · locked tests เดิมไม่เปลี่ยน · ซ้อมบน VPS ด้วยแท่งสังเคราะห์ |
| DEP-001 | admission ของ pyarrow (ต้องมี wheel macOS arm64, Linux x86_64 และ Windows) และ MetaTrader5 + numpy เป็น group เฉพาะ VPS | High (lockfile) | — | review ของ admission + OSV · `uv sync --locked` บน Mac ไม่ติดตั้ง MetaTrader5 |
| CORE-009 | snapshot + manifest (server, symbol, build, rule version, SHA-256) + loader ที่อ่านเฉพาะไฟล์ใน manifest | High (Q1) | DEP-001 | locked tests · loader ปฏิเสธ manifest ที่เลย cutoff, build ที่ไม่อยู่ในรายการ และ hash ที่ไม่ตรง |
| ACQ-001 | `broker.mt5` แบบอ่านอย่างเดียว + `data.acquire` (ตัดที่ cutoff, vault, วันสิ้นสุดตาม D-033, สำเนาที่สองของ vault) | High | DEP-001, CORE-009 | locked tests ด้วย fake terminal · ทดสอบช่องทางส่งด้วยไฟล์หลอก |
| CORE-010 | ทางแท่งที่ตรวจแล้ว (validate → ตัดวัน → validate → aggregate) + รายงานคุณภาพข้อมูลตาม D-031, D-032 | Standard | CORE-009 | golden ที่ผู้ตรวจคำนวณมือ |
| CORE-011 | ฟังก์ชัน R1 ใน research: ตาราง D-014 (provisional), กฎเลือก, ลำดับ D-015/D-016, ตัวรวบ input ของ evaluate, replay | Standard | — | locked tests |
| CORE-012 | runner ใน app + รายงานระดับ app (ไม้ที่ข้าม, ต้นทุนแยกส่วน, risk จริงเทียบสูตร) + ข้อกำหนดของ launcher จาก ENV-002 บรรทัด 404 + การซ้อมใน tmp_path · ไม่ import จาก `app/__init__.py` | Standard (เจ้าของตัดสินว่า High หรือไม่) | CORE-010, CORE-011 | การซ้อม end-to-end · ไม่สร้าง `research/registry` |
| TZ-001 | ล็อกแหล่งข้อมูล timezone ในโค้ด (CHORE-003 F4) | Standard | — | test แดงก่อนเขียว · ต้องอยู่ก่อน freeze |
| FIX-003 | งาน controls รวม (รายละเอียดด้านล่าง) | High (Q6) | — | proof PR ที่ลบ locked test แล้ว gate แดง |
| LEAK-001 | leakage audit ข้ามเจ้า (Codex) บน freeze candidate | Standard (review) | CORE-012, HOLD-001 | ไม่มี finding เปิดค้างระดับ Medium ขึ้นไป |
| CHORE-004 | ส่วนบนของ PROGRESS ให้พอดี hook, บรรทัด Status ของ contract ที่ merge แล้ว, register ของ follow-up | Lite | — | hook พิมพ์ครบ |
| R1-001 | การทดลองจริงตาม D-027: v1 ก่อนดึงข้อมูล · แก้หลังรายงานคุณภาพข้อมูล · freeze · รันก่อน holdout · ประเมิน holdout | Standard + High ส่วน holdout | ทุกข้อข้างบน + ENV-1 | 3 รายงานตาม H001 ข้อ 9 |

**FIX-003 รวมคิวที่มีอยู่แล้วบน main ไว้ในงานเดียว เพื่อไม่ทำซ้ำ:**
- D-023 Consequences:
  - `check-locked-paths.mjs` ผ่านเงียบเมื่อถูกเรียกผ่าน symlink
  - test F22 สมมติว่าระบบไฟล์แยกตัวพิมพ์
  - guard-bash ยังไม่รู้จัก redirect แบบ zsh
  - ยังไม่มี ask rule ของ `brew`
- CHORE-003 F2, F3, F5
- การนำ guard-bash กลับตาม D-025 โดยรวม FIX-002 เข้าไปด้วย (ต้องให้เจ้าของรับผู้เขียน patch และขอบเขตใหม่)
- งานติดตามของ OPS-001 เรื่อง test ที่ถูกตัดออกเงียบๆ: นับจำนวน test และล็อก `conftest.py`/`pyproject.toml` (`DECISIONS.md:164`)
- N1: label ค้างหลัง push ใหม่
- **ของใหม่:** default-deny ของ architecture checker

ลำดับ:
- commit แรกแก้ symlink และ F22 เพื่อให้ control tests บน Mac ผ่าน
- default-deny, การตัด test ออกเงียบๆ และ N1 ต้องลงก่อนบรรทัด started แรก

## ชุดตัดสิน S1 (ตอบได้แบบ "รับทั้งหมดยกเว้น…")
**A. อำนาจและวิธีทำงาน (ตัดสินก่อน)**
- **A1 = D-026:** การอนุมัติแบบรวมชุดแทนการมอบอำนาจทั้ง 4 ครั้งตั้งแต่ 2026-11-28 · แนะนำทาง 1
- **A2 = D-027 (accepted):** แยก SLICE-R1 · ยกเลิกได้ในรอบนี้
- **A3 ผู้เขียน test และผู้ตรวจ:**
  - **แนะนำ:** Codex ทำงาน High (HOLD-001, CORE-009, ACQ-001, FIX-003) และ LEAK-001 หลังผ่าน P25 บน Mac ตาม `docs/HANDBOOK-CORE.md:124` · งาน Standard ใช้ Claude session ใหม่ตามการสลับบทบาท (บันทึกใน PROGRESS ก่อนแต่ละงาน)
  - ทางอื่น: Claude session ใหม่ทั้งหมด
- **A4 = D-028:** กฎจบรอบ review · แนะนำทาง 1
- **A5 งบ session:**
  - evidence review: ENV-001 1, SPIKE-002 1, ENV-002 1 (เกินจาก 13 ที่ใช้ไปแล้ว)
  - สำรองสำหรับ ENV-1 อีก 1
- **A6 การผิดขั้นตอนของวันที่ 2026-11-28** (session บนเครื่องเก่า, push `1ac3cb3`, commit และ push ของงานนี้):
  - **แนะนำ:** รับทราบ · ปล่อย `1ac3cb3` เป็นบันทึกนอก main
  - ทางอื่น: เจ้าของลบ branch นั้นเอง

**B. ENV-1**
- **B1:** ค่า valid-until ของ ENV-001, SPIKE-002 และ ENV-002 ต้องไม่ก่อน วันรัน + 14 วัน · ยืนยันเลข 4 ตัวท้ายของบัญชี Demo ผ่านหน้าเว็บของโบรกเกอร์ (ห้ามติดตั้ง MT5 บน Mac)
- **B2 งานกลไก, แนะนำรับ:**
  - ENV-001: commit ค่า `EXPECTED_UV` · main ยังเป็น placeholder ที่ `scripts/env/host_report.py:30` และ locked test ตรวจแค่ว่าเป็น string ที่ไม่ว่าง
  - ENV-002: fast-forward `chore/ENV-002-macos-research-host` ไปที่ main ก่อน commit ค่า sentinel
  - SPIKE-002: merge main แล้วแก้ runbook บรรทัด 9 (กฎ macOS C9) และบรรทัด 12 (วันที่ตัวอย่าง 2026-11-30) · ตรวจ OSV ใหม่ · SHA-256 ของ probe คงเดิม
- **B3 ข้อ 7(a) ของ ENV-002 runbook:**
  - ไฟล์ `docs/proposals` และ memory บนเครื่องเก่ายังอยู่ ไม่ได้หายตามที่ checkpoint 13:3x บันทึกไว้
  - **แนะนำ:** แก้ข้อ 7(a) ว่าไม่ต้องย้าย เพราะ patch ทุกตัว apply/merge แล้วและ hash อยู่ใน handoff แล้วลบไปพร้อม clone
  - ทางอื่น: เจ้าของคัดลอกไฟล์ที่ระบุพร้อม SHA-256
- **B4 เช่า VPS:**
  - **แนะนำ:** เช่าเลย เพราะโค้ด ENV-1 merge แล้ว ที่เหลือคืองานของเจ้าของบน VPS ซึ่งผลไม่แน่นอนที่สุด ระหว่างนั้นสร้างเครื่องมือ R1 ไปพร้อมกัน
  - ทางอื่น: รอให้ทางข้อมูลใกล้เสร็จ เพื่อประหยัดนาฬิกา 6 เดือน

**C. ค่าก่อนเห็นข้อมูล (เจ้าของรับเองทุกข้อ):** D-029 ถึง D-037 · แต่ละข้อมีทางที่แนะนำใน DECISIONS.md · D-034 รอผลของ SPIKE-003

**D. งานที่ขอให้เริ่มร่าง contract** (แต่ละงานยังต้องรับเองอีกครั้ง): SPIKE-003, HOLD-001, DEP-001, CORE-009, ACQ-001, CORE-010, CORE-011, CORE-012, TZ-001, FIX-003, LEAK-001, CHORE-004

**E. งานของเจ้าของ:**
- ยืนยันบัญชี Demo ผ่านหน้าเว็บ
- อ่านข้อตกลงเรื่องข้อมูลของโบรกเกอร์ (SPEC Q-07)
- ยืนยัน SPEC Q-01 และ Q-04 สำหรับขอบเขตของ R1
- ลบกฎ `Bash(git grep *)` ใน `.claude/settings.local.json` ของเครื่องเก่า
- เช่า VPS ตาม B4 แล้วทำ ENV-001 ข้อ 0–5

## Acceptance (Given–When–Then)
- AC-01 Given ชุดตัดสิน S1 When เจ้าของตอบ Then ทุกข้อมีสถานะ accepted หรือ rejected พร้อมวันเวลาและคำพูดของเจ้าของ และไม่มีข้อใดอ้างการมอบอำนาจ
- AC-02 Given diff ของ branch นี้ When เทียบกับ main Then `docs/hypotheses/`, `src/`, `tests/` และ path ที่ล็อกไม่เปลี่ยน
- AC-03 Given D-029–D-037 When อ่าน Then ทุกข้อ
  - บอกว่าเป็นการเติมช่องว่างก่อนเห็นข้อมูล
  - มีกฎเชิงกลสำหรับค่าที่ต้องรอข้อมูล
  - ระบุ contract ที่จะบังคับใช้
- AC-04 Given ข้อ "regime เดียว" (D-034) When เจ้าของตัดสิน Then อ้างผลของ SPIKE-003 และระบุทางที่เลือก
- AC-05 Given hook ตอนเริ่ม session When รันบน branch นี้ Then พิมพ์ Current task และ Next safe action ครบ โดยบรรทัดแรกเป็นประกาศ guard-bash

## Verification per AC
| AC | ผู้ตรวจ | วิธี |
|---|---|---|
| 01 | เจ้าของ | ตอบชุดตัดสินใน session บน Mac · Claude บันทึกคำพูดและเวลา |
| 02 | Claude + CI | `git diff --stat origin/main...HEAD` และ `node scripts/controls/check-locked-paths.mjs main` |
| 03 | fresh-session review | ตรวจทุกการอ้าง file:line และเทียบกับ D-014–D-025 |
| 04 | เจ้าของ | หลังได้ผลของ SPIKE-003 |
| 05 | Claude | `node .claude/hooks/session-context.mjs` |

## Plan, dependencies and unknowns
1. **Understanding:** งานนี้เป็นการวางแผนและเสนอการตัดสิน ไม่ใช่การเปลี่ยนโค้ด
   - ความเข้าใจผิดที่อาจเกิด: คิดว่า D-026–D-037 มีผลแล้ว · จริงๆ ยังเป็น proposed ยกเว้น D-027
2. **UNKNOWN:**
   - ตัวเลขพลังของการทดสอบ → SPIKE-003
   - ความหมายของ spread ต่อแท่งของ MT5 → รายงานคุณภาพข้อมูล
   - license ของข้อมูล → Q-07
   - บัญชี Demo ยังใช้ได้หรือไม่ → B1
   - Codex ผ่าน P25 บน Mac หรือยัง → A3
3. **Decisions needed from the owner:** ทั้งหัวข้อ "ชุดตัดสิน S1"

## Authorization
ไม่มี · งานเอกสารเท่านั้น

## Budget
- ร่าง 1 session
- review ราว 3 subagents
- เจ้าของอ่านราว 45–60 นาที

## Recovery
revert commit ของ branch นี้ได้ทั้งหมด เพราะเป็นเอกสารล้วน

## DoR status / next action
- เจ้าของตอบชุดตัดสิน S1
- session บน Mac บันทึกคำตอบลง DECISIONS (เปลี่ยนสถานะ) แล้วร่าง contract ของงานที่รับตามลำดับใน task map

## Done scope
implementation (เอกสาร) · ไม่มี release หรือ operation
