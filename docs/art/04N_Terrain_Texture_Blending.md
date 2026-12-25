# 04N — Terrain Texture Blending

Status: REVIEW CANDIDATE; technical baseline pending M1 validation.

## Objective
HD hand-painted 2.5D, warm key/cool fill, painterly shadows and spatial depth; preserve fixed isometric camera and existing gameplay scope.

## Visual reference
![Annotated technical study](references/ref_terrain_blending.png)

Reference is an original procedural illustration, not production art or a Golden Reference. Read labels and compare properties, not copy pixels.

## Layer contract
TileMapLayer base terrain and collision/navigation remain authoritative. Transition overlay uses authored edge/corner tiles or mask-based CanvasItem shader on decorative geometry. `TerrainVisualDefinition`: terrain_id, base_variants, transition_pairs, mask_texture, decal_set, seed. Deterministic variation from zone seed and logical cell; no random changes on load.
## Blend implementation
Blend A/B using mask weight 0..1; irregular edge shape, consistent scale and value. For atlas sampling constrain UVs to region with padding; avoid sampling adjacent tile. Use explicit edge/corner transitions for low-cost fallback. Decals for moss, pebbles and footprints independent of walkability. Never rotate directional baked shadows indiscriminately.
## Acceptance
Test all adjacency directions, corners, chunk borders, save/reload and camera motion. No visible grid seam, atlas bleed, collision mismatch or repetitive 2x2 pattern. Compare screenshot with hard seam reference.

## Dependencies / Definition of Done
04A, 04D, 04E, 04I, 04J and 04K–P as applicable; M1 prototype authorized separately under 08. Owner approves reference, material manifest, screenshots and measured feasibility before mass production. No runtime implementation or benchmark claimed here.


## Bổ sung hình tham chiếu triển khai — Review Candidate

Mép suối/đất/cỏ, chuyển vật liệu mềm; blend logic và atlas test ở 04N.

Xem [Visual Reference Implementation Guide](21_VISUAL_REFERENCE_IMPLEMENTATION_GUIDE.md) để đọc từng khung, yêu cầu chức năng và quy tắc xử lý sai lệch ảnh. Ảnh không phải asset runtime, không thay đổi đặc tả, không là Golden Reference đã duyệt.

**VR08 — Thanh Khê: diện mạo district**

[VR08 — Thanh Khê: diện mạo district](references/concept/08_township_art.png)

**VR10 — Trúc Lâm / Bãi Hoang / boss / Thanh Vân Phong**

[VR10 — Trúc Lâm / Bãi Hoang / boss / Thanh Vân Phong](references/concept/10_biomes_boss_peak.png)
