# 05 — Character Balance

Vạn Đạo Tu Tiên | Chapter 01 Vertical Slice

**Status:** Review Candidate — chưa được chủ dự án sign-off. Các số liệu là baseline đề xuất.

## Character creation data
Name 1–16 visible characters, trim whitespace, reject control characters; two fixed archetypes: char_male and char_female. Appearance has no stat impact. D6 uniform 1/6 each, single committed result per character. RNG injectable for tests; no reroll on load.
| Face | Profile ID | Modifier |
|---|---|---|
|1|destiny_body|HP +20|
|2|destiny_agile|dodge cooldown ×0.8|
|3|destiny_insight|skill cooldown ×0.9|
|4|destiny_spirit|Qi +20|
|5|destiny_luck|potion drop probability +15 percentage points, cap 100%|
|6|destiny_anomaly|ATK +1, Qi +10|
Base HP100 Qi50 ATK10 DEF2. Derived = base + profile + realm + equipment. HP/Qi clamp 0..max; equipping does not heal; breakthrough fills both once. Starting Vải Y equipped DEF+1. No critical, elemental resist or hidden stats in demo. Spiritual root type remains undisclosed at finale per 18; no combat modifier in chapter; D6 not root.
## Balance targets
At boss entry: base profile HP130 Qi70 ATK17 (iron sword +4, realm +3), DEF3 with cloth or 5 with leather. Boss HP1200 provisional M4 greybox baseline; tune per 06/14/19. All six profiles must finish without side quests. No paid rerolls.
## Tests
Force each face, verify exact modifiers, persistence, no duplicate bonus, invalid profile rejection. Test equip/unequip and clamp.

## Primary attributes / Derived Stats (proposed baseline)
Keep source STR (strength), CON (constitution), AGI (agility), INT (intellect), SPR (spirit). Base 10 each; no manual allocation in demo. D6 assigns entire immutable profile:
|Face|STR|CON|AGI|INT|SPR|Extra passive|
|---|---:|---:|---:|---:|---:|---|
|1|10|14|10|10|10|none|
|2|10|10|14|10|10|none|
|3|10|10|10|12|10|none|
|4|10|10|10|10|14|none|
|5|10|10|10|10|10|potion drop +15 percentage points|
|6|11|10|10|10|12|none|
HPmax = 50 + 5*CON; Qimax = 5*SPR; ATK = STR; DEF = floor(CON/5) capped at 2 for starting profile (equivalently base DEF=2 for all six); dodge cooldown multiplier = 1 - 0.05*(AGI-10); skill cooldown multiplier = 1 - 0.05*(INT-10). Add realm/equipment bonuses afterward. These formulas reproduce the existing D6 modifiers exactly; do not apply the earlier modifier table a second time. DEF fixed at 2 before equipment in demo; no independent INT damage or SPR regen modifier. Derived stats recomputed from profile ID/D6, never serialized as authority. Test all six against original modifier table and boss-entry values adjusted per profile.

## Owner decision update — 2026-12-25
Appearance independent of D6 and primary attributes; 2 fixed archetypes. No stat effect.

Stamina baseline (proposed): max 100 for all D6 profiles, regen 10/s after 1.5s without spending; no attribute scaling in Chapter 1. See 20.


## Bổ sung hình tham chiếu triển khai — Review Candidate

D6 chỉ số và archetype; ảnh không quyết định balance. Portrait riêng và stat thật.

Xem [Visual Reference Implementation Guide](../art/21_VISUAL_REFERENCE_IMPLEMENTATION_GUIDE.md) để đọc từng khung, yêu cầu chức năng và quy tắc xử lý sai lệch ảnh. Ảnh không phải asset runtime, không thay đổi đặc tả, không là Golden Reference đã duyệt.

**VR06 — Hai archetype cố định / turnaround / portrait**

[VR06 — Hai archetype cố định / turnaround / portrait](../art/references/concept/06_character_identity.png)

**VR02 — Title / Continue / Create / D6**

[VR02 — Title / Continue / Create / D6](../art/references/concept/02_entry_flow.png)

**VR04 — Inventory / stats / merchant / icons**

[VR04 — Inventory / stats / merchant / icons](../art/references/concept/04_inventory_merchant.png)
