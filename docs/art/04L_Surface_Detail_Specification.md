# 04L — Surface Detail Specification

Status: REVIEW CANDIDATE; technical baseline pending M1 validation.

## Objective
HD hand-painted 2.5D, warm key/cool fill, painterly shadows and spatial depth; preserve fixed isometric camera and existing gameplay scope.

## Visual reference
![Annotated technical study](references/ref_surface_detail.png)

Reference is an original procedural illustration, not production art or a Golden Reference. Read labels and compare properties, not copy pixels.

## Detail hierarchy
Macro: silhouette and large light/dark masses. Meso: planks, roof courses, masonry joints, fabric folds. Micro: grain, scratches, moss and brush marks. Preserve readable macro and meso at gameplay zoom; micro must not compete with actors or telegraphs.
## Material authoring
Wood grain follows plank axis; stone chips follow exposed edges; roof overlap follows gravity; fabric folds follow tension; bronze patina gathers in cavities; jade uses broad restrained highlights. Weathering is localized by exposure and use, not uniform noise. Use reusable decals with opacity and orientation variation; do not alter collision.
## Scale contract
Use approved M1 pixels-per-logical-tile reference; compare adjacent assets at identical camera zoom. No independent scaling to hide low resolution. Proposed test: same class surface density within 10% of benchmark, exceptions recorded for hero assets.
## Acceptance
Capture 100% gameplay screenshot and close crop. No featureless large surfaces, oversharpening, noisy detail, inconsistent grain or unreadable quest marker.

## Dependencies / Definition of Done
04A, 04D, 04E, 04I, 04J and 04K–P as applicable; M1 prototype authorized separately under 08. Owner approves reference, material manifest, screenshots and measured feasibility before mass production. No runtime implementation or benchmark claimed here.


## Bổ sung hình tham chiếu triển khai — Review Candidate

Thớ vải/gỗ, đá/ngói, meso detail và weathering. Không đo texel density từ ảnh.

Xem [Visual Reference Implementation Guide](21_VISUAL_REFERENCE_IMPLEMENTATION_GUIDE.md) để đọc từng khung, yêu cầu chức năng và quy tắc xử lý sai lệch ảnh. Ảnh không phải asset runtime, không thay đổi đặc tả, không là Golden Reference đã duyệt.

**VR06 — Hai archetype cố định / turnaround / portrait**

[VR06 — Hai archetype cố định / turnaround / portrait](references/concept/06_character_identity.png)

**VR08 — Thanh Khê: diện mạo district**

[VR08 — Thanh Khê: diện mạo district](references/concept/08_township_art.png)

**VR09 — Interior / modular materials**

[VR09 — Interior / modular materials](references/concept/09_interiors_modules.png)


### Các nội thất còn lại
![VR15 — Interior concept](references/concept/15_remaining_interiors.png)

Tham chiếu chất liệu/bố cục; 12E/04D/K–P là authority, không runtime asset.
