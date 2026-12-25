# 20 — Extended Gameplay Contracts
Status: Owner scope approved; numerical baselines proposed. Normative extension to 03–19 after sign-off. Godot 4.8 / GDScript typed interfaces. No implementation evidence.

## CharacterArchetypeDefinition (M1/M3)
Resource fields: archetype_id: StringName, display_name: String, actor_scene: PackedScene, portrait: Texture2D, animation_library: AnimationLibrary. IDs char_male, char_female. Exactly two immutable visual archetypes, identical combat rules and D6 probabilities. Portrait masters HD hand-painted 2D RGBA, proposed 1024×1536, safe crop for square HUD and 2:3 save card; no pixel sprite or live viewport preview in Continue. UI resolves texture via catalog; save stores ID, not image bytes. Validate missing texture at build time. 128 directional action slots budget; reuse cast if art director approves, no hair layers. M1 test both rigs and portrait identity consistency.

## SaveSlotRepository (M2/M3)
SlotId integer 1..3. Paths user://saves/slot_01/save.json, save.bak, save.tmp, draft.json (repeat 02/03). Slot metadata in validated save envelope: slot_id, saved_at_utc, playtime_seconds, character name/archetype, realm_id, zone_id, chapter_complete. Derive preview from validated snapshot; do not instantiate GameSession to list slots. SaveSlotCard states EMPTY, VALID, RECOVERABLE, CORRUPT, UNSUPPORTED. Continue opens three cards; valid card displays portrait, name, realm, location, playtime and timestamp. Empty card offers New Game; corrupt card offers explicit backup recovery or delete confirmation, never silent overwrite. New Game chooses slot before D6; draft isolated per slot, existing committed save remains until successful replacement. Confirm overwrite and delete separately. Atomic write per 07; no cross-slot backup fallback. Active slot immutable during session; autosave only active slot. Return to title disposes session. Tests: independent D6, inventory, gold, checkpoint and portrait across three slots; failed replacement preserves old save; corrupted slot does not affect others.

## MinimapController (M5/M6)
CanvasLayer Control, fixed north orientation, upper-right 220×220 reference px; toggle via settings or M. ZoneMapDefinition: zone_id, logical_bounds: Rect2, map_texture: Texture2D, markers array of logical positions and visibility predicates. Normalize logical coordinates into map rect with uniform scale and letterbox; use same transform for texture and markers; no viewport-space actor coordinates. Player arrow uses logical facing; markers for unlocked exits, active quest destinations, discovered POI and merchants. No undiscovered secrets, enemy radar, fog simulation or fast travel. Update position at 10 Hz, rebuild markers on quest/discovery/zone signals; clear stale markers on transition. Test corners, non-square bounds, hidden POI, interiors, resize and toggle; quest tracker below map.

## MerchantService (M5)
InventoryRuntime owns gold: int >=0. MerchantDefinition: merchant_id, npc_id, offers [{item_id,buy_price,sell_price}]. Existing forge and pharmacy only; unlimited fixed stock, no dynamic economy. Proposed prices: hp_pill 12/4, qi_pill 10/3, wood_sword 20/6, iron_sword 45/15, cloth 15/5; fang sell 3, hide sell 5. Quest rewards unchanged; proposed mq_01 +20 gold, mq_02 +20, mq_03 +30, mq_04 +30; no mandatory purchase. Gold granted atomically with quest claim once. Buy validates merchant proximity, safe state, quantity, stock, gold, capacity; sell validates owned unequipped nonquest item and allowed offer; commit wallet and inventory together or neither. No boss_core, quest pouch, equipped gear or active quest delivery materials sold (reserve required quantity). Save after successful trade at safe zone; write failure exposes retry, no duplicate transaction. UI modal pauses world, shows item stats, prices, wallet, quantity, confirm and errors. Tests insufficient funds, full bag, invalid quantity, duplicate click, save/load and protected items.

