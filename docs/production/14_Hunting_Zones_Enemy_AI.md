# 14 — Hunting Zones Enemy AI

Vạn Đạo Tu Tiên | Chapter 01 Vertical Slice

**Status:** Review Candidate — chưa được chủ dự án sign-off. Các số liệu là baseline đề xuất.

## M4B core / M6 content | Dependencies 13,15 core,12 quest core
| Enemy ID | HP | ATK | DEF | Attack telegraph / recovery | Loot |
|---|---:|---:|---:|---|---|
|en_thanh_lang|40|8|1|bite 0.45/0.65s|fang 100%, HP pill 10%|
|en_doc_dang|35|7|0|spit 0.7/1s|Qi pill 20%|
|en_thiet_tru|70|10|4|charge 0.8/1.2s|hide 100%, HP pill 15%|
|boss_lang_vuong|1200|14|3|see below|core guaranteed once|
AI Idle/Patrol→Detect→Chase→Attack→Recovery; Hit/Dead; Leash→Return→Idle. Aggro 4 tiles, leash 8 from spawn, speed wolf 2.6, boar 2, vine stationary. Attack range wolf 1.1, vine 4, boar charge 4. Leash restores HP and clears target. NavigationAgent2D or validated equivalent, no wall penetration. Ordinary respawn 45s only outside player radius 5, or on zone reload. Quest kill event once per instance. No XP/tu vi from kills in demo.
## Level layout
Trúc Lâm 50×40: village portal (0,20), cp_forest (3,20), wolf packs 2 each around (12,12),(23,20),(34,28), vines (20,8),(32,12), optional scenic clearing (40,8), wasteland portal (49,20) locked until mq_03. No mandatory chest (not in item budget).
Bãi Hoang 50×50: forest portal (0,25), cp_waste (3,25), traces (12,18),(23,25),(32,32), boars at (14,30),(24,34),(34,18), safe meditation point (33,25), boss arena center (43,25), radius 6, gate requires realm.qi_1. Keep safe route from checkpoint to meditation point after objectives.
## Boss encounter
Pounce telegraph 0.8s, 1.5×ATK, radius 1.2; tail sweep 0.65s, 1.2×ATK, rear/side 240° radius 2; summon two wolves once at HP≤50% max HP (600 at baseline), 1.2s telegraph, no damage. Recovery 1.0/1.2/1.5s respectively. Alternate pounce/sweep based on distance; summon priority once. Arena exit disabled during encounter except death; no attack outside arena. Death resets boss, summons, gate. Victory clears summons, grants core once, opens return route; no boss respawn after save/load.
## Acceptance
Five wolves and three boars available without waiting; all traces distinct; side loot guaranteed; pathfinding, telegraphs, boss reset, one-time core, no softlock. No gathering nodes.

## World connection
Forest portal (0,20) nối east gate của 12B, return spawn trong trấn (155,80). Không thay đổi layout hunting zones hoặc số quest. Return mq_03 phải có đường ngắn về forge; không thêm yêu cầu khám phá trấn.

## Progression reachability regression
Meditation center (33,25), interaction radius 1 tile; arena center (43,25), radius 6. Minimum separation from arena boundary is 3 tiles including interaction radius. Before realm.qi_1, navigation must reach meditation from cp_waste without crossing arena or requiring boss defeat. Disable enemy aggro within meditation radius; verify no enemy can enter this safe area. Test all six profiles with arena locked, then breakthrough and gate unlock. Geometry check alone is not a navigation test.

Boss HP1200 is provisional; M4G measures pacing before M5. Checkpoint IDs and zone pairs per 07. All AI distances and telegraphs use logical geometry per 06.


## Bổ sung hình tham chiếu triển khai — Review Candidate

Enemy silhouettes, 3 hunting/peak maps, boss telegraph; exact anchors ở 14/18.

Xem [Visual Reference Implementation Guide](../art/21_VISUAL_REFERENCE_IMPLEMENTATION_GUIDE.md) để đọc từng khung, yêu cầu chức năng và quy tắc xử lý sai lệch ảnh. Ảnh không phải asset runtime, không thay đổi đặc tả, không là Golden Reference đã duyệt.

**VR07 — NPC quan trọng / enemy silhouettes**

![VR07 — NPC quan trọng / enemy silhouettes](../art/references/concept/07_npc_enemies.png)

**VR10 — Trúc Lâm / Bãi Hoang / boss / Thanh Vân Phong**

![VR10 — Trúc Lâm / Bãi Hoang / boss / Thanh Vân Phong](../art/references/concept/10_biomes_boss_peak.png)

**TK02 — Trúc Lâm / Bãi Hoang / peak logical anchors**

![TK02 — Trúc Lâm / Bãi Hoang / peak logical anchors](../art/references/technical/TK02_hunting_peak_layout.png)

**VR11 — Skill / dodge / telegraph / thiền**

![VR11 — Skill / dodge / telegraph / thiền](../art/references/concept/11_combat_motion_vfx.png)


### Bổ sung visual detail
![CB01 — Logical geometry và projected telegraph](../art/references/technical/CB01_logical_combat_geometry.png)

Chỉ design reference; state, data, timing và gate theo contract gốc.
