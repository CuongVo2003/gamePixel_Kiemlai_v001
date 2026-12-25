# 17 — HUD UI UX

Vạn Đạo Tu Tiên | Chapter 01 Vertical Slice

**Status:** Review Candidate — chưa được chủ dự án sign-off. Các số liệu là baseline đề xuất.

## M5 UI / M6 tutorial integration
Ancient jade/stone visual language, readable Vietnamese, CanvasLayer independent of camera. 1920×1080 reference, anchors for 16:9, test 1280×720. HUD top-left portrait HP/Qi/Stamina; top-right quest tracker; bottom-center basic/skills/pills with cooldown; target bar top-center only locked; notifications right. Dialogue bottom 25–30%, portrait/name/text/choices. Basic minimap upper-right; quest tracker below.
## Panels
I inventory 20 slots + quest pouch + equipment; C character base/derived stats and destiny; K cultivation progress/manual/breakthrough; H Vạn Đạo Hệ Thống profile, unlock log, quest details, tutorial replay; Esc pause/settings/return menu. Only one modal at a time; opening modal pauses gameplay, closes target input; Esc closes top modal first. Death overlay respawn button, no paid revive. Chapter complete screen per 18.
## Feedback
Hit flash, damage number, skill cooldown, insufficient Qi, out-of-range, full inventory, save indicator, blocked gate reason. Tooltip item stats and skill cost/range. Keyboard focus, scalable font, contrast, volume sliders, subtitle speed and instant option. No disabled fake future tabs.
## Acceptance
Every button works, no input leak, all Vietnamese glyphs, no clipping at both resolutions, HUD updates from snapshots, pause freezes timers, death/transition closes modal safely.

## Township exploration UI
Safe-zone action bar giảm opacity khi không tương tác; vẫn đọc được và trở lại bình thường khi luyện tập. H panel gồm Mệnh cách, Tu luyện, Cơ duyên (chỉ discovery đã gặp), Quest details, Tutorial replay. Không tab giả. Interaction E, inventory I, character C, cultivation K giữ keymap cũ. Minimap có thể bật/tắt. District title hiện 2s khi đổi district, không spam khi đứng biên; debounce 3s. Optional NPC không có quest marker; lore objects có prompt khi gần. Dialogue portrait chỉ NPC quan trọng, ambient bubble tối đa 2 dòng. 12F định nghĩa text.

## Owner decision update — 2026-12-25
Creation UI exposes two fixed archetypes. Display reference 1920×1080; retain 720p layout QA.

SaveSlotCard uses HD portrait; merchant modal shows gold, stock, buy/sell and transaction errors. Skill tooltip displays Qi and stamina costs. See 20.


## Bổ sung hình tham chiếu triển khai — Review Candidate

Đặc tả UI theo 17/20, dùng VR boards lấy thẩm mỹ và UI01 lấy anchor.

Xem [Visual Reference Implementation Guide](../art/21_VISUAL_REFERENCE_IMPLEMENTATION_GUIDE.md) để đọc từng khung, yêu cầu chức năng và quy tắc xử lý sai lệch ảnh. Ảnh không phải asset runtime, không thay đổi đặc tả, không là Golden Reference đã duyệt.

**VR03 — HUD / dialogue / combat / settings**

![VR03 — HUD / dialogue / combat / settings](../art/references/concept/03_hud_dialogue.png)

**UI01 — HUD 1920×1080 anchor contract**

![UI01 — HUD 1920×1080 anchor contract](../art/references/technical/UI01_hud_anchor_contract.png)

**VR04 — Inventory / stats / merchant / icons**

![VR04 — Inventory / stats / merchant / icons](../art/references/concept/04_inventory_merchant.png)

**VR05 — Cultivation / meditation / H system**

![VR05 — Cultivation / meditation / H system](../art/references/concept/05_cultivation_system.png)

**VR02 — Title / Continue / Create / D6**

![VR02 — Title / Continue / Create / D6](../art/references/concept/02_entry_flow.png)


### Bổ sung visual detail
![VR14 — SaveSlot states, death, retry và chapter complete](../art/references/concept/14_ui_terminal_states.png)

Chỉ design reference; state, data, timing và gate theo contract gốc.
