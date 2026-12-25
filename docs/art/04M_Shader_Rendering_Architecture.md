# 04M — Shader Rendering Architecture

Status: REVIEW CANDIDATE; technical baseline pending M1 validation.

## Objective
HD hand-painted 2.5D, warm key/cool fill, painterly shadows and spatial depth; preserve fixed isometric camera and existing gameplay scope.

## Visual reference
![Annotated technical study](references/ref_shader_response.png)

Reference is an original procedural illustration, not production art or a Golden Reference. Read labels and compare properties, not copy pixels.

## Runtime architecture
Default tier: painted diffuse Sprite2D/TileMapLayer. Selective tier: CanvasTexture diffuse_texture, normal_texture, specular_texture; PointLight2D or DirectionalLight2D with light masks. Hero tier: ShaderMaterial canvas_item for water, emissive masks or special surfaces. No 3D PBR requirement. CanvasTexture specular_shininess and specular_color are tuned per material; roughness/metalness are not automatic 2D PBR inputs.
## Ownership
MaterialDefinition is immutable shared data; zone visual controller owns lighting; per-instance shader parameters only where needed. Combat logic never reads shader state. Shader TIME for cosmetic motion only. Preserve alpha and existing modulation; test light-only and diffuse-only paths. Emissive is custom shader or separate additive overlay, not a CanvasTexture channel.
## Fallback
Disable dynamic normal/specular, extra lights and expensive surface animation independently; preserve painted base and gameplay cues. Do not double multiply baked AO. Water uses bounded UV distortion and flow mask; no screen texture dependency by default.
## Acceptance
Compile on installed Godot 4.8 renderer, inspect shader errors, compare same camera with features toggled; no inverted normal, flicker, broken alpha or altered hit readability.

## Dependencies / Definition of Done
04A, 04D, 04E, 04I, 04J and 04K–P as applicable; M1 prototype authorized separately under 08. Owner approves reference, material manifest, screenshots and measured feasibility before mass production. No runtime implementation or benchmark claimed here.


## Bổ sung hình tham chiếu triển khai — Review Candidate

Target màu/ánh sáng, response theo MaterialDefinition; không suy ra shader từ hình.

Xem [Visual Reference Implementation Guide](21_VISUAL_REFERENCE_IMPLEMENTATION_GUIDE.md) để đọc từng khung, yêu cầu chức năng và quy tắc xử lý sai lệch ảnh. Ảnh không phải asset runtime, không thay đổi đặc tả, không là Golden Reference đã duyệt.

**VR01 — Gameplay benchmark / street slice**

[VR01 — Gameplay benchmark / street slice](references/concept/01_gameplay_target.png)

**VR09 — Interior / modular materials**

[VR09 — Interior / modular materials](references/concept/09_interiors_modules.png)

**VR10 — Trúc Lâm / Bãi Hoang / boss / Thanh Vân Phong**

[VR10 — Trúc Lâm / Bãi Hoang / boss / Thanh Vân Phong](references/concept/10_biomes_boss_peak.png)
