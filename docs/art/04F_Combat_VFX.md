# 04F — Readable early cultivation

Status: REVIEW CANDIDATE; proposed technical baseline.

## System objective and functional requirements
Basic slash white, sword wave jade, whirlwind short radial, spirit finger compact, sword control single flying sword, meditation subtle gathering particles. Boss telegraphs distinct from damage effects. No screen-filling effects at Qi Refining.

## Technical specification / data contract
GPUParticles2D/AnimatedSprite2D/Line2D; pooled visual proxies; logical hit shapes projected per 06; effects never own damage. Cancel on death/zone exit.

## Visual reference
![Original schematic](references/ref_vfx.png)
Reference is a schematic, not finished concept art or approved Golden Reference.

## Execution pipeline
Read 04 and 08; produce a small prototype, capture evidence, review with owner, then batch only approved assets.

## Acceptance criteria / Definition of Done
All eight directions, exact hit boundary, telegraph visibility, sword recall, no leaked nodes; stress test concurrent effects.

## Dependencies and out of scope
04, 10, 12G, 17, 19, 20 as applicable. No unapproved art style changes, no pixel substitution, no mass production before gate.


## Bổ sung hình tham chiếu triển khai — Review Candidate

Đích mỹ thuật VFX thấp tầng; 06/20 thẩm quyền hình học và timing.

Xem [Visual Reference Implementation Guide](21_VISUAL_REFERENCE_IMPLEMENTATION_GUIDE.md) để đọc từng khung, yêu cầu chức năng và quy tắc xử lý sai lệch ảnh. Ảnh không phải asset runtime, không thay đổi đặc tả, không là Golden Reference đã duyệt.

**VR11 — Skill / dodge / telegraph / thiền**

![VR11 — Skill / dodge / telegraph / thiền](references/concept/11_combat_motion_vfx.png)


### Bổ sung visual detail
![CB01 — Logical geometry và projected telegraph](references/technical/CB01_logical_combat_geometry.png)

Tham chiếu review candidate; authority giữ nguyên.
