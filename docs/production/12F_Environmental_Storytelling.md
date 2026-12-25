# 12F Environmental Storytelling

**Status: Review Candidate.** Vạn Đạo Tu Tiên — Chapter 01.

## Discovery registry
| ID | POI | Trigger / exact text |
|---|---|---|
|disc_bridge|bridge_mark|E: “Vết khắc sâu như một đường kiếm.” System: “Kiếm ý chưa xác định.”|
|disc_well|old_well|E: “Không nhìn thấy đáy.” System: “Không thể đo khí tức.”|
|disc_pottery|pottery_kiln|E: “Hoa văn không thuộc kiểu gốm trong làng.”|
|disc_tree|ancient_tree|proximity once: “Phát hiện dao động bất thường.”|
|disc_book|archive / int_academy|E: “Một trang ghi chép đã bị xé.”|
|disc_statue|broken_statue / int_shrine|E: “Tượng đá không còn mặt.” System: “Quyền hạn không đủ.”|
|disc_fisher|npc_mac|dialogue: “Đêm qua nước sáng như trăng.”|
|disc_seal|sealed_gate|E: “Cửa đóng kín, dấu niêm phong còn nguyên.”|
InspectableObject emits discovery_requested(id); GameSession validates and sets flag once; H panel shows found clues only. Repeat inspect shows description but no repeated notification. No reward, no mandatory gate. Tree trigger radius 2 logical cells. No quest markers on lore. No promise that any clue yields an item in demo.
## Set dressing
dist_02 patched walls, laundry, jars; dist_04 baskets, awnings, tea steam; dist_06 soot, tools, broken pottery; dist_05 clean stone and guarded doors; dist_08 moss and weathered incense. Audio localized per 12G. Clues must be legible at fixed camera.
## Acceptance
Eight flags persist, no duplicate event, all optional except tree may be encountered naturally; finale works with zero flags.


## Bổ sung hình tham chiếu triển khai — Review Candidate

Đọc set dressing, dấu hiệu visual và Cơ duyên đã gặp; không tự thêm reward.

Xem [Visual Reference Implementation Guide](../art/21_VISUAL_REFERENCE_IMPLEMENTATION_GUIDE.md) để đọc từng khung, yêu cầu chức năng và quy tắc xử lý sai lệch ảnh. Ảnh không phải asset runtime, không thay đổi đặc tả, không là Golden Reference đã duyệt.

**VR08 — Thanh Khê: diện mạo district**

[VR08 — Thanh Khê: diện mạo district](../art/references/concept/08_township_art.png)

**VR09 — Interior / modular materials**

[VR09 — Interior / modular materials](../art/references/concept/09_interiors_modules.png)

**VR05 — Cultivation / meditation / H system**

[VR05 — Cultivation / meditation / H system](../art/references/concept/05_cultivation_system.png)


### VR15 — Quán trà, học đường, xưởng gốm, cổ miếu
![VR15 — Interior concept](../art/references/concept/15_remaining_interiors.png)

VR09 + VR15 bao phủ 8 nội thất. Scope/function/anchor theo 12E/12F.
