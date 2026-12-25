# 04J — Art benchmark gate

Status: REVIEW CANDIDATE; proposed technical baseline.

## System objective and functional requirements
M1 benchmark: street slice, both actors, NPC, stream, roof occlusion, shadows, HUD, profile, sword wave. Measure production hours before committing to full township.

## Technical specification / data contract
Capture fixed camera screenshots, frame-time p50/p95, memory and renderer/build metadata. Proposed p95 <= 16.7ms target; record exceptions and change request.

## Visual reference
![Original schematic](references/ref_env_depth.png)
Reference is a schematic, not finished concept art or approved Golden Reference.

## Execution pipeline
Read 04 and 08; produce a small prototype, capture evidence, review with owner, then batch only approved assets.

## Acceptance criteria / Definition of Done
Owner approves Golden Reference and screenshot comparison; no bulk production before approval. M4G combat readability, M6 full map, M7 regression.

## Dependencies and out of scope
04, 10, 12G, 17, 19, 20 as applicable. No unapproved art style changes, no pixel substitution, no mass production before gate.


## Advanced texture and material extension
Read docs/art/04K–04P and VISUAL_REFERENCE_INDEX.md. Six local annotated procedural studies accompany the six contracts. Diffuse-first, selective 2D normal/specular, terrain blending, shared material registry and measured optimization are required design review topics at M1. Numeric budgets are proposed; no runtime validation or Golden Reference approval. Existing freeze and authorization gates remain unchanged.


## Bổ sung hình tham chiếu triển khai — Review Candidate

Benchmark candidate để duyệt; chưa xác nhận FPS hay hiệu năng.

Xem [Visual Reference Implementation Guide](21_VISUAL_REFERENCE_IMPLEMENTATION_GUIDE.md) để đọc từng khung, yêu cầu chức năng và quy tắc xử lý sai lệch ảnh. Ảnh không phải asset runtime, không thay đổi đặc tả, không là Golden Reference đã duyệt.

**VR01 — Gameplay benchmark / street slice**

![VR01 — Gameplay benchmark / street slice](references/concept/01_gameplay_target.png)

**VR06 — Hai archetype cố định / turnaround / portrait**

![VR06 — Hai archetype cố định / turnaround / portrait](references/concept/06_character_identity.png)

**VR11 — Skill / dodge / telegraph / thiền**

![VR11 — Skill / dodge / telegraph / thiền](references/concept/11_combat_motion_vfx.png)


### Bổ sung visual detail
![VR13 — Animation key poses và 8-way facing](references/concept/13_animation_pose_study.png)

Tham chiếu review candidate; authority giữ nguyên.
