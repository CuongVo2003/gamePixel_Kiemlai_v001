# 12H Level Technical Specification

**Status: Review Candidate.** Vạn Đạo Tu Tiên — Chapter 01.

## Scene and activation
ThanhKheVillage/Environment/Ground,Water,Road; WorldObjects (y_sort_enabled)/Buildings,Props,NPCs,Player; Collision; NavigationRegion2D; SpawnPoints; Interactables; NarrativeTriggers; ZoneExits; AmbientVFX; SpatialAudio. Sort by feet; split tall foreground, fade occluding roofs with tween 0.2s, restore on exit. Collision footprint independent of art.
Chunk index floor(u/32),floor(v/32), 5×5. Active radius Chebyshev 1 (max 9); player chunk and neighbors active. Keep collision/navigation stable across boundaries; initially load static geometry once and disable distant NPC processing/audio/VFX. Do not unload quest state. Hysteresis 2 cells or 0.5s before deactivation; interacting NPC pinned until dialogue ends. Streaming only after profiling and approved CR. Stable instance IDs; no spawn duplicates. Navigation paths must not cross blocked geometry; NPC routine local to district.
## Data contract
DistrictDefinition(id,bounds,display_name); POIDefinition(id,district_id,anchor,tier,interaction_id); ChunkDefinition(id,bounds,scene_ref); InteriorDefinition(id,entry_anchor,return_anchor,scene_ref); DiscoveryDefinition(id,trigger,text). Validate unique IDs, bounds, links, spawn walkability. GameSession owns quest/discovery; Zone owns transient NPC routines. Portal transition per 03. No direct HUD mutation.
## Performance
Target 60 FPS 1080p on approved PC; record median/p95 frame time, peak memory, active NPC count and transition spikes; compare static activation vs baseline. No claim of measured performance. Acceptance: no boundary hitch that interrupts input, no collision gaps, no duplicate IDs, all required interactions accessible.

## Owner decision update — 2026-12-25
Benchmark reference PC i5-10400F / RX 5600 XT / 16 GB at 1080p, target 60 FPS. Streaming remains conditional on measured performance.


## Bổ sung hình tham chiếu triển khai — Review Candidate

Sơ đồ logical và target street; streaming/nav/occlusion theo spec.

Xem [Visual Reference Implementation Guide](../art/21_VISUAL_REFERENCE_IMPLEMENTATION_GUIDE.md) để đọc từng khung, yêu cầu chức năng và quy tắc xử lý sai lệch ảnh. Ảnh không phải asset runtime, không thay đổi đặc tả, không là Golden Reference đã duyệt.

**TK01 — Thanh Khê logical layout**

[TK01 — Thanh Khê logical layout](../art/references/technical/TK01_logical_layout.png)

**VR01 — Gameplay benchmark / street slice**

[VR01 — Gameplay benchmark / street slice](../art/references/concept/01_gameplay_target.png)

**VR09 — Interior / modular materials**

[VR09 — Interior / modular materials](../art/references/concept/09_interiors_modules.png)
