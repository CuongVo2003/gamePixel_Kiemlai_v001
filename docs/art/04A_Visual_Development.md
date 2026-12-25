# 04A — Visual identity

Status: REVIEW CANDIDATE; proposed technical baseline.

## System objective and functional requirements
HD stylized hand-painted, fixed 2:1, warm key light and cool ambient fill. Value blocking before detail; use three value groups and edge hierarchy. Preserve local colors; avoid global orange wash.

## Technical specification / data contract
ColorScript Resource: zone_id, key_color, ambient_color, fog_color, contrast_profile. Palette board is proposed, not a LUT.

## Visual reference
![Original schematic](references/ref_palette.png)
Reference is a schematic, not finished concept art or approved Golden Reference.

## Execution pipeline
Read 04 and 08; produce a small prototype, capture evidence, review with owner, then batch only approved assets.

## Acceptance criteria / Definition of Done
Review four biome swatches at 1080p; silhouettes readable in grayscale; compare screenshots under identical exposure.

## Dependencies and out of scope
04, 10, 12G, 17, 19, 20 as applicable. No unapproved art style changes, no pixel substitution, no mass production before gate.


## Bổ sung hình tham chiếu triển khai — Review Candidate

Màu, phối cảnh, bố cục, độ sâu và thống nhất palette; dùng 04A/04G làm token chuẩn.

Xem [Visual Reference Implementation Guide](21_VISUAL_REFERENCE_IMPLEMENTATION_GUIDE.md) để đọc từng khung, yêu cầu chức năng và quy tắc xử lý sai lệch ảnh. Ảnh không phải asset runtime, không thay đổi đặc tả, không là Golden Reference đã duyệt.

**VR01 — Gameplay benchmark / street slice**

![VR01 — Gameplay benchmark / street slice](references/concept/01_gameplay_target.png)

**VR08 — Thanh Khê: diện mạo district**

![VR08 — Thanh Khê: diện mạo district](references/concept/08_township_art.png)

**VR10 — Trúc Lâm / Bãi Hoang / boss / Thanh Vân Phong**

![VR10 — Trúc Lâm / Bãi Hoang / boss / Thanh Vân Phong](references/concept/10_biomes_boss_peak.png)
