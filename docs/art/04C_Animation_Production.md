# 04C — Directional animation

Status: REVIEW CANDIDATE; proposed technical baseline.

## System objective and functional requirements
Eight actions idle, locomotion, attack, dodge, hit, death, cast, sword_control; 2 x 8 x 8 = 128 slots. Meditation adds two fixed-direction slots. Skeleton2D prototype with frame-by-frame fallback; no root motion.

## Technical specification / data contract
AnimationTree/AnimationPlayer visual state driven by gameplay state; cast startup/active/recovery from ability data; visual events cannot apply damage. Separate sword proxy lifecycle.

## Visual reference
![Original schematic](references/ref_character.png)
Reference is a schematic, not finished concept art or approved Golden Reference.

## Execution pipeline
Read 04 and 08; produce a small prototype, capture evidence, review with owner, then batch only approved assets.

## Acceptance criteria / Definition of Done
Test 128 slots plus meditation, pivot drift, cancellation, death, scene exit, sword return; record actual unique clips and hours.

## Dependencies and out of scope
04, 10, 12G, 17, 19, 20 as applicable. No unapproved art style changes, no pixel substitution, no mass production before gate.


## Bổ sung hình tham chiếu triển khai — Review Candidate

Pose và hiệu ứng diễn giải action slots; không lấy số frame, timing hoặc hit shape từ ảnh.

Xem [Visual Reference Implementation Guide](21_VISUAL_REFERENCE_IMPLEMENTATION_GUIDE.md) để đọc từng khung, yêu cầu chức năng và quy tắc xử lý sai lệch ảnh. Ảnh không phải asset runtime, không thay đổi đặc tả, không là Golden Reference đã duyệt.

**VR06 — Hai archetype cố định / turnaround / portrait**

![VR06 — Hai archetype cố định / turnaround / portrait](references/concept/06_character_identity.png)

**VR11 — Skill / dodge / telegraph / thiền**

![VR11 — Skill / dodge / telegraph / thiền](references/concept/11_combat_motion_vfx.png)


### Bổ sung visual detail
![VR13 — Animation key poses và 8-way facing](references/concept/13_animation_pose_study.png)

Tham chiếu review candidate; authority giữ nguyên.
