# 04D — Modular environment

Status: REVIEW CANDIDATE; proposed technical baseline.

## System objective and functional requirements
Township 90 building instances, 48 NPC, 31 POI; use 12G manifest, not 90 unique models. Four biomes with unique landmark silhouettes. Ground, walls, roof, props, vegetation and decals separate; foreground framing never hides objectives.

## Technical specification / data contract
TileMapLayer for ground; Node2D Y-sort by feet; roof occlusion trigger with fade; collision and navigation independent of decorative sprites. Parallax2D only distant noninteractive scenery.

## Visual reference
![Original schematic](references/ref_env_depth.png)
Reference is a schematic, not finished concept art or approved Golden Reference.

## Execution pipeline
Read 04 and 08; produce a small prototype, capture evidence, review with owner, then batch only approved assets.

## Acceptance criteria / Definition of Done
Street slice with stream, bridge, house, roof, NPC; verify path readability and no repetitive adjacent facade patterns; no blocked critical route.

## Dependencies and out of scope
04, 10, 12G, 17, 19, 20 as applicable. No unapproved art style changes, no pixel substitution, no mass production before gate.


## Bổ sung hình tham chiếu triển khai — Review Candidate

Kiến trúc, modular section, địa hình; không bake một nền phẳng.

Xem [Visual Reference Implementation Guide](21_VISUAL_REFERENCE_IMPLEMENTATION_GUIDE.md) để đọc từng khung, yêu cầu chức năng và quy tắc xử lý sai lệch ảnh. Ảnh không phải asset runtime, không thay đổi đặc tả, không là Golden Reference đã duyệt.

**VR01 — Gameplay benchmark / street slice**

![VR01 — Gameplay benchmark / street slice](references/concept/01_gameplay_target.png)

**VR08 — Thanh Khê: diện mạo district**

![VR08 — Thanh Khê: diện mạo district](references/concept/08_township_art.png)

**VR09 — Interior / modular materials**

![VR09 — Interior / modular materials](references/concept/09_interiors_modules.png)


### Các nội thất còn lại
![VR15 — Interior concept](references/concept/15_remaining_interiors.png)

Tham chiếu chất liệu/bố cục; 12E/04D/K–P là authority, không runtime asset.