## StaminaRuntime / Sword Control (M2/M4/M5)
CharacterRuntime owns stamina/max_stamina; max 100, regen 10/s after 1.5s since last spend while alive and gameplay unpaused; clamp. Dodge costs 20; basic and existing skills cost zero stamina. Death/breakthrough refill. Persist current stamina; cooldowns transient per 07. AbilityDefinition fields ability_id, qi_cost, stamina_cost, cooldown_seconds, startup_seconds, active_seconds, recovery_seconds, range_tiles, damage_multiplier, unlock_realm, execution_type. sword_control (Ngự Kiếm Thuật): 15 Qi + 60 stamina, 18s cooldown, range 6 logical tiles, multiplier 3.0, startup .45, active .15, recovery .60. Unlock realm.qi_1 alongside spirit_finger. Slot 4; pills move to 5/6. sword_wave (Kiếm Khí Trảm) retained, unlocked mq_03 as early manifestation of spiritual energy; no extra duplicate sword-wave skill. Narrative: novice gathers faint Qi along blade, after breakthrough briefly guides sword remotely; not flight or autonomous pet.

Execution: request → validate alive/locomotion/realm/equipped sword/target/range/LOS/resources/CD → atomic spend and start cooldown → snapshot target ID → startup cast → active revalidate target/range/LOS → one DamageResolver hit → recovery. Target lock or cursor-selected enemy; no valid target rejects without spending. Lost target after commit whiffs without refund. Sword visual detaches from hand, travels to target and returns; visual-only proxy, never removes equipped item or applies damage independently. Cleanup on death/zone unload; no persistent projectile. Logical geometry per 06. Stamina HUD bar, cost tooltip, cooldown overlay, insufficient-resource feedback. Test exact resource boundaries, simultaneous input, pause, whiff, obstruction, eight directions, death cleanup and no double hit. M4G fixture unlocks skill and measures boss TTK and stamina starvation; M5 real unlock. HP1200 remains provisional. No new realm, tribulation, flying sword traversal or skill tree.

## Production dependencies
M1 art feasibility; M2 archetype catalog/runtime/wallet/save repository; M3 selection/slot cards; M4 stamina/dodge/sword_control executor; M4G early balance; M5 actual unlock, merchant and minimap; M6 content integration; M7 regression. Owner approval required for numerical baselines, asset staffing and canon. No production start merely from scope approval.


## Bổ sung hình tham chiếu triển khai — Review Candidate

Tất cả contract mở rộng: fixed actor, slots, minimap, merchant, stamina, sword_control.

Xem [Visual Reference Implementation Guide](../art/21_VISUAL_REFERENCE_IMPLEMENTATION_GUIDE.md) để đọc từng khung, yêu cầu chức năng và quy tắc xử lý sai lệch ảnh. Ảnh không phải asset runtime, không thay đổi đặc tả, không là Golden Reference đã duyệt.

**VR02 — Title / Continue / Create / D6**

![VR02 — Title / Continue / Create / D6](../art/references/concept/02_entry_flow.png)

**VR03 — HUD / dialogue / combat / settings**

![VR03 — HUD / dialogue / combat / settings](../art/references/concept/03_hud_dialogue.png)

**UI01 — HUD 1920×1080 anchor contract**

![UI01 — HUD 1920×1080 anchor contract](../art/references/technical/UI01_hud_anchor_contract.png)

**VR04 — Inventory / stats / merchant / icons**

![VR04 — Inventory / stats / merchant / icons](../art/references/concept/04_inventory_merchant.png)

**VR05 — Cultivation / meditation / H system**

![VR05 — Cultivation / meditation / H system](../art/references/concept/05_cultivation_system.png)

**VR06 — Hai archetype cố định / turnaround / portrait**

![VR06 — Hai archetype cố định / turnaround / portrait](../art/references/concept/06_character_identity.png)

**VR11 — Skill / dodge / telegraph / thiền**

![VR11 — Skill / dodge / telegraph / thiền](../art/references/concept/11_combat_motion_vfx.png)


### Bổ sung visual detail
![VR14 — SaveSlot states, death, retry và chapter complete](../art/references/concept/14_ui_terminal_states.png)

![CB01 — Logical geometry và projected telegraph](../art/references/technical/CB01_logical_combat_geometry.png)

Chỉ design reference; state, data, timing và gate theo contract gốc.
