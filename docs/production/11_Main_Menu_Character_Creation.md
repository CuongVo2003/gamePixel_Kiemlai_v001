# 11 — Main Menu Character Creation

Vạn Đạo Tu Tiên | Chapter 01 Vertical Slice

**Status:** Review Candidate — chưa được chủ dự án sign-off. Các số liệu là baseline đề xuất.

## M3 | Dependencies M2 runtime/save + 02/05
Flow: Title → New Game → select slot (confirm overwrite if occupied) → cinematic acts 1–2 → creation → D6 → confirm → atomic initial save → act 3 wake scene. Continue → three SaveSlotCards → validate selected slot → load checkpoint; Settings audio/display; Quit confirmation. Skip cinematic does not skip D6. Name and fixed archetype portrait preview; one roll button, animation 1.5s, result displayed with actual modifiers. After roll lock appearance/name or allow edit without reroll; commit only once. Persist pending roll in draft save to prevent restart reroll; explicit discard starts new character.
## Data flow
CreationDraft → validate → RNG face → persist draft → commit CharacterRuntime + inventory + quest mq_01 → SaveManager → SceneRouter. Failed save stays on screen with retry. No gameplay before commit.
## Acceptance
All six forced outcomes, invalid names, restart after roll, skip, continue, overwrite confirmation, failed write, keyboard/mouse focus. No placeholder buttons in release.

## Owner decision update — 2026-12-25
Exactly two fixed archetypes; no hair, palette or body sliders. Preview and save/load both. Appearance independent of D6.

SaveSlotCard uses HD 2D portrait, never gameplay sprite. See 20 for metadata and UI states.


## Bổ sung hình tham chiếu triển khai — Review Candidate

Bốn khung title/card/creation/D6; field và mọi state lỗi theo 11/20.

Xem [Visual Reference Implementation Guide](../art/21_VISUAL_REFERENCE_IMPLEMENTATION_GUIDE.md) để đọc từng khung, yêu cầu chức năng và quy tắc xử lý sai lệch ảnh. Ảnh không phải asset runtime, không thay đổi đặc tả, không là Golden Reference đã duyệt.

**VR02 — Title / Continue / Create / D6**

![VR02 — Title / Continue / Create / D6](../art/references/concept/02_entry_flow.png)

**VR06 — Hai archetype cố định / turnaround / portrait**

![VR06 — Hai archetype cố định / turnaround / portrait](../art/references/concept/06_character_identity.png)


### Bổ sung visual detail
![VR14 — SaveSlot states, death, retry và chapter complete](../art/references/concept/14_ui_terminal_states.png)

Chỉ design reference; state, data, timing và gate theo contract gốc.
