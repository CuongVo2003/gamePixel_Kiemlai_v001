# 04E — Painterly shadow and depth

Status: REVIEW CANDIDATE; proposed technical baseline.

## System objective and functional requirements
Warm top-left key, cool ambient fill. Sketch value masses, form shadow, cast shadow, contact shadow, painted AO; soft edges except contact. Background reduced contrast/saturation, midground crisp, foreground framing. No baked actor cast shadow; avoid double-darkening baked environment.

## Technical specification / data contract
CanvasModulate and limited PointLight2D where needed; separate actor shadow Sprite2D, projected offset consistent with key. Use occluders selectively; benchmark renderer before enabling dynamic shadows.

## Visual reference
![Original schematic](references/ref_light.png)
Reference is a schematic, not finished concept art or approved Golden Reference.

## Execution pipeline
Read 04 and 08; produce a small prototype, capture evidence, review with owner, then batch only approved assets.

## Acceptance criteria / Definition of Done
Compare light-only and final screenshots; consistent shadow direction, grounded feet, no crushed blacks or obscured telegraphs; 60 FPS target on reference PC.

## Dependencies and out of scope
04, 10, 12G, 17, 19, 20 as applicable. No unapproved art style changes, no pixel substitution, no mass production before gate.


## Bổ sung hình tham chiếu triển khai — Review Candidate

Warm key/cool fill, bóng tiếp xúc, value hierarchy. Sơ đồ ref_light vẫn là minh họa kỹ thuật.

Xem [Visual Reference Implementation Guide](21_VISUAL_REFERENCE_IMPLEMENTATION_GUIDE.md) để đọc từng khung, yêu cầu chức năng và quy tắc xử lý sai lệch ảnh. Ảnh không phải asset runtime, không thay đổi đặc tả, không là Golden Reference đã duyệt.

**VR01 — Gameplay benchmark / street slice**

![VR01 — Gameplay benchmark / street slice](references/concept/01_gameplay_target.png)

**VR08 — Thanh Khê: diện mạo district**

![VR08 — Thanh Khê: diện mạo district](references/concept/08_township_art.png)

**VR10 — Trúc Lâm / Bãi Hoang / boss / Thanh Vân Phong**

![VR10 — Trúc Lâm / Bãi Hoang / boss / Thanh Vân Phong](references/concept/10_biomes_boss_peak.png)
