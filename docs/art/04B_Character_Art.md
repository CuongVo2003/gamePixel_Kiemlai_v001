# 04B — Fixed archetypes

Status: REVIEW CANDIDATE; proposed technical baseline.

## System objective and functional requirements
Two fixed actors char_male and char_female, same gameplay stats. Semi-realistic mortal robes, no hair or palette variants. Separate gameplay actor, head portrait and profile illustration; two masters per portrait category if distinct crops required. NPCs use modular environment-compatible visual language; enemies recognizable by silhouette.

## Technical specification / data contract
CharacterArchetypeDefinition per 20; portrait and profile Texture2D catalog references; save stores archetype ID only. Proposed 192px actor height, 1024x1536 profile, feet pivot.

## Visual reference
![Original schematic](references/ref_character.png)
Reference is a schematic, not finished concept art or approved Golden Reference.

## Execution pipeline
Read 04 and 08; produce a small prototype, capture evidence, review with owner, then batch only approved assets.

## Acceptance criteria / Definition of Done
Approve front/side/back identity sheets and both in-game actors; profile and HUD crops match actor identity; no sprite in Continue.

## Dependencies and out of scope
04, 10, 12G, 17, 19, 20 as applicable. No unapproved art style changes, no pixel substitution, no mass production before gate.


## Bổ sung hình tham chiếu triển khai — Review Candidate

Turnaround, portrait, silhouette; không phải spritesheet.

Xem [Visual Reference Implementation Guide](21_VISUAL_REFERENCE_IMPLEMENTATION_GUIDE.md) để đọc từng khung, yêu cầu chức năng và quy tắc xử lý sai lệch ảnh. Ảnh không phải asset runtime, không thay đổi đặc tả, không là Golden Reference đã duyệt.

**VR06 — Hai archetype cố định / turnaround / portrait**

![VR06 — Hai archetype cố định / turnaround / portrait](references/concept/06_character_identity.png)

**VR07 — NPC quan trọng / enemy silhouettes**

![VR07 — NPC quan trọng / enemy silhouettes](references/concept/07_npc_enemies.png)
