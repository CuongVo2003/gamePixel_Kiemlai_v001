# 04 — Art Direction Asset Specification

Vạn Đạo Tu Tiên | Chapter 01 Vertical Slice

**Status:** Review Candidate — chưa được chủ dự án sign-off. Các số liệu là baseline đề xuất.

## Visual target
HD hand-painted 2D, fixed 2:1 isometric, warm earth/jade palette, warm top-left key and cool ambient fill, readable silhouettes. Not pixel art. Ground footprint prototype 128×64; character height proposed 192 px at native scale; feet pivot bottom center. Camera zoom fixed after prototype. Transparent PNG, no baked shadow on actors; separate shadow.
## Asset manifest (planned counts)
| Asset | Count / coverage | Owner |
|---|---|---|
| Player base | 2 fixed character rigs | art owner TBD |
| Player animation | 8 directions × 8 actions × 2 archetypes = 128 directional slots (not total art workload) | animator TBD |
| NPC | Township manifest 12G + 1 chấp sự, idle/walk theo role | art owner TBD |
| Enemies | 3 archetypes × 4 directions × 5 clips = 60; boss 4×6=24 | animator TBD |
| Environment | 4 zone layouts; township kit theo 12G, hunting/peak kit riêng | environment TBD |
| Cinematic | 6 illustrations | illustrator TBD |
| UI | 10 item icons, 4 skill icons, 6 profile icons, 1 panel kit | UI artist TBD |
| VFX | basic hit, 4 skills, dodge, breakthrough, boss warning, loot = 9 | VFX TBD |
| Audio | 5 music loops, 4 ambience loops, 16 SFX | audio TBD |
Player clips idle, walk, attack, dodge, cast, hit, dead. Skeleton2D locomotion prototype; frame-by-frame attacks if quality demands. Enemy clips idle, move, attack, hit, dead; boss extra summon. Four-direction enemies use nearest facing, not player reduction. Fixed actors; no interchangeable appearance layers. Counts are estimates, not existing assets.
## Import pipeline
assets/{characters,enemies,environment,ui,vfx,audio,cinematic}; naming entity_action_direction_frame. Preserve source, license, author, revision, pivot in manifest. Filter linear for painted art; mipmaps test at camera scale; no atlas bleed. Animation events cosmetic; combat timing authoritative in ability data.
## Audio cue sheet
BGM menu, village, forest, wasteland/boss, peak; ambient stream, village, bamboo wind, wasteland wind. SFX UI confirm/back, D6, footsteps, sword swing, hit, dodge, cast, enemy growl, boss warning, loot, potion, quest complete, breakthrough, death, portal. Master/Music/SFX/Ambience buses, independent sliders, no clipping. Placeholder licensed assets until approved.
## Gate
Approve one player base with 8-way idle/walk/attack, one enemy, one environment sample and HUD mockup before bulk art. Check feet pivot, occlusion, scale, readability at 1080p. Asset owners not assigned.

## Township art gate
12G thay thế dự toán làng cũ, không cộng hai lần. Một street slice gồm nhà nghèo, nhà nghề, mái che, NPC, suối và UI ở camera thật phải được duyệt trước mass production. Không bake toàn bộ trấn thành ảnh phẳng.

## Owner decision update — 2026-12-25
Approved hybrid pipeline: AI-assisted creation, licensed asset packs, manual editing. Every asset records source, license, author/tool, modifications, reviewer and status. No external artist assumed hired. Owner roles in table remain unassigned until named. Validate both fixed actors across all required directions/actions.

## Customization production budget (revised)
Two fixed archetypes × 8 directions × 8 action slots (7 existing + sword_control cast) = 128 directional slots. No modular hair or palette variants. Baked fallback also 128 slots; actual frame count and reuse measured at M1. Two original HD 2D portrait masters, cropped for HUD and save cards; no gameplay sprite substitution.

## Asset staffing and feasibility gate
Assign named producers and reviewers before batch production. M1 validates both fixed rigs, portraits, sword-control cast and independent sword VFX; measure effort and licensing. No hair sockets or palette customization.

## Master art integration
Art Bible: [04A–J index](../art/VISUAL_REFERENCE_INDEX.md). Warm key/cool fill, value blocking, form/cast/contact shadows, atmospheric perspective and three-plane depth mandatory. 128 directional slots plus 2 meditation slots proposed.


## Advanced texture and material extension
Read docs/art/04K–04P and VISUAL_REFERENCE_INDEX.md. Six local annotated procedural studies accompany the six contracts. Diffuse-first, selective 2D normal/specular, terrain blending, shared material registry and measured optimization are required design review topics at M1. Numeric budgets are proposed; no runtime validation or Golden Reference approval. Existing freeze and authorization gates remain unchanged.


## Bổ sung hình tham chiếu triển khai — Review Candidate

Target art, actors, environment, materials và VFX; review trước sản xuất.

Xem [Visual Reference Implementation Guide](../art/21_VISUAL_REFERENCE_IMPLEMENTATION_GUIDE.md) để đọc từng khung, yêu cầu chức năng và quy tắc xử lý sai lệch ảnh. Ảnh không phải asset runtime, không thay đổi đặc tả, không là Golden Reference đã duyệt.

**VR01 — Gameplay benchmark / street slice**

![VR01 — Gameplay benchmark / street slice](../art/references/concept/01_gameplay_target.png)

**VR06 — Hai archetype cố định / turnaround / portrait**

![VR06 — Hai archetype cố định / turnaround / portrait](../art/references/concept/06_character_identity.png)

**VR08 — Thanh Khê: diện mạo district**

![VR08 — Thanh Khê: diện mạo district](../art/references/concept/08_township_art.png)

**VR09 — Interior / modular materials**

![VR09 — Interior / modular materials](../art/references/concept/09_interiors_modules.png)

**VR11 — Skill / dodge / telegraph / thiền**

![VR11 — Skill / dodge / telegraph / thiền](../art/references/concept/11_combat_motion_vfx.png)
