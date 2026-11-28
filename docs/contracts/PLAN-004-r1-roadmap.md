# TASK PLAN-004 — เส้นทางจากด่าน ENV-1 สู่คำตัดสินแรกของ H001 และชุดตัดสินก่อนเห็นข้อมูล (ชุดตัดสิน S1)

Version v1.1 · Owner เจ้าของ repository · Parent SPEC J2, `docs/architecture.md` ข้อ 10 และ 13a, D-014–D-020 (PLAN-003), D-021–D-022 (ENV-1) · Tier **Lite (เอกสาร)** ยกเว้น A1 (D-026) และ A4 (D-028) ซึ่งเป็น **High (Q6)** · Branch `chore/PLAN-004-r1-roadmap`
Status: **draft (2026-11-28)** · v1.1 แก้ตาม pre-review r1 F1–F34 (`docs/reviews/PLAN-004-r1.md`; รอ session ใหม่บน Mac ตรวจซ้ำ) · D-027 accepted ตามคำตอบทางเดียวของเจ้าของ (รายละเอียดรอ A2) · D-026, D-028–D-038 และรายการในหัวข้อ "ชุดตัดสิน S1" รอเจ้าของรับเอง
Hypothesis (research tasks): ไม่ใช่งานวิจัย · งานนี้ไม่รันอะไรบน H001 และไม่แก้ไฟล์ H001

สถานที่ทำ:
- ร่างบนเครื่อง Windows เดิมตามคำสั่งตรงของเจ้าของ 2026-11-28 สองข้อความ (ยกตามที่พิมพ์ทั้งคู่):
  - "ตรวจให้ครบเซ็จพร้อมคอมมิทและบันทึดก"
  - "เสรจละก้บอกทำเรื่อยๆเลยห้ามหยุดจนกว่าจะเสร็๗"

  ทั้งสองข้อความไม่ได้เอ่ยถึง push · push ของ branch นี้อาศัย D-006
- การทำที่นี่ขัด D-023 ข้อ 2 และ CLAUDE.md บรรทัด 30 จึงบันทึกเป็น process deviation ใน PROGRESS
- งานถัดจากนี้ทำบน Mac

## Risk tier (Q1–Q6)
- Q1 auth/permissions/isolation: no · เอกสารเท่านั้น
- Q2 real money: no
- Q3 new storage/transfer of personal or confidential data: no
- Q4 schema change or deletion of real data: no
- Q5 hard-to-reverse external effect: no · push branch งานตาม D-006 เท่านั้น
- Q6 changes controls: **yes สำหรับ D-026 (สิ่งที่ agent ทำเองได้) และ D-028 (เกณฑ์ตรวจซ้ำและการปิด finding)**
  - เจ้าของตอบ A1 และ A4 แยกโดยระบุชื่อ ไม่อยู่ใน "รับทั้งหมด"
  - ก่อนรับต้องมี review ตาม `docs/HANDBOOK-CORE.md:124` (Codex หรือการสลับ binding ที่เจ้าของบันทึกใน PROGRESS)
  - ถ้อยคำในไฟล์ที่ล็อกที่ต้องแก้ตามสองข้อนี้อยู่ใน FIX-003 (High และเป็นงานของตัวเอง) · D-028 มีผลเมื่อ patch นั้น merge แล้วเท่านั้น
  - ข้ออื่นของงานนี้ไม่แตะ controls และไม่แตะ path ที่ล็อก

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
   - ENV-002 v2.6 บรรทัด 404–405 กำหนดสิ่งที่ตัวเปิด R1 บน Mac ต้องทำ
