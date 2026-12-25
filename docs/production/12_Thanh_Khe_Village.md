# 12 — Thanh Khe Village

Vạn Đạo Tu Tiên | Chapter 01 Vertical Slice

**Status:** Review Candidate — chưa được chủ dự án sign-off. Các số liệu là baseline đề xuất.

## M3 system core / M6 content | Dependencies M2 inventory + 02
Zone z_thanh_khe 160×160 logical tiles. Tọa độ chính thức đề xuất xem 12B; thay thế toàn bộ layout 40×40 cũ. Walkable path width ≥2 tiles; safe zone entire map; no enemies. Return portals spawn 2 tiles inside boundary. Mountain gate requires boss claim + report.
## Quest engine
States LOCKED→AVAILABLE→ACTIVE→READY→CLAIMED. Objectives talk, move, attack_dummy, dodge, kill, inspect_unique, deliver, realm. Event payload includes entity ID and unique instance where needed. Delivery consumes items only in reward transaction. Main rewards reserve capacity; if full, leave READY and show message. Mandatory auto rewards use reserved quest storage (15). Quest flags and rewards atomic.
## Dialogue engine
Data nodes speaker_id, text, choices, next_id, conditions, event_id. Bottom panel, lock player input, pause combat (safe NPC only), E advances, Esc closes unless mandatory finale. Typewriter optional; first click completes text, second advances. No reward on opening panel.
## Tutorial sequence
A Đào: WASD then E; dummy: LMB 3 valid hits, Space once; inventory I and equip sword shown after mq_01; forest entry teaches RMB/Tab; skill unlock teaches 1; low HP teaches 4; breakthrough teaches K. Prompts dismiss on successful action, replay from H. Rest at cp_village restores HP/Qi, no cost.
## Acceptance
Walk entire layout, all NPC branches, gate conditions, duplicate reward prevention, optional quest skip, save/load, no mandatory quest softlock.

## Township implementation
12A–I là phần bắt buộc của file này. M3 xây quest/dialogue core với fixture nhỏ; M6 mới assemble trấn hoàn chỉnh. Critical path giữ mq_01–02, mq_03 return, mq_06 report. Optional discovery không khóa progression. Safe zone toàn trấn, không combat ngoài dummy. Gate Nam chỉ scenery trong demo, Đông nối Trúc Lâm, Bắc nối Thanh Vân Phong.

Merchant interaction at existing forge and pharmacy NPCs; no additional mandatory quest. Basic minimap supports district navigation; see 20.


## Bổ sung hình tham chiếu triển khai — Review Candidate

Village arrival, tutorial, quest dialogue, E interaction, main layout.

Xem [Visual Reference Implementation Guide](../art/21_VISUAL_REFERENCE_IMPLEMENTATION_GUIDE.md) để đọc từng khung, yêu cầu chức năng và quy tắc xử lý sai lệch ảnh. Ảnh không phải asset runtime, không thay đổi đặc tả, không là Golden Reference đã duyệt.

**VR01 — Gameplay benchmark / street slice**

![VR01 — Gameplay benchmark / street slice](../art/references/concept/01_gameplay_target.png)

**VR03 — HUD / dialogue / combat / settings**

![VR03 — HUD / dialogue / combat / settings](../art/references/concept/03_hud_dialogue.png)

**VR08 — Thanh Khê: diện mạo district**

![VR08 — Thanh Khê: diện mạo district](../art/references/concept/08_township_art.png)

**TK01 — Thanh Khê logical layout**

![TK01 — Thanh Khê logical layout](../art/references/technical/TK01_logical_layout.png)
