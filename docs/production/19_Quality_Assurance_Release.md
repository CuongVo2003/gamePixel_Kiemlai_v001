# 19 — Quality Assurance Release

Vạn Đạo Tu Tiên | Chapter 01 Vertical Slice

**Status:** Review Candidate — chưa được chủ dự án sign-off. Các số liệu là baseline đề xuất.

## M7 | Dependencies all implementation gates
| Test ID | Scenario | Expected |
|---|---|---|
|QA01|fresh start + cinematic skip|creation reachable|
|QA02|all six D6 outcomes + reload|same profile, correct stats|
|QA03|eight-way movement/occlusion|no clipping, stable camera|
|QA04|main quest sequence|all rewards once, 100 tu vi|
|QA05|full inventory + mandatory reward|no progression block|
|QA06|optional delivery|correct consumption and reward|
|QA07|all combat skills/targeting|damage/timing per 06|
|QA08|death in each hunting zone|checkpoint, no loss, reset|
|QA09|boss death/retry/victory/load|one core, defeated persists|
|QA10|breakthrough cancel/commit/load|one realm increase|
|QA11|corrupt save + backup|clear recovery flow|
|QA12|finale + completed continue|chapter flag persists|
|QA13|UI 720p/1080p + Vietnamese|no clipping/input leak|
|QA14|audio buses and cues|volume controls, no clipping|
|QA15|Windows clean install offline|boot/play/save without editor|
## Playtest protocol
At least 6 fresh runs covering all profiles; record segment times, deaths, boss TTK, consumables, confusion points, quest blockers. Target 30–60 min first-time main route, no mandatory grind, boss 45–120s novice target. Optional content may extend time. Tune only through approved CR. Proposed performance target 60 FPS at 1080p on owner-approved reference PC; record frame time and hardware, not assumed benchmark.
## Release gate
Zero crash, data loss, progression blocker or critical UI defect. All mandatory QA pass with evidence. No placeholder art/buttons in main path, licenses documented, credits complete, export Windows x86_64, test outside editor, archive build + commit hash + known issues + save schema version. Owner signs off. No actual tests or build performed by this document package.

## Township QA extension
QA16 all 12 district routes and 31 POI reachable or explicitly scenery; QA17 25 chunk boundaries no NPC duplication, lost interaction or state; QA18 8 interiors return anchors and checkpoint reload; QA19 discovery once, optional skip still completes; QA20 48 NPC stress + 90 proxy/building instances, profile 1080p on approved hardware; QA21 critical path village 10–15 min, full main route 30–60 min. Record actual timings and frame-time percentiles, not claimed PASS. Release requires 12I sign-off.

## Review regression cases
Validate dlg_/dist_ typed IDs, all dialogue next/choice targets and event whitelist, all six attribute profiles, M2 integration acceptance, pre-breakthrough meditation reachability and arena gate. These are planned tests, not PASS results.

## Owner decision update — 2026-12-25
Reference PC approved per 08; 60 FPS is target, not measured. Add QA for all 2 fixed archetypes, save/load, asset provenance and matching engine/export version.

## M4G — Early greybox playtest (mandatory before M5)
Use test-only fixture for post-breakthrough stats, iron sword, skills, pills, quest flags and four-zone critical-path proxies; M5/M6 content not yet implemented, so this is not final demo validation. Run six fresh profile routes, at least one basic-only boss run and one mixed-skill run per profile; recruit novice testers where possible, label developer runs separately. Record route segment time, boss TTK from aggro to death, attack uptime, skill damage, deaths, consumables, navigation blockers and projected total time including missing content estimates. Target boss novice 45–120s and projected main route 30–60min. If no novice testers, mark novice pacing unverified. Fix blockers and repeat affected runs; owner approves balance CR and M4G report before M5. M7 repeats full integrated playtest with actual content and release QA.
QA22 logical geometry eight directions, exact boundary and camera invariance; QA23 five checkpoint pairs and invalid pair rejection; QA24 128 archetype/action/direction coverage; QA25 boss half-health summon once and pacing; QA26 M4G evidence and regression. No runtime tests performed in this document review.

QA27: verify 31 unique POI and training anchor dist_09; measure actual elder→dummy→elder route (<=10s each way target), collision and quest completion. QA28: dlg_04a terminates at forge, dlg_05 only local elder interaction, A Đào stationary, finale never reveals root type.

QA27 three-slot isolation, corruption and portrait mapping; QA28 minimap transforms and hidden POI; QA29 merchant atomicity and quest item protection; QA30 stamina and sword_control lifecycle. M4G includes sword_control fixture and stamina telemetry; M5 merchant integration; M6 route/minimap test.

## Master art integration
QA31: art benchmark screenshot comparison, shadow direction, depth, portrait identity and renderer performance. QA32: validate local reference links and asset provenance.


## Bổ sung hình tham chiếu triển khai — Review Candidate

Screenshot targets và chỉ dẫn QA; không thay test runtime thực.

Xem [Visual Reference Implementation Guide](../art/21_VISUAL_REFERENCE_IMPLEMENTATION_GUIDE.md) để đọc từng khung, yêu cầu chức năng và quy tắc xử lý sai lệch ảnh. Ảnh không phải asset runtime, không thay đổi đặc tả, không là Golden Reference đã duyệt.

**VR01 — Gameplay benchmark / street slice**

[VR01 — Gameplay benchmark / street slice](../art/references/concept/01_gameplay_target.png)

**VR03 — HUD / dialogue / combat / settings**

[VR03 — HUD / dialogue / combat / settings](../art/references/concept/03_hud_dialogue.png)

**UI01 — HUD 1920×1080 anchor contract**

[UI01 — HUD 1920×1080 anchor contract](../art/references/technical/UI01_hud_anchor_contract.png)

**TK01 — Thanh Khê logical layout**

[TK01 — Thanh Khê logical layout](../art/references/technical/TK01_logical_layout.png)

**TK02 — Trúc Lâm / Bãi Hoang / peak logical anchors**

[TK02 — Trúc Lâm / Bãi Hoang / peak logical anchors](../art/references/technical/TK02_hunting_peak_layout.png)
