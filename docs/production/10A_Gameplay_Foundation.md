# 10A — Gameplay Foundation (M2)
Status: Review Candidate. Dependencies: M0/M1 accepted; 03,05,07,15 approved.
## Objective
Build persistent domain state before quest/dialogue and combat. No production quest or enemy content.
## Work packages
M2.1 GameSession ownership: GameRoot creates one session; CharacterRuntime initializes profile and attributes from 05, emits immutable snapshots. Test all D6 faces, HP/Qi/stamina clamps, no duplicate modifiers.
M2.2 InventoryRuntime: 20 slots, stack limits, equipment and quest pouch per 15. Implement atomic add/remove/equip/consume and overflow; reject invalid IDs without partial mutation. No final UI required.
M2.3 ProgressionRuntime: realm.mortal, cultivation integer, skill/manual registries; commands validate IDs. QuestRuntime storage interface only; actual quest engine M3.
M2.4 SaveManager: schema v1, three isolated slots, atomic temp/backup, validate references and D6, reconstruct derived stats. Test corrupt and future versions, save failure, reload.
M2.5 SceneRouter: two fixture zones, checkpoint registry, input lock, transition rollback on invalid target; same session survives transition. Death gameplay implemented M4, persistence contract M2.
## Integration acceptance
Fixture grants mandatory reward with full bag, saves, changes zone, reloads; inventory, equipment, D6, HP/Qi and flags unchanged except explicitly committed changes. Invalid transaction leaves snapshot unchanged. No duplicate reward on replay. Headless tests plus manual two-zone smoke test; record commands, exit codes, logs and owner sign-off. M3 blocked until M2 accepted.

M2 checkpoint registry is the single authority defined in 07; fixture zones may use test-only IDs outside production saves. Validate all production zone/checkpoint pairs and unlock gates.

M2 inventory owns gold and atomic transaction primitives; M5 adds MerchantService and UI. M2 save tests include slot isolation and metadata.


## Bổ sung hình tham chiếu triển khai — Review Candidate

Đọc UI state snapshot tương ứng HP/Qi/Stamina, equipment, inventory, cultivation.

Xem [Visual Reference Implementation Guide](../art/21_VISUAL_REFERENCE_IMPLEMENTATION_GUIDE.md) để đọc từng khung, yêu cầu chức năng và quy tắc xử lý sai lệch ảnh. Ảnh không phải asset runtime, không thay đổi đặc tả, không là Golden Reference đã duyệt.

**VR03 — HUD / dialogue / combat / settings**

[VR03 — HUD / dialogue / combat / settings](../art/references/concept/03_hud_dialogue.png)

**VR04 — Inventory / stats / merchant / icons**

[VR04 — Inventory / stats / merchant / icons](../art/references/concept/04_inventory_merchant.png)

**VR05 — Cultivation / meditation / H system**

[VR05 — Cultivation / meditation / H system](../art/references/concept/05_cultivation_system.png)
