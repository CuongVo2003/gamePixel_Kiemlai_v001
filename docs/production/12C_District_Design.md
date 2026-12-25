# 12C District Design

**Status: Review Candidate.** Vạn Đạo Tu Tiên — Chapter 01.

## District set dressing and POI registry
| District | POI IDs / contents | Tier |
|---|---|---|
|dist_01|creek_spawn (34,130), fishing_pier (18,136), watermill (26,119)|A/B/B|
|dist_02|player_home (54,119), common_well (48,110), laundry_alley (62,125)|A/B/B|
|dist_03|ancient_tree (80,80), old_well (72,75), notice_board (88,82)|A/B/A|
|dist_04|pharmacy (115,85), tea_house (130,90), market_stalls (145,78)|A/B/B|
|dist_05|sealed_gate (132,40), clan_courtyard (145,50)|B/C|
|dist_06|blacksmith (55,45), pottery_kiln (48,35), carpenter (62,52)|A/B/B|
|dist_07|vegetable_yard (140,130), livestock_pen (150,140)|B/C|
|dist_08|unknown_shrine (140,10), broken_statue (145,12)|B/B|
|dist_09|ancestral_hall (80,40), academy (92,30), archive (90,45), training_ground (88,52)|A/B/B/A|
|dist_10|terrace_fields (12,30), irrigation (30,50)|B/B|
|dist_11|stone_bridge (27,80), bridge_mark (34,83)|A/B|
|dist_12|south_gate (80,159), watch_post (88,150)|C/B|
31 POI; C scenery visible but not enterable. A functional, B optional exploration. District identity: dist_02 worn earth walls, dist_05 tall stone walls, dist_06 soot and workshops, dist_04 fabric awnings, dist_10 green terraces, dist_08 moss and sparse vegetation. No procedural random placement on critical path. Use handcrafted composition and prop variation.
## Acceptance
Each district recognizable even when minimap hidden; no fake interaction prompts; all A/B POI accessible or inspectable; C has visible boundary.


## Bổ sung hình tham chiếu triển khai — Review Candidate

Tham khảo distinct districts, props và interior; tier/POI phải theo 12C.

Xem [Visual Reference Implementation Guide](../art/21_VISUAL_REFERENCE_IMPLEMENTATION_GUIDE.md) để đọc từng khung, yêu cầu chức năng và quy tắc xử lý sai lệch ảnh. Ảnh không phải asset runtime, không thay đổi đặc tả, không là Golden Reference đã duyệt.

**VR08 — Thanh Khê: diện mạo district**

![VR08 — Thanh Khê: diện mạo district](../art/references/concept/08_township_art.png)

**VR09 — Interior / modular materials**

![VR09 — Interior / modular materials](../art/references/concept/09_interiors_modules.png)

**TK01 — Thanh Khê logical layout**

![TK01 — Thanh Khê logical layout](../art/references/technical/TK01_logical_layout.png)
