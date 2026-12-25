# 15 — Inventory Equipment Skills

Vạn Đạo Tu Tiên | Chapter 01 Vertical Slice

**Status:** Review Candidate — chưa được chủ dự án sign-off. Các số liệu là baseline đề xuất.

## M2 inventory core / M5 equipment UI
20 normal slots; equipment slots weapon/armor/accessory; reserved quest pouch for unique mandatory items and pending main rewards, not usable for arbitrary storage. Stack cap consumables/materials 20, gear 1. No discard of quest items; basic merchant; no crafting. Loot auto-pickup within 0.8 tiles, if full stays on ground until zone unload; mandatory rewards never lost. Main reward overflow queued in persistent pouch and transferable when space available; mandatory gear can equip directly from pouch.
| ID | Name | Type / effect | Source |
|---|---|---|---|
|wood_sword|Mộc Kiếm|weapon ATK+1|mq_01|
|iron_sword|Thiết Kiếm|weapon ATK+4|mq_03|
|cloth|Vải Y|armor DEF+1|start equipped|
|boar_armor|Da Trư Giáp|armor DEF+3|sq_02|
|jade_pendant|Ngọc Bội|accessory Qi+10|sq_01|
|hp_pill|Hồi Huyết Đan|HP+40|quest/loot|
|qi_pill|Hồi Khí Đan|Qi+25|quest/loot|
|fang|Nanh Sói|material|wolf|
|hide|Da Trư|material|boar|
|boss_core|Lang Vương Tinh Hạch|unique quest|boss|
Equip transaction swaps previous gear into free slot or rejects; no duplicate item. Use pill only if resource below max; clamp and consume once. Skills fixed slots 1 sword_wave, 2 whirlwind, 3 spirit_finger, 4 sword_control; locked until quest/realm. No skill tree.
## Acceptance
Full bag, stack overflow, equip swap, mandatory reward overflow, delivery consumption, pill cooldown, save/load, duplicate reward and invalid ID tests.

MerchantService uses gold wallet and InventoryRuntime atomic transactions. Fixed stock and prices in 20; quest items and equipped gear cannot be sold.


## Bổ sung hình tham chiếu triển khai — Review Candidate

20 bag, gear, pouch, 10 icon, merchant; không dùng icon hay số liệu sai trong ảnh.

Xem [Visual Reference Implementation Guide](../art/21_VISUAL_REFERENCE_IMPLEMENTATION_GUIDE.md) để đọc từng khung, yêu cầu chức năng và quy tắc xử lý sai lệch ảnh. Ảnh không phải asset runtime, không thay đổi đặc tả, không là Golden Reference đã duyệt.

**VR04 — Inventory / stats / merchant / icons**

![VR04 — Inventory / stats / merchant / icons](../art/references/concept/04_inventory_merchant.png)
