# 12I Level Production Acceptance

**Status: Review Candidate.** Vạn Đạo Tu Tiên — Chapter 01.

## Work breakdown
| Task | Dependency | Deliverable / gate |
|---|---|---|
|LV01|02|12A lore approved|
|LV02|LV01|12B layout approved|
|LV03|10,LV02|160×160 greybox|
|LV04|LV03|critical path timed|
|LV05|04,LV04|street art prototype approved|
|LV06|LV05|modular kit manifest|
|LV07|LV06|90 building assembly|
|LV08|LV07|collision/navigation validated|
|LV09|LV08,12 core|48 NPC routines|
|LV10|LV08|8 interiors|
|LV11|LV09,LV10,15,16|quest/dialogue/discovery integration|
|LV12|LV11|lighting/VFX|
|LV13|LV11|spatial audio|
|LV14|LV12,LV13|profiling/optimization|
|LV15|LV14|acceptance report|
LV01–04 preproduction/prototype; LV05–06 asset gate; LV07–15 M6/M7. No independent milestone sign-off bypass.
## Acceptance checklist
- 12 districts, 31 POI, 90 building instances, 48 NPC, 8 interiors match approved manifest.
- Main route 10–15 minutes in village, full demo 30–60 minutes; optional lore not mandatory.
- All 8 discoveries, all quest branches, checkpoint/rest, portal return, safe zone and training work.
- No missing collision, stuck NPC, duplicated rewards, inaccessible quest giver, fake UI or lost state.
- QA16–21 evidence, screenshots, route timing, profiling logs, asset licenses and owner sign-off.
If scope exceeds budget, CR reduces B/C density first; no silent cuts or unapproved lore.

## Owner decision update — 2026-12-25
Asset pipeline approved; actual staffing, street prototype and benchmark remain pending. Do not mark acceptance PASS without evidence.


## Bổ sung hình tham chiếu triển khai — Review Candidate

Review visual target; acceptance cần evidence thực tế, không dùng ảnh làm PASS.

Xem [Visual Reference Implementation Guide](../art/21_VISUAL_REFERENCE_IMPLEMENTATION_GUIDE.md) để đọc từng khung, yêu cầu chức năng và quy tắc xử lý sai lệch ảnh. Ảnh không phải asset runtime, không thay đổi đặc tả, không là Golden Reference đã duyệt.

**VR01 — Gameplay benchmark / street slice**

[VR01 — Gameplay benchmark / street slice](../art/references/concept/01_gameplay_target.png)

**VR08 — Thanh Khê: diện mạo district**

[VR08 — Thanh Khê: diện mạo district](../art/references/concept/08_township_art.png)

**VR09 — Interior / modular materials**

[VR09 — Interior / modular materials](../art/references/concept/09_interiors_modules.png)

**TK01 — Thanh Khê logical layout**

[TK01 — Thanh Khê logical layout](../art/references/technical/TK01_logical_layout.png)
