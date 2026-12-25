# 12E Building Interior Design

**Status: Review Candidate.** Vạn Đạo Tu Tiên — Chapter 01.

## Eight playable interiors
| Interior ID | Exterior anchor | Contents / function |
|---|---|---|
|int_home|54,119|bed, mat, chest scenery; rest after mq_01|
|int_hall|80,40|altar, genealogy, elder dialogue fallback outside|
|int_forge|55,45|anvil, furnace, tools; no crafting|
|int_pharmacy|115,85|shelves, herbs; basic merchant|
|int_tea|130,90|tables, kettle, ambient lore|
|int_academy|92,30|desks, books, missing-page clue|
|int_pottery|48,35|kiln, pottery clue|
|int_shrine|140,10|statue, incense, clue|
Each 8×8 to 12×12 cells prototype, door trigger E, fade, paired return anchor 2 cells outside entrance verified in blockout. Interior entry optional; mandatory NPC remain exterior. Home rest available at exterior cp_village too. No loot chest or storage system. Remaining buildings facade only, closed doors without prompt. Roof fade for exterior occlusion, interior separate scene.
## Acceptance
Eight entry/exit roundtrips, save/load returns outdoor checkpoint, no trapped player, no duplicate NPC.


## Bổ sung hình tham chiếu triển khai — Review Candidate

Cutaway nội thất và ngoại thất; 8 interior thật theo 12E.

Xem [Visual Reference Implementation Guide](../art/21_VISUAL_REFERENCE_IMPLEMENTATION_GUIDE.md) để đọc từng khung, yêu cầu chức năng và quy tắc xử lý sai lệch ảnh. Ảnh không phải asset runtime, không thay đổi đặc tả, không là Golden Reference đã duyệt.

**VR09 — Interior / modular materials**

![VR09 — Interior / modular materials](../art/references/concept/09_interiors_modules.png)

**VR08 — Thanh Khê: diện mạo district**

![VR08 — Thanh Khê: diện mạo district](../art/references/concept/08_township_art.png)


### VR15 — Quán trà, học đường, xưởng gốm, cổ miếu
![VR15 — Interior concept](../art/references/concept/15_remaining_interiors.png)

VR09 + VR15 bao phủ 8 nội thất. Scope/function/anchor theo 12E/12F.
