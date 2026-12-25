# 03 — Technical Design

Vạn Đạo Tu Tiên | Chapter 01 Vertical Slice

**Status:** Review Candidate — chưa được chủ dự án sign-off. Các số liệu là baseline đề xuất.

## Architecture
Godot 4.8 GDScript typed, GameRoot owns GameSession (RefCounted); session owns CharacterRuntime, InventoryRuntime, QuestRuntime, ProgressionRuntime. SceneRouter và SaveManager là service; EventBus chỉ phát domain events, không lưu state. Zone scene owns transient enemies, pickups, collision. UI reads snapshots, sends commands. Không dùng NodePath xuyên zone để lấy player.
## Contracts
Resource definitions immutable: CharacterProfile, ItemDefinition, AbilityDefinition, EnemyDefinition, QuestDefinition, ZoneDefinition, DialogueDefinition. Stable snake_case IDs; validate references at boot. Runtime IDs distinct from definition IDs. Signals hp_changed, inventory_changed, quest_changed, realm_changed, zone_changed. Commands return result code OK/INVALID/BLOCKED/FULL; no partial mutation.
## Scene tree
GameRoot/WorldContainer/Zone/Actors (y_sort_enabled)/Player; Zone/Geometry, SpawnPoints, Interactables, Portals; GameRoot/CanvasLayer/HUD, ModalStack, Fade. Camera2D on player; fixed zoom. Player CharacterBody2D; Hurtbox/Hitbox Area2D, layers defined in 09.
## Transaction order
Validate → stage state changes → commit → emit events → save checkpoint if required. Quest reward and claim flag atomic. Save failure visible; no silent rollback of unrelated state. Scene transition locks input, validates target spawn, fades, swaps zone, restores player, commits checkpoint, unlocks. On load error keep prior session or return menu.
## Tests
Definition validation, state ownership, duplicate event, scene roundtrip, missing ID. No circular dependency; no gameplay logic in HUD.

## Township runtime extension
ZoneDefinition có district bounds, chunk descriptors, spawn registry, interior portal pairs. 12H quy định activation; chunk không sở hữu persistent state. Discovery flags thuộc GameSession. Không bắt buộc async streaming nếu profiling chưa chứng minh cần thiết. Interior là subscene của cùng zone logic; checkpoint ngoài trời giữ nguyên.

## ID namespaces
Dialogue node IDs dlg_*; district IDs dist_01..dist_12. Validate uniqueness within registry and typed references across registries. Primary attributes are immutable profile data; CharacterRuntime exposes derived snapshot per 05.

## Owner decision update — 2026-12-25
New repository; Godot 4.8 approved; verify executable and templates in M0. Reference hardware per 08; renderer selection requires benchmark, not presumed approved.

Combat geometry authority: 06; checkpoint registry authority: 07. Physics uses projected world coordinates; gameplay distances use logical coordinates.


## Bổ sung hình tham chiếu triển khai — Review Candidate

Sơ đồ để đọc anchor, projection/coordinates và separation UI, không thay runtime architecture.

Xem [Visual Reference Implementation Guide](../art/21_VISUAL_REFERENCE_IMPLEMENTATION_GUIDE.md) để đọc từng khung, yêu cầu chức năng và quy tắc xử lý sai lệch ảnh. Ảnh không phải asset runtime, không thay đổi đặc tả, không là Golden Reference đã duyệt.

**UI01 — HUD 1920×1080 anchor contract**

[UI01 — HUD 1920×1080 anchor contract](../art/references/technical/UI01_hud_anchor_contract.png)

**TK01 — Thanh Khê logical layout**

[TK01 — Thanh Khê logical layout](../art/references/technical/TK01_logical_layout.png)

**TK02 — Trúc Lâm / Bãi Hoang / peak logical anchors**

[TK02 — Trúc Lâm / Bãi Hoang / peak logical anchors](../art/references/technical/TK02_hunting_peak_layout.png)
