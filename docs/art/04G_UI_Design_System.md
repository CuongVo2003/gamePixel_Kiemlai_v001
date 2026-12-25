# 04G — Ancient Jade and Ink

Status: REVIEW CANDIDATE; proposed technical baseline.

## System objective and functional requirements
Jade black #142522, jade #355B50, gold #BFA16B, rice paper #E5DBC3, Qi #548DA9, danger #A34D45. Warm gold accents, restrained ornament. Three portrait save cards; HUD, inventory, merchant, cultivation, dialogue, minimap and system panel share tokens.

## Technical specification / data contract
Godot Theme resource, StyleBoxFlat/Texture, NinePatchRect, Containers, CanvasLayer; font with Vietnamese glyphs; focus navigation and input modal ownership.

## Visual reference
![Original schematic](references/ref_ui.png)
Reference is a schematic, not finished concept art or approved Golden Reference.

## Execution pipeline
Read 04 and 08; produce a small prototype, capture evidence, review with owner, then batch only approved assets.

## Acceptance criteria / Definition of Done
Test 1080p and 720p, Vietnamese wrapping, keyboard focus, empty/corrupt saves, portrait fallback, cooldown and resource costs; no clipped labels.

## Dependencies and out of scope
04, 10, 12G, 17, 19, 20 as applicable. No unapproved art style changes, no pixel substitution, no mass production before gate.


## Bổ sung hình tham chiếu triển khai — Review Candidate

Bố cục, style UI, HUD anchor; dùng text/spec gốc và bind dữ liệu thật.

Xem [Visual Reference Implementation Guide](21_VISUAL_REFERENCE_IMPLEMENTATION_GUIDE.md) để đọc từng khung, yêu cầu chức năng và quy tắc xử lý sai lệch ảnh. Ảnh không phải asset runtime, không thay đổi đặc tả, không là Golden Reference đã duyệt.

**VR02 — Title / Continue / Create / D6**

![VR02 — Title / Continue / Create / D6](references/concept/02_entry_flow.png)

**VR03 — HUD / dialogue / combat / settings**

![VR03 — HUD / dialogue / combat / settings](references/concept/03_hud_dialogue.png)

**VR04 — Inventory / stats / merchant / icons**

![VR04 — Inventory / stats / merchant / icons](references/concept/04_inventory_merchant.png)

**VR05 — Cultivation / meditation / H system**

![VR05 — Cultivation / meditation / H system](references/concept/05_cultivation_system.png)

**UI01 — HUD 1920×1080 anchor contract**

![UI01 — HUD 1920×1080 anchor contract](references/technical/UI01_hud_anchor_contract.png)


### Bổ sung visual detail
![VR14 — SaveSlot states, death, retry và chapter complete](references/concept/14_ui_terminal_states.png)

Tham chiếu review candidate; authority giữ nguyên.
