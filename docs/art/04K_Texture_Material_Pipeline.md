# 04K — Texture Material Pipeline

Status: REVIEW CANDIDATE; technical baseline pending M1 validation.

## Objective
HD hand-painted 2.5D, warm key/cool fill, painterly shadows and spatial depth; preserve fixed isometric camera and existing gameplay scope.

## Visual reference
![Annotated technical study](references/ref_texture_channels.png)

Reference is an original procedural illustration, not production art or a Golden Reference. Read labels and compare properties, not copy pixels.

## Asset contract
`MaterialDefinition` Resource: material_id: StringName, diffuse: Texture2D, normal: Texture2D (optional), specular: Texture2D (optional), emissive_mask: Texture2D (optional), render_tier: enum, source_hash, pixels_per_tile, atlas_group. Diffuse required; optional maps share dimensions, UV region, pivot and alpha silhouette. Normal and masks are data, not color grading targets. Keep editable masters separate from runtime exports.
## Production sequence
1. Approve silhouette and value blocking at fixed 1080p camera.
2. Paint diffuse with material-specific grain, form shadow and restrained baked AO; keep key light upper-left and cool fill.
3. Author normal orientation from surface form, not blindly from diffuse brightness. Validate raised/recessed features with moving light.
4. Author specular/emissive masks only where response is visible; use a neutral normal fallback when absent.
5. Export lossless PNG, import, inspect alpha edges, atlas borders and gameplay-scale screenshot. Register provenance and license in 04I manifest.
## Acceptance
Same silhouette and UV across maps; no reversed normal, double shadow, halo or visible seam. Diffuse-only fallback retains art identity. Reference board is a procedural channel study, not physically calibrated maps.

## Dependencies / Definition of Done
04A, 04D, 04E, 04I, 04J and 04K–P as applicable; M1 prototype authorized separately under 08. Owner approves reference, material manifest, screenshots and measured feasibility before mass production. No runtime implementation or benchmark claimed here.


## Bổ sung hình tham chiếu triển khai — Review Candidate

Chất liệu diffuse và diện mạo; ref_texture_channels mới minh họa kênh dữ liệu kỹ thuật, ảnh concept không phải map normal/specular.

Xem [Visual Reference Implementation Guide](21_VISUAL_REFERENCE_IMPLEMENTATION_GUIDE.md) để đọc từng khung, yêu cầu chức năng và quy tắc xử lý sai lệch ảnh. Ảnh không phải asset runtime, không thay đổi đặc tả, không là Golden Reference đã duyệt.

**VR01 — Gameplay benchmark / street slice**

[VR01 — Gameplay benchmark / street slice](references/concept/01_gameplay_target.png)

**VR09 — Interior / modular materials**

[VR09 — Interior / modular materials](references/concept/09_interiors_modules.png)
