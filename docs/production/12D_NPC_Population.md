# 12D NPC Population

**Status: Review Candidate.** Vạn Đạo Tu Tiên — Chapter 01.

## Named roster (20 in town)
| ID | Name | District | Routine / line |
|---|---|---|---|
|npc_a_dao|A Đào|dist_01|stationary directions; dlg_01 dialogue in 02|
|npc_truong_thon|Lý Bá Sơn|dist_09|elder; main quest|
|npc_tho_ren|Vương Thiết|dist_06|forge; quest|
|npc_ba_thuoc|Tôn bà bà|dist_04|medicine; quest|
|npc_han|Hàn tiên sinh|dist_09|read; “Có trang sách đã mất từ lâu.”|
|npc_mac|Lão Mạc|dist_01|fish; “Đêm qua nước sáng như trăng.”|
|npc_thach|Tiểu Thạch|dist_03|play; “Đừng trèo lên cây cổ!”|
|npc_ly|Lý đại nương|dist_02|sweep; “Nhà trống ở cuối ngõ.”|
|npc_gray|Người áo xám|dist_05|stand; “Ngươi mới đến?”|
|npc_tra|Trần chủ quán|dist_04|serve; “Khách đường núi ít dần.”|
|npc_gom|Chu thợ gốm|dist_06|work; “Mảnh gốm này không giống đồ ta nung.”|
|npc_moc|Từ thợ mộc|dist_06|work; “Gỗ trúc năm nay khó kiếm.”|
|npc_nong|Hứa lão|dist_10|farm; “Nước ruộng vẫn đủ.”|
|npc_ve|Tạ hộ vệ|dist_05|guard; “Gia trạch không tiếp khách.”|
|npc_tre|Tiểu Liên|dist_07|walk; “Ta đang tìm con gà.”|
|npc_banh|Bà bán bánh|dist_04|idle; “Bánh mới ra lò.”|
|npc_mieu|Ông giữ miếu|dist_08|sweep; “Chớ động vào tượng đá.”|
|npc_cau|Đỗ phu|dist_11|walk; “Cầu này có trước đời ông ta.”|
|npc_cong|Lưu gác cổng|dist_12|guard; “Đường Nam chưa thông.”|
|npc_vai|Mạnh chủ vải|dist_04|work; “Vải mới chưa chuyển tới.”|
28 background instances: dist_01 2,dist_02 4,dist_03 3,dist_04 5,dist_05 2,dist_06 3,dist_07 4,dist_08 0,dist_09 1,dist_10 2,dist_11 1,dist_12 1. Total 48 town NPC; chấp sự ở peak ngoài count. Background no unique portrait, use role-based ambient lines. No trading UI.
## Runtime
Idle/Patrol/Work/Socialize/Interact/Return. Fixed 2–4 waypoint loops per mobile NPC within district; wait 2–5s; interaction interrupts and returns. Quest NPC stay at anchor while active quest. No 24h schedule. NPC collision must not block critical route; no persistent NPC positions. Ambient speech cooldown 20s, max 2 visible bubbles. Named NPC IDs unique, background IDs district+index.
## Acceptance
All 4 quest NPC always reachable; 48 instances no duplicate on chunk boundary; dialogue fallback; no ambient NPC blocks route.

## Ambient dialogue node contract
For each named NPC ambient line use node ID dlg_ambient_<npc_id>, speaker npc_id, condition no eligible quest dialogue, next END, event none. Background role lines use dlg_ambient_role_<role_id>; speaker resolved from interacting instance. No quest mutation.


## Bổ sung hình tham chiếu triển khai — Review Candidate

4 quest NPC làng và steward peak; ambient dialogue, silhouette và role. Không thêm NPC chức năng.

Xem [Visual Reference Implementation Guide](../art/21_VISUAL_REFERENCE_IMPLEMENTATION_GUIDE.md) để đọc từng khung, yêu cầu chức năng và quy tắc xử lý sai lệch ảnh. Ảnh không phải asset runtime, không thay đổi đặc tả, không là Golden Reference đã duyệt.

**VR07 — NPC quan trọng / enemy silhouettes**

![VR07 — NPC quan trọng / enemy silhouettes](../art/references/concept/07_npc_enemies.png)

**VR03 — HUD / dialogue / combat / settings**

![VR03 — HUD / dialogue / combat / settings](../art/references/concept/03_hud_dialogue.png)
