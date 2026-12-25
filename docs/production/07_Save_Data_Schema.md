# 07 — Save Data Schema

Vạn Đạo Tu Tiên | Chapter 01 Vertical Slice

**Status:** Review Candidate — chưa được chủ dự án sign-off. Các số liệu là baseline đề xuất.

## Persistence
Three independent slots, each with autosave and backup. JSON schema_version=1. Save after character commit, zone entry, quest claim, breakthrough, boss kill and chapter completion; manual save only at safe checkpoints. No saving mid-combat. Save snapshot includes current zone and checkpoint ID, not arbitrary combat coordinates.
```json
{"schema_version":1,"character":{"name":"Player","archetype_id":"char_male","d6":1,"hp":120,"qi":50,"stamina":100},"progression":{"realm_id":"realm.mortal","cultivation":0,"skills":[],"manuals":[]},"inventory":{"gold":0,"stacks":[],"equipment":{"weapon":null,"armor":"cloth","accessory":null}},"quests":{},"flags":{},"location":{"zone_id":"z_thanh_khe","checkpoint_id":"cp_stream"},"chapter_complete":false}
```
Quest record state, objective counters, unique inspected IDs, claimed boolean. Persist boss defeated and mandatory reward flags; ordinary enemies transient. Save D6 result, not reroll seed. Derived stats recomputed. Validate types, ranges, known IDs, quest dependencies, version. Atomic temp write + flush + backup + rename; fallback backup on corruption; unsupported future version rejected. No silent new game overwrite; confirm replacement.
## Death policy
No item/XP/quest loss. Respawn at current zone checkpoint full HP/Qi/stamina, clear target and combat cooldowns; ordinary enemies reset; undefeated boss full HP and summons cleared. Defeated boss remains defeated. Save respawn snapshot after reset. Quest progress retained, no duplicate one-time rewards.
## Tests
Roundtrip all profiles, corrupted JSON, backup fallback, unknown ID, duplicate claim, save during transition, reload after boss, completed chapter. Report actual test logs.

## Township persistence
flags.discovery.<id> boolean; flags.home_unlocked; flags.reported_boss. Chỉ lưu discovery lần đầu, không lưu ambient NPC position hoặc chunk activation. Checkpoint hợp lệ theo registry duy nhất bên dưới; vào interior không đổi checkpoint, load trở về checkpoint ngoài trời. Portal return anchor là transient. Discovery không cấp tu vi/item. Save khi discovery mới ở safe zone; failure hiển thị retry.

## Attribute persistence
D6 is the sole persisted authority for primary attributes; reconstruct STR/CON/AGI/INT/SPR from 05. No extra save fields or migration needed for this draft. Reject invalid D6. Never double-apply profile bonuses.

## Owner decision update — 2026-12-25
Persist archetype_id only; derive portrait and rig from catalog. Two valid archetypes; no silent substitution.

## Canonical checkpoint registry (logical coordinates)
| ID | Zone | (u,v) | Activation |
|---|---|---|---|
| cp_stream | z_thanh_khe | (34,130) | initial character commit |
| cp_village | z_thanh_khe | (80,88) | village hub reached; return from hunting |
| cp_forest | z_truc_lam | (3,20) | forest entry |
| cp_waste | z_bai_hoang | (3,25) | wasteland entry |
| cp_peak | z_thanh_van | (15,26) | peak entry after gate |
Single data/checkpoints registry referenced by ZoneDefinition, SaveManager, SceneRouter and respawn. Validate zone/checkpoint pair and unlock conditions; invalid save uses validated backup or explicit error, never arbitrary spawn. Portal arrival anchor may differ from checkpoint; save stores checkpoint only. Interior preserves outdoor checkpoint. Safe meditation (33,25) is not a checkpoint. On village return use cp_village once unlocked; initial stream remains valid for early story. Test all five pairs, wrong zone, locked peak, death/reload and interior return.

Slot isolation, metadata, draft and backup contract: see 20. Persist stamina and gold; validate nonnegative integer gold and resource bounds. No migration from historical draft schema required for new repository.


## Bổ sung hình tham chiếu triển khai — Review Candidate

Ba save cards minh họa bố cục; 07/20 định nghĩa slot metadata, paths và trạng thái recovery.

Xem [Visual Reference Implementation Guide](../art/21_VISUAL_REFERENCE_IMPLEMENTATION_GUIDE.md) để đọc từng khung, yêu cầu chức năng và quy tắc xử lý sai lệch ảnh. Ảnh không phải asset runtime, không thay đổi đặc tả, không là Golden Reference đã duyệt.

**VR02 — Title / Continue / Create / D6**

[VR02 — Title / Continue / Create / D6](../art/references/concept/02_entry_flow.png)


### Bổ sung visual detail
![VR14 — SaveSlot states, death, retry và chapter complete](../art/references/concept/14_ui_terminal_states.png)

Chỉ design reference; state, data, timing và gate theo contract gốc.
