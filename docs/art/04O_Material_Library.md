# 04O — Material Library

Status: REVIEW CANDIDATE; technical baseline pending M1 validation.

## Objective
HD hand-painted 2.5D, warm key/cool fill, painterly shadows and spatial depth; preserve fixed isometric camera and existing gameplay scope.

## Visual reference
![Annotated technical study](references/ref_material_library.png)

Reference is an original procedural illustration, not production art or a Golden Reference. Read labels and compare properties, not copy pixels.

## Shared material registry
IDs: mat_ancient_wood, mat_weathered_stone, mat_ceramic_roof, mat_spirit_jade, mat_silk, mat_ancient_bronze, mat_grass, mat_earth, mat_water. Each record references 04K MaterialDefinition, approved palette, detail scale, allowed zones, author/license and approval state. No duplicate IDs; missing optional maps use fallback, missing diffuse blocks asset acceptance.
## Art rules
Wood: warm ochre, directional grain, low sheen. Stone: muted gray-green, chips and cavities. Roof: cool slate, layered edges. Jade: green, broad highlights and optional restrained emissive for spiritual variants. Silk: soft directional sheen and folds. Bronze: warm metal, oxidation in recesses. Grass/earth: irregular boundaries and sparse detail. Water: subdued reflections and animated ripples.
## Acceptance
Build a material contact sheet under same lighting; owner approves before batch. Registry is source of truth; variants inherit material identity and may not silently change palette or scale.

## Dependencies / Definition of Done
04A, 04D, 04E, 04I, 04J and 04K–P as applicable; M1 prototype authorized separately under 08. Owner approves reference, material manifest, screenshots and measured feasibility before mass production. No runtime implementation or benchmark claimed here.


## Bổ sung hình tham chiếu triển khai — Review Candidate

Mẫu vật liệu cổ trang; giữ shared registry và fallback.

Xem [Visual Reference Implementation Guide](21_VISUAL_REFERENCE_IMPLEMENTATION_GUIDE.md) để đọc từng khung, yêu cầu chức năng và quy tắc xử lý sai lệch ảnh. Ảnh không phải asset runtime, không thay đổi đặc tả, không là Golden Reference đã duyệt.

**VR08 — Thanh Khê: diện mạo district**

[VR08 — Thanh Khê: diện mạo district](references/concept/08_township_art.png)

**VR09 — Interior / modular materials**

[VR09 — Interior / modular materials](references/concept/09_interiors_modules.png)

**VR10 — Trúc Lâm / Bãi Hoang / boss / Thanh Vân Phong**

[VR10 — Trúc Lâm / Bãi Hoang / boss / Thanh Vân Phong](references/concept/10_biomes_boss_peak.png)


### Các nội thất còn lại
![VR15 — Interior concept](references/concept/15_remaining_interiors.png)

Tham chiếu chất liệu/bố cục; 12E/04D/K–P là authority, không runtime asset.