3. **ค่าที่ยังไม่ลงทะเบียน (D-030–D-038):**
   - equity, spread 0 ในข้อมูล, กฎ freeze ปฏิทิน และวันสิ้นสุด holdout
   - "regime เดียว", กติกาของ restart และงบข้ามไฟล์
   - swap ที่เปลี่ยน, การใช้ holdout ซ้ำ และความหมายของ "leakage audit ไม่พบปัญหา"
   - ตัดสินแล้ว: วิธีคิด R (H001:43 + CORE-007:78) และ build ≠ 6274 เมื่อ offset 0 (SPIKE-002 (ข))
   - ยังค้างในโค้ด: `src/sochron/timebase/rules.py:37` และ locked test ของ CORE-001 (`test_timebase_acceptance.py:46`) ล็อก build 6274 ไว้ → TIME-001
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
7. **ผลที่รันวันนี้ (รายละเอียดและเวลาใน `docs/handoff/PLAN-004.md`):**
   - CI ของ main ที่ `f952f6d`: python-tests success, control-plane success (2026-11-19 06:35Z, อ่านจาก GitHub API)
   - test ทั้งชุดบนเครื่อง Windows: 4 failed, 4276 passed · ทั้ง 4 ข้อเป็น acceptance test ของตัวอ่าน darwin ที่คาด path แบบ `/` แต่ Windows พิมพ์ `\` · ตัวอ่าน darwin ทำงานจริงบน Mac เท่านั้น จึงเป็น follow-up ระดับ Low
   - control tests บนเครื่องนี้: 105/105

## Scope
- **In scope:**
  - DECISIONS.md D-026–D-038 (proposed ยกเว้น D-027)
  - contract นี้ (รวมชุดตัดสิน S1)
  - checkpoint ใน PROGRESS.md
  - `docs/handoff/PLAN-004.md` และ `docs/reviews/PLAN-004-r1.md`
- **Exclusions:**
  - การแก้ `src`, tests หรือ path ที่ล็อก
  - การแก้บรรทัด Status ของ contract อื่น (เป็นของ CHORE-004)
  - การรัน SPIKE-003 (รออนุมัติ)
  - การเชื่อม MT5, ดึงข้อมูล หรือรัน backtest
- **Allowed files:** `DECISIONS.md`, `PROGRESS.md`, `docs/contracts/PLAN-004-r1-roadmap.md`, `docs/handoff/PLAN-004.md`, `docs/reviews/PLAN-004-r1.md`
- **Must not touch:** `docs/hypotheses/*` และ path ที่ล็อกทั้งหมด

## Invariants
- ไม่แก้ไฟล์ H001 และไม่แก้เงื่อนไขผ่าน/ไม่ผ่านของมัน · ทุกข้อเป็นการเติมช่องว่างก่อนเห็นข้อมูล
- ค่าที่ตีความ H001 เจ้าของรับเองเท่านั้น
- ไม่มีข้อใดในงานนี้อนุญาตให้ดึงข้อมูล, ตัด holdout หรือทดลองกลยุทธ์ก่อน ENV-1

## งานทั้งหมดจนถึงคำตัดสินแรก (task map)
| ID | งาน | Tier | ขึ้นกับ | หลักฐานว่าเสร็จ |
|---|---|---|---|---|
| ENV-1 | ขั้นของเจ้าของ: ENV-001 runbook ข้อ 0–5 → Claude ตั้ง `EXPECTED_UV` จากผลข้อ 5.3 → ข้อ 6–9 → SPIKE-002 → รอบ L4 ของ ENV-002 บน Mac → ข้อ 7 ของเครื่อง Windows เดิม (เจ้าของทำเอง ไม่มี agent session) | High (มีอยู่แล้ว) | B1–B4 และ E5 ใน S1 | evidence + review ของแต่ละงาน · บันทึก "ENV-1 ผ่าน" |
| TIME-001 | (เมื่อ SPIKE-002 พบ build ≠ 6274 หรือ spec ต่าง) ขยายกฎเวลา version "1" ไป build ที่วัดได้ตาม SPIKE-002 (ข) · แก้ `src/sochron/timebase/rules.py:37` และ locked test `tests/acceptance/CORE-001/test_timebase_acceptance.py:46` ผ่าน patch ตาม D-006 · แก้วันคิด swap 3 เท่าใน costs ถ้า spec ต่าง (D-036) | High (locked test) | SPIKE-002 | locked tests เขียว · merge ก่อน ACQ-001 ดึงข้อมูล และก่อนบรรทัด started แรก (D-029) |
| SPIKE-003 | ลำดับไม้สังเคราะห์ผ่าน `evaluate()` ตัวจริง วัด P(Go/Stop/Insufficient) ของกฎตัดสินใน H001 | Standard | S1 ข้อ D1 | ตารางผล · เกณฑ์ที่บันทึกก่อนรัน: false Go ≤ 10%, P(Go \| +0.3 R) ≥ 50% |
| HOLD-001 | ทางเข้าใหม่ของการประเมิน holdout แบบ additive + ตัวกั้นใน app/launcher บน VPS (`host_report.py --role acquisition` PASS) + บังคับ D-017 + ปิดการเขียนไฟล์ holdout ผ่าน `append_record` · แก้ CORE-008 บรรทัด 248 และ 290 | High | D-029, CORE-012, VPS ที่ผ่าน ENV-001 | locked tests ใหม่เขียว · locked tests เดิมไม่เปลี่ยน · ซ้อมบน VPS ด้วยแท่งสังเคราะห์ |
| DEP-001 | admission ของ pyarrow (ต้องมี wheel macOS arm64, Linux x86_64 และ Windows) และ MetaTrader5 + numpy เป็น group เฉพาะ VPS | High (lockfile) | — | review ของ admission + OSV · `uv sync --locked` บน Mac ไม่ติดตั้ง MetaTrader5 |
| CORE-009 | snapshot + manifest (server, symbol, build, rule version, SHA-256) + loader ที่อ่านเฉพาะไฟล์ใน manifest · รายการ build ที่รับตามกฎเวลา (รวม TIME-001 ถ้ามี) | High (Q1) | DEP-001 | locked tests · loader ปฏิเสธ manifest ที่เลย cutoff, build ที่ไม่อยู่ในรายการ และ hash ที่ไม่ตรง |
| ACQ-001 | `broker.mt5` แบบอ่านอย่างเดียว + `data.acquire` (ตัดที่ cutoff, vault, วันสิ้นสุดตาม D-033, สำเนาที่สองของ vault) + ดึง M15 ของ terminal ก่อน cutoff สำหรับการเทียบของ D-032 | High | DEP-001, CORE-009, C5 (D-033), TIME-001 (ถ้ามี), default-deny ของ FIX-003 หรือ architecture test ของ `broker` และ `data.acquire` ใน contract นี้ | locked tests ด้วย fake terminal · ทดสอบช่องทางส่งด้วยไฟล์หลอก |
| CORE-010 | ทางแท่งที่ตรวจแล้ว (แทน spread 0 ตาม D-031 → validate → ตัดวัน → validate → aggregate) + รายงานคุณภาพข้อมูลตาม D-031, D-032 | Standard | CORE-009 | golden ที่ผู้ตรวจคำนวณมือ |
| CORE-011 | ฟังก์ชัน R1 ใน research: ตาราง D-014 (provisional), กฎเลือก, ลำดับ D-015/D-016, ตัวนับงบข้ามไฟล์ของ H001 (D-035), ตัวรวบ input ของ evaluate, replay | Standard | — | locked tests |
| CORE-012 | runner ใน app + sizer adapter (CORE-007 บรรทัด 128) + `ResearchRoots` ชุดเดียวที่ส่งให้ทั้ง `require_research_host` และ loader (ENV-002 บรรทัด 405) + รายงานระดับ app (ไม้ที่ข้าม, ต้นทุนแยกส่วน, risk จริงเทียบสูตร, ไม้ต่อปีและต่อฝั่ง) + ข้อกำหนดของตัวเปิด R1 จาก ENV-002 บรรทัด 404 + การซ้อมใน tmp_path · ไม่ import จาก `app/__init__.py` | High (Q1: ตัวเปิดของ R1 บังคับขอบเขตของ research host ตาม ENV-002 บรรทัด 404) | CORE-010, CORE-011, default-deny ของ FIX-003 หรือ architecture test ของ app ใน contract นี้ | การซ้อม end-to-end · ไม่สร้าง `research/registry` |
| TZ-001 | ล็อกแหล่งข้อมูล timezone ในโค้ด (CHORE-003 F4) | Standard | — | test แดงก่อนเขียว · ต้องอยู่ก่อน freeze |
| FIX-003 | งาน controls รวม (รายละเอียดด้านล่าง) | High (Q6) | — | proof PR ที่ลบ locked test แล้ว gate แดง |
| LEAK-001 | leakage audit ข้ามเจ้า (Codex) บน freeze candidate | Standard (review) | CORE-012, HOLD-001, ACQ-001 และ commit ค่าคงที่จากรายงานคุณภาพข้อมูลของ R1-001 | ตามความหมายที่เจ้าของรับใน C10 (D-038) |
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
- งานติดตามของ OPS-001 เรื่อง test ที่ถูกตัดออกเงียบๆ (`DECISIONS.md:164`, `docs/handoff/OPS-001.md:372-383`):
  - red-flag patterns ของ `conftest.py`, `collect_ignore`, `pytest.xfail(`, `addopts`, `os._exit`, `atexit`
  - ทางเลือกของผู้ตรวจ: ล็อก `tests/conftest.py` หรือจำนวน test ขั้นต่ำใน `ci.yml`
  - **ของใหม่ (ถ้าเสนอ):** ล็อก `pyproject.toml` · ทำให้การแก้ dependency ทุกครั้งต้องมี label
- N1: label ค้างหลัง push ใหม่
- ถ้อยคำในไฟล์ที่ล็อกตาม D-026 และ D-028 ถ้าเจ้าของรับ (skill fix-findings, `docs/HANDBOOK-CORE.md`, CLAUDE.md)
- **ของใหม่:** default-deny ของ architecture checker

ลำดับ:
- commit แรกแก้ symlink และ F22 เพื่อให้ control tests บน Mac ผ่าน
- default-deny ลงก่อน ACQ-001 และ CORE-012 merge หรือ contract ของสองงานนั้นมี architecture test ของตัวเอง
- การตัด test ออกเงียบๆ และ N1 ต้องลงก่อนบรรทัด started แรก

## ชุดตัดสิน S1 (ตอบได้แบบ "รับทั้งหมดยกเว้น…")
วิธีตอบ:
- ตอบด้วยป้ายในไฟล์นี้: A1–A6, B1–B4, C1–C10, D1–D9 และ E1–E6 · ป้ายเหล่านี้ไม่ใช่เลข D-0xx ของ DECISIONS
- "รับทั้งหมด" = รับทางที่แนะนำของทุกข้อ ยกเว้นสี่ข้อที่ต้องตอบแยกโดยระบุชื่อ:
  - A1 และ A4 (Q6)
  - B3 (แก้ contract ที่อนุมัติแล้วและ D-023)
  - C6 (รอผล SPIKE-003)
- ป้ายในไฟล์นี้ต่างจากสรุปที่ส่งในแชทก่อนหน้า: C10, D8 (TZ-001), D9 (TIME-001) และ E6 เพิ่มทีหลัง · ใช้ลำดับในไฟล์นี้
- ตัวเต็มของ C1–C10 อยู่ใน DECISIONS.md D-029–D-038

**A. อำนาจและวิธีทำงาน (ตัดสินก่อน)**
- **A1 = D-026 (Q6 · ตอบแยก) วิธีอนุมัติตั้งแต่ 2026-11-28:**
  - **แนะนำ (ทาง 1):** ใช้แทนการมอบอำนาจแบบเหมารวมทุกครั้งที่บันทึกไว้ก่อน 2026-11-28 (อย่างน้อย 7 ครั้ง รายการอยู่ใน D-026)
    - เจ้าของรับเอง: contract ทุกตัวและทุก version, แผนของงาน High, ค่าที่ตีความ H001, dependency, งบ session ที่เกินกรอบ, การรับความเสี่ยง, PR, label, merge
    - Claude ทำเองได้: เอกสาร, checkpoint, แก้ finding ระดับ Low, เปิด session ผู้เขียน test หรือผู้ตรวจภายในงบของ contract ที่รับแล้ว
    - Claude รวมเรื่องที่ต้องตัดสินเป็นแผ่นเดียวต่อรอบนั่ง
  - ทาง 2: ใช้แทนเฉพาะงานที่เริ่มหลัง 2026-11-28
  - ทาง 3: ใช้แทนเฉพาะการมอบอำนาจ 2026-11-05 (ไม่แนะนำ)
  - ก่อนรับต้องมี review ตาม `docs/HANDBOOK-CORE.md:124` · เจ้าของแยก A1 เป็นงานของตัวเองได้
- **A2 = D-027 (accepted จากคำตอบทางเดียวราว 10:0x):**
  - **แนะนำ:** ยืนยันข้อความเต็มของ D-027:
    - ID `R1-001` ของการทดลองจริง
    - ข้อบังคับของ contract เครื่องมือ R1
    - การ map "contract SLICE-R1" ของ H001 และ D-014 ไปที่ R1-001
    - การแก้แถว 2 ของ architecture ข้อ 10
  - ทางอื่น: ยกเลิก D-027 ในรอบนี้
- **A3 ผู้เขียน test และผู้ตรวจ (คำตอบนี้ปิด SPEC Q-11 สำหรับงานใน task map):**
  - **แนะนำ:** Codex เขียน test และตรวจงาน High ทุกตัว และทำ LEAK-001 ตาม `docs/HANDBOOK-CORE.md:124`
    - งาน High: HOLD-001, DEP-001, CORE-009, ACQ-001, CORE-012, TIME-001, FIX-003 และส่วน holdout ของ R1-001
    - เงื่อนไขก่อน: Codex CLI บน Mac ยังไม่อยู่ใน PATH และ P25 ยังไม่ได้รัน (`docs/tooling/registry.md:19`) → E6
    - ถ้ายังไม่ผ่านเมื่อถึงงาน High แรก Claude หยุดถามเจ้าของ ไม่สลับบทบาทเอง
    - งาน Standard ใช้ Claude session ใหม่ตามการสลับบทบาท (บันทึกใน PROGRESS ก่อนแต่ละงาน)
  - ทางอื่น: Claude session ใหม่ทุกบทบาท (แบบคำตัดสิน (ซ) ของ ENV-002)
    - ต่างจาก `HANDBOOK-CORE.md:124` สำหรับงาน High
    - LEAK-001 จะไม่เป็นการตรวจข้ามเจ้า
- **A4 = D-028 (Q6 · ตอบแยก) กฎจบรอบ review:**
  - **แนะนำ (ทาง 1):** ตรวจซ้ำในรอบเดียวกันเมื่อเข้าข้อใดข้อหนึ่ง:
    - รอบก่อนมี High หรือ Medium
    - การแก้แตะด่าน ENV, controls, เงิน, คำสั่ง, holdout หรือการเขียน registry
    - locked test เปลี่ยน
  - นอกนั้น finding ระดับ Low ที่แก้พร้อมหลักฐาน fail-before/pass-after มีสถานะ "แก้แล้ว รอตรวจ" และผู้ตรวจรอบถัดไปเป็นผู้ปิด
  - ทาง 1 เป็นข้อยกเว้นของ baseline ที่มีเจ้าของและวันหมดอายุ และมีผลเมื่อ FIX-003 แก้ถ้อยคำที่ล็อกแล้วเท่านั้น
  - ทาง 2: คงวิธีเดิม (ตรวจซ้ำทุกการแก้)
  - ก่อนรับต้องมี review ตาม `docs/HANDBOOK-CORE.md:124`
- **A5 งบ session ของ ENV-1:**
  - ที่ใช้ไปแล้ว:
    - ENV-001: 6 session จากงบ 4 ของ v2.0 (contract บรรทัด 332)
    - SPIKE-002: review r1–r3 จากงบ headless 2 (contract บรรทัด 111) · r3 ใช้การมอบอำนาจ 2026-11-05
    - ENV-002: 13 session จากงบ 12 (contract บรรทัด 614)
  - **แนะนำ:** Claude session ใหม่ 1 session ต่องานสำหรับ evidence review (ENV-001, SPIKE-002, ENV-002) · สำรองอีก 1 session ใช้ได้เฉพาะรอบตรวจซ้ำของ ENV-1
  - ทางอื่น: Claude ถามเจ้าของทีละครั้งเมื่อถึงแต่ละ review
- **A6 การผิดขั้นตอนของวันที่ 2026-11-28** (session บนเครื่องเก่า, push `1ac3cb3`, commit และ push ของงานนี้):
  - **แนะนำ:** รับทราบ และปล่อย `1ac3cb3` ไว้นอก main
    - `1ac3cb3` เป็น commit เดียวบน `feat/ENV-002-research-host-separation` ที่ไม่อยู่ใน main
    - เลข D-023–D-025, PLAN-004 และ SPIKE-003 ในนั้นไม่ตรงกับ main และ branch นี้ ห้ามอ้าง
  - ทางอื่น 1: เจ้าของลบ branch นั้นบน GitHub
    - v1.9 ยังอยู่ที่ `c97aac6` ใน history ของ main
    - ต้องแก้ข้อความที่อ้างชื่อ branch นี้ใน ENV-002 บรรทัด 3 ภายหลัง
  - ทางอื่น 2: เจ้าของคืน branch ไปที่ `c97aac6` เอง
    - ต้อง force push จึงเป็นงานของเจ้าของเท่านั้น
    - ทำให้ ENV-002 บรรทัด 3 เป็นจริงอีกครั้ง

**B. ENV-1**
- **B1 (แนะนำรับ):** ค่า valid-until ของ ENV-001, SPIKE-002 และ ENV-002 ต้องไม่ก่อน วันรัน + 14 วัน
- **B2 งานกลไกบน branch งาน (แนะนำรับ):**
  - ENV-001: หลังเจ้าของส่งผลข้อ 5.3 Claude commit ค่า `EXPECTED_UV`
    - main ยังเป็น placeholder ที่ `scripts/env/host_report.py:30` และ locked test ตรวจแค่ว่าเป็น string ที่ไม่ว่าง
    - commit เดียวกันแก้ runbook ENV-001 ข้อ 5.3 (ตัดวงเล็บ "ยังไม่อยู่ใน main", บรรทัด 103)
    - และแก้ข้อ 6.2 (ใช้ hash ที่ Claude ส่งจนกว่า commit นี้จะ merge, บรรทัด 118)
  - ENV-002:
    - fast-forward `chore/ENV-002-macos-research-host` ไปที่ main ก่อน commit ค่า sentinel
    - แก้วงเล็บ "ยังไม่อยู่ใน main" ของ runbook ข้อ 1.1 (บรรทัด 15)
  - SPIKE-002:
    - merge main แล้วแก้ runbook บรรทัด 9 (กฎ macOS C9) และบรรทัด 12 (วันที่ตัวอย่าง 2026-11-30)
    - ตรวจ OSV ใหม่
    - runbook ขั้นที่ 3 เพิ่ม `Get-FileHash spikes/SPIKE-002/probe.py` ที่ต้องตรง `2002ffd5…`
    - hash ของ commit ใหม่ไม่ใช่ commit ที่ review ไว้ แต่ probe ไม่เปลี่ยน จึงไม่ review ใหม่ · การรับ B2 รวมข้อนี้
- **B3 ข้อ 7(a) ของ ENV-002 runbook (ตอบแยก ไม่อยู่ใน "รับทั้งหมด"):** ข้อนี้คือ AC-03 ข้อ 7(a) ของ contract ENV-002 v2.6 และขั้นแรกของ D-023 ข้อ 2 ด้วย
  - ข้อเท็จจริง:
    - ไฟล์ใน `docs/proposals/` (151 ไฟล์) และ memory ของ Claude บนเครื่องเก่ายังอยู่ ไม่ได้หายตามที่ checkpoint 13:3x บันทึก
    - 13:3x ยืนยันเฉพาะ patch ที่เอกสารอ้างถึง ยังไม่มีใครเทียบไฟล์ทั้งหมด
    - session 2026-11-28 แก้ memory บนเครื่องเก่าไปแล้ว
  - ทาง 1 (ตาม contract ที่อนุมัติ): เจ้าของคัดลอกตามรายการไฟล์พร้อม SHA-256 สองฝั่ง และระบุ memory ที่ถูกแก้
  - ทาง 2 (Claude แนะนำ): ไม่ย้าย เพราะ patch ทุกตัวที่เอกสารอ้างถึง apply และ merge แล้ว และ hash อยู่ใน handoff
    - เป็นการแก้ D-023 ข้อ 2 และ contract ENV-002 v2.6 (AC-03 ข้อ 7(a) และ Recovery บรรทัด 638)
    - ต้องมี D ใหม่และ contract v2.7 ที่เจ้าของรับเอง ก่อนแก้ runbook ข้อ 7(a)
    - ข้อ 7(b)–(g) คงเดิม
- **B4 เช่า VPS:**
  - **แนะนำ:** เช่าเลย
    - โค้ดของ ENV-001 และ ENV-002 merge แล้ว และ probe ของ SPIKE-002 อยู่บน branch ที่ตรวจแล้ว (refresh ตาม B2)
    - ที่เหลือคืองานของเจ้าของบน VPS ซึ่งผลไม่แน่นอนที่สุด
    - ระหว่างนั้นสร้างเครื่องมือ R1 ไปพร้อมกัน
  - ทางอื่น: รอให้ทางข้อมูลใกล้เสร็จ เพื่อประหยัดนาฬิกา 6 เดือนของ kill criteria ข้อ 3
  - ใช้กับทั้งสองทาง:
    - เช่า VPS, เปิด console ของผู้ให้บริการ และ RDP จาก Mac เท่านั้น (กติกาหัว runbook ENV-001, C9)
    - ห้ามใช้เครื่อง Windows เดิมหรือ browser ของมัน (D-023 ข้อ 2; runbook ENV-002 ข้อ 7(g))
    - ถ้าใช้ไปแล้วให้บอก Claude และทำข้อ 7(g)

**C. ค่าก่อนเห็นข้อมูล (เจ้าของรับเองทุกข้อ · ตัวเต็มใน DECISIONS.md)**
- **C1 = D-029 freeze:**
  - แนะนำ: ทุกชิ้นใน `src` ที่ไฟล์ registry ทั้งสองใช้ merge ก่อนบรรทัด started แรก · freeze record เก็บ hash ของ `uv.lock`, launcher และค่าคงที่จากข้อมูล
  - ทางอื่น: แก้ D-017 ให้ code_commit ต่างได้เฉพาะ diff ที่ review แล้ว หรือเริ่มไฟล์ก่อน holdout ใหม่
- **C2 = D-030 equity:**
  - แนะนำ: 100,000 USD พร้อมรายงานสัดส่วนไม้ที่ risk จริงต่ำกว่า R
  - ทางอื่น: 10,000 หรือ 1,000,000
- **C3 = D-031 spread 0:**
  - แนะนำ: loader เขียน 240 points ลงแท่ง M1 ที่ spread เป็น 0 (ไม่บล็อกการเข้าไม้) และนับในรายงาน · เดือนที่เกิน 1% ใช้ไม่ได้
  - ทางอื่น: แปลงเป็นค่าว่าง (บล็อกการเข้าไม้อย่างน้อย 97 แท่ง M15 ต่อแท่ง), เก็บเป็น 0 หรือวันที่เกินเกณฑ์เป็น STOP
- **C4 = D-032 ปฏิทินและช่วงข้อมูล:**
  - แนะนำ: break/weekend = [p1, p99) ปัดออก 5 นาที, `max_gap` 5, เกณฑ์เดือน 5 ข้อ, train ≥ 24 เดือนจบ 2022-12 · เดือนของ holdout ที่ไม่ผ่านตัดออกอัตโนมัติ
  - ทางอื่น: ปฏิทิน [min, max) ไม่ตัด outlier หรือให้เดือนของ holdout ที่ไม่ผ่านทำให้ H001 จบที่ insufficient
- **C5 = D-033 วันสิ้นสุด holdout (ตอบก่อนดึงข้อมูล):**
  - แนะนำ: E = วันที่มาก่อนระหว่าง 2027-01-01T00:00Z กับเสาร์ 00:00 UTC ก่อนวันตัด
  - ทางอื่น: E = วันดึงข้อมูล
- **C6 = D-034 "regime เดียว" (ตอบแยก ไม่อยู่ใน "รับทั้งหมด"):**
  - รอบนี้ตอบแค่ว่าตัดทาง 3 (ตัดสินหลังเห็นผล) ออกหรือไม่ · แนะนำ: ตัด
  - ทาง 1 หรือ 2 ตัดสินหลังผลของ SPIKE-003 (AC-04)
- **C7 = D-035 restart:**
  - แนะนำ: restart ได้ไม่เกิน 1 ครั้งก่อนเปิด holdout ตามเงื่อนไขของ D-035 (แก้ D-018) · แก้ `src` ครั้งที่สอง = H001 จบที่ invalid
  - ทางอื่น: นับทุกรันตาม D-018
- **C8 = D-036 swap:**
  - แนะนำ: ใช้ค่าที่ลงทะเบียน + sensitivity ×0/×1/×2 · ห้าม swap บวก
  - ทางอื่น: ใช้ spec ใหม่ (= สมมติฐานใหม่)
- **C9 = D-037 holdout ซ้ำ:**
  - แนะนำ: H001 ใช้หมด · สมมติฐานอื่นต้องลงทะเบียนก่อนเปิด
  - ทางอื่น: ใช้ซ้ำโดยรายงานจำนวน
- **C10 = D-038 "leakage audit ไม่พบปัญหา":**
  - แนะนำ: ไม่มี finding เปิดค้างทุกระดับก่อน freeze (ปิดด้วยหลักฐาน หรือเจ้าของรับเป็นข้อจำกัดก่อน freeze)
  - ทางอื่น: ไม่มี Medium ขึ้นไป

**D. งานที่ขอให้เริ่มร่าง contract** (แต่ละ contract ยังต้องรับเองอีกครั้ง · ลำดับตาม task map):
- D1 SPIKE-003
- D2 HOLD-001
- D3 DEP-001, CORE-009, ACQ-001
- D4 CORE-010, CORE-011, CORE-012
  - CORE-012 เป็น High (Q1)
  - ทางอื่น: แยกตัวเปิดและการตรวจ host เป็นงาน High แล้วให้ runner และรายงานเป็น Standard
- D5 FIX-003
- D6 LEAK-001
- D7 CHORE-004
- D8 TZ-001
- D9 TIME-001 (เมื่อมีผล SPIKE-002)

**E. งานของเจ้าของ**
- **E1:** ยืนยันว่าบัญชี Demo ยังอยู่ พร้อมเลข 4 ตัวท้ายและชื่อ server ผ่านหน้าบัญชี (Personal Area) ของโบรกเกอร์
  - ไม่เปิด WebTerminal หรือกราฟราคาบน Mac (D-023 ข้อ 1)
  - ไม่ติดตั้ง MT5 บน Mac
- **E2 (SPEC Q-07):** อ่านข้อตกลงของโบรกเกอร์เรื่องการใช้ข้อมูลราคาจาก MT5 เพื่อวิจัยส่วนตัว แล้วส่ง "ได้ / ไม่ได้ / ไม่ระบุ" พร้อมลิงก์
- **E3 (SPEC Q-01 และ Q-04):**
  - Q-01: ยืนยันว่าโปรเจกต์ยังเป็นงานวิจัย + เทรดอัตโนมัติ XAU/USD บน MT5 Demo (ใช่/ไม่ใช่)
  - Q-04: R1 ใช้แค่ 0.25% ต่อไม้ที่ลงทะเบียนใน H001 แล้วและแก้ไม่ได้ ถ้าไม่รับต้องเป็นสมมติฐานใหม่ · 0.75%, 2% และผู้ปลด halt ตอบก่อน SLICE-E1
- **E4:** ลบกฎ `Bash(git grep *)` ใน `.claude/settings.local.json` ของเครื่องเก่า
  - เจ้าของเพิ่มเอง (คำตอบในกล่องคำถามราว 10:0x: "ผมเพิ่มเอง จะลบออกเอง (Recommended)")
  - เหตุผล: กฎนี้ให้ `git grep` ทุกรูปรันโดยไม่ถาม รวม `-O<โปรแกรม>` ที่เปิดโปรแกรมอื่น และ `--no-index` ที่อ่านไฟล์นอก repo
- **E5:** เช่า VPS ตาม B4 จาก Mac เท่านั้น แล้วทำ ENV-001 ข้อ 0–5 และส่งผลข้อ 5.3 ให้ Claude
- **E6:** ติดตั้ง Codex CLI บน Mac แล้วรัน P25 (`$verify-agent-setup`) ก่อนงาน High แรก (A3)

## Acceptance (Given–When–Then)
- AC-01 Given ชุดตัดสิน S1 When เจ้าของตอบ Then ทุกข้อยกเว้น C6 มีสถานะ accepted หรือ rejected พร้อมวันเวลาและคำพูดของเจ้าของ และไม่มีข้อใดอ้างการมอบอำนาจ · A1 และ A4 มี review ตาม `docs/HANDBOOK-CORE.md:124` ก่อนรับ
- AC-02 Given diff ของ branch นี้ When เทียบกับ origin/main Then `docs/hypotheses/`, `src/`, `tests/` และ path ที่ล็อกไม่เปลี่ยน
- AC-03 Given D-029–D-038 When อ่าน Then ทุกข้อมีบรรทัด "บังคับใช้ใน:" ที่ทำสองอย่าง และค่าที่ต้องรอข้อมูลมีกฎเชิงกล
  - ระบุ contract ที่จะบังคับใช้
  - บอกว่าเป็นการเติมช่องว่างก่อนเห็นข้อมูล
- AC-04 Given C6 (D-034) When เจ้าของตัดสินหลังผล SPIKE-003 Then อ้างผลของ SPIKE-003 และระบุทางที่เลือก
- AC-05 Given hook ตอนเริ่ม session When รันบน branch นี้ Then พิมพ์ Current task และ Next safe action ครบ โดยบรรทัดแรกเป็นประกาศ guard-bash

## Verification per AC
| AC | ผู้ตรวจ | วิธี |
|---|---|---|
| 01 | เจ้าของ | ตอบชุดตัดสินใน session บน Mac · Claude บันทึกคำพูดและเวลา |
| 02 | Claude + CI | ตรวจก่อนว่า `git rev-parse origin/main` = `f952f6d` · แล้วรัน `git diff --stat origin/main...HEAD` และ `node scripts/controls/check-locked-paths.mjs origin/main` · บน clone เก่า `main` ในเครื่องค้างที่ `1c5c5f8` จึงห้ามใช้ `main` |
| 03 | fresh-session review บน Mac | ตรวจทุกการอ้าง file:line และเทียบกับ D-014–D-025 · ตรวจซ้ำ F1–F34 ของ `docs/reviews/PLAN-004-r1.md` |
| 04 | เจ้าของ | หลังได้ผลของ SPIKE-003 |
| 05 | Claude | `node .claude/hooks/session-context.mjs` |

## Plan, dependencies and unknowns
1. **Understanding:** งานนี้เป็นการวางแผนและเสนอการตัดสิน ไม่ใช่การเปลี่ยนโค้ด
   - ความเข้าใจผิดที่อาจเกิด: คิดว่า D-026–D-038 มีผลแล้ว · จริงๆ ยังเป็น proposed ยกเว้น D-027
2. **UNKNOWN:**
   - ตัวเลขพลังของการทดสอบ → SPIKE-003
   - ความหมายของ spread ต่อแท่งของ MT5 → รายงานคุณภาพข้อมูล
   - license ของข้อมูล → E2 (Q-07)
   - บัญชี Demo ยังใช้ได้หรือไม่ → E1
   - Codex CLI บน Mac และ P25 → E6
   - build ของ terminal บน VPS → SPIKE-002 แล้ว TIME-001
3. **Decisions needed from the owner:** ทั้งหัวข้อ "ชุดตัดสิน S1"

## Authorization
ไม่มี · งานเอกสารเท่านั้น

## Budget
- ร่าง 1 session
- pre-review r1: 3 subagents
- ตรวจซ้ำ F1–F34: 1 session ใหม่บน Mac
- review ของ A1 และ A4 ตาม `docs/HANDBOOK-CORE.md:124`
- เจ้าของอ่านราว 45–60 นาที

## Recovery
revert commit ของ branch นี้ได้ทั้งหมด เพราะเป็นเอกสารล้วน

## DoR status / next action
- เจ้าของตอบชุดตัดสิน S1 ด้วยป้ายในไฟล์นี้
- session ใหม่บน Mac ตรวจซ้ำ F1–F34
- session บน Mac บันทึกคำตอบลง DECISIONS (เปลี่ยนสถานะ) และ PROGRESS แล้วร่าง contract ของงานที่รับตามลำดับใน task map

## Done scope
implementation (เอกสาร) · ไม่มี release หรือ operation
