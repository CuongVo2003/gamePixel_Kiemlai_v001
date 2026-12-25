# 12G Level Art Asset Manifest

**Status: Review Candidate.** Vạn Đạo Tu Tiên — Chapter 01.

## Township production budget
| Category | Count | Owner role |
|---|---:|---|
|Residential bases|12|environment artist|
|Building variants|18|environment artist|
|Unique landmark modules|15|environment artist|
|Interior scenes|8|level artist|
|Props|60|environment artist|
|Vegetation variants|20|environment artist|
|Terrain materials|12|environment artist|
|Wall/fence modules|16|environment artist|
|Bridge variants|3|environment artist|
|NPC base rigs|6|animator|
|NPC appearance variants|40|character artist|
|Portraits|20|illustrator|
|Ambient VFX|12|VFX artist|
|Audio cues|25|audio designer|
Total 267 category entries (not frames). 90 building instances assembled from kit; 48 NPC reuse rigs/variants. Roles unassigned; solo developer approves reuse/licensing. Portraits optional for ambient lines; 4 quest portraits priority. 8 interiors replace earlier 10 estimate.
## Audio list (25)
BGM village, shrine; ambience creek, birds, bamboo, market, farm, shrine, interior, wind; SFX forge, pottery, saw, chicken, dog, footsteps dirt, stone, wood, door, watermill, bell, system awaken, discovery, rest, gate. Shared cues with 04 counted once in actual manifest. Spatial AudioStreamPlayer2D for local sources; BGM nonspatial; cap simultaneous ambient sources after profiling.
## VFX list (12)
Smoke, steam, water flow, waterwheel, leaves, dust, birds, insects, forge sparks, incense, shrine motes, discovery glow. No baked actor shadow. Naming district_asset_variant, feet pivot, source/license/revision, import settings per 04.
## Gate
Approve one street slice before batch; maintain CSV/Resource manifest fields id,path,category,owner,status,license,revision,pivot. No placeholder art on main path at release.

## Owner decision update — 2026-12-25
Hybrid sourcing approved; all categories require assigned accountable owner and license/provenance review. Role labels are not staffing commitments. Reuse licensed modules and manually correct visual consistency.

## Staffing register (unassigned)
Character/NPC rig and variants: TBD; environment kit and 90-instance assembly: TBD; interiors: TBD; portraits: TBD; audio/VFX: TBD; integration: Codex only after authorization; owner approval: project owner. No named producer is confirmed. Estimate hours from one approved street slice and one NPC sample; separate unique asset production from instance placement. No batch order until staffing and budget are approved.


## Bổ sung hình tham chiếu triển khai — Review Candidate

Visual kit thay vì 90 unique model; ảnh không phải asset đã duyệt.

Xem [Visual Reference Implementation Guide](../art/21_VISUAL_REFERENCE_IMPLEMENTATION_GUIDE.md) để đọc từng khung, yêu cầu chức năng và quy tắc xử lý sai lệch ảnh. Ảnh không phải asset runtime, không thay đổi đặc tả, không là Golden Reference đã duyệt.

**VR08 — Thanh Khê: diện mạo district**

![VR08 — Thanh Khê: diện mạo district](../art/references/concept/08_township_art.png)

**VR09 — Interior / modular materials**

![VR09 — Interior / modular materials](../art/references/concept/09_interiors_modules.png)

**VR07 — NPC quan trọng / enemy silhouettes**

![VR07 — NPC quan trọng / enemy silhouettes](../art/references/concept/07_npc_enemies.png)


### VR15 — Quán trà, học đường, xưởng gốm, cổ miếu
![VR15 — Interior concept](../art/references/concept/15_remaining_interiors.png)

VR09 + VR15 bao phủ 8 nội thất. Scope/function/anchor theo 12E/12F.
