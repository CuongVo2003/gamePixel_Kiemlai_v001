# 06 — Combat Specification

Vạn Đạo Tu Tiên | Chapter 01 Vertical Slice

**Status:** Review Candidate — chưa được chủ dự án sign-off. Các số liệu là baseline đề xuất.

## Combat model
Hybrid manual aim and target lock. WASD/arrows movement, LMB basic, RMB select under cursor/toggle same target, Tab cycle nearest valid enemy, Space dodge, 1–4 abilities, E interact, 5 HP pill, 6 Qi pill, I inventory, C character, K cultivation, H system, Esc modal/pause. UI consumes input first. Lock range 6 tiles, break at 8 or dead/zone change. Unlocked attacks face cursor; locked attacks face target at startup. No automatic movement.
## Balance sheet
Damage = max(1, floor(ATK × multiplier − target DEF)). No crit. All times seconds, ranges logical tile units.
| Ability | Mult | Qi | CD | Startup/active/recovery | Range |
|---|---:|---:|---:|---|---|
|basic|1|0|0.5|0.15/0.10/0.25|1.1 cone 100°|
|sword_wave|1.8|10|4|0.25/0.15/0.35|4 line width 0.7|
|whirlwind|1.5|15|8|0.30/0.15/0.45|1.8 radius|
|spirit_finger|2.5|20|6|0.25/0.10/0.35|5 single target|
|sword_control|3.0|15|18|0.45/0.15/0.60|6 single target|
Dodge 1.5s CD, 0.35s duration, 1.4 tiles max, invulnerable first 0.25s. Collision stops displacement. Movement 3 tiles/s. Qi regen 2/s while alive, paused in modal. HP no passive regen. Pills instant, shared 2s cooldown, cannot use dead. Input buffer 0.12s one action; no cancel during startup/active/recovery except death; dodge from locomotion only. Skill cost/CD committed at startup, no refund on interruption. Hit reaction 0.15s only from locomotion; attacks continue unless death. Boss immune to stagger.
## State machine
Locomotion → Startup → Active → Recovery → Locomotion; Locomotion → Dodge/Hit → Locomotion; any → Dead. Each attack instance hits target once; team filter; damage authoritative on active window. Pause freezes gameplay timers. Invalid target or insufficient Qi or stamina rejects without spending.
## Acceptance
Test all directions, lock loss, obstacle, same target multi-overlap, exact damage, cooldown, invulnerability boundary, pause, death. Boss target TTK 45–120s for novice, tune via approved balance change.

## Authoritative combat geometry
All hit, range, cone, line, radius, aggro and lock checks use continuous logical Vector2 tile coordinates, obtained by inverse projection of actor feet world position (10). Never use viewport/camera coordinates. Convert mouse world position through inverse projection before aim. Circle: squared logical distance <= r²; cone: distance and dot(normalized delta, logical facing) >= cos(half angle); line: projection along logical direction within range and perpendicular distance <= half width; single target: logical distance. Zero delta accepted for radial/cone overlap; reject zero aim or use last valid facing. Width 0.7 is full width. Area2D is optional broadphase only, conservatively covering projected shape; final logical test and obstacle ray in projected world space determine hit. Use center/feet point for demo, no target radius inflation. Attack snapshots facing at startup; active window checks current target positions, one hit per attack ID. Visual telegraphs project the same logical shape (circle becomes 2:1 ellipse). Test exact boundaries, eight directions, camera offsets and obstacle rejection; no directional range bias.
## Boss pacing baseline
HP1200, DEF3, ATK14. At ATK17 basic damage14, ideal uninterrupted basic DPS28, theoretical TTK42.86s (86 hits, about 43s); skills can shorten this. Target novice encounter 45–120s including movement, summons and recovery, not guaranteed by HP alone. M4G measures all six profiles, basic-only and mixed skills, active uptime, damage and deaths; tune HP/recovery through CR, avoid arbitrary invulnerability. Do not claim balance PASS from arithmetic.

Sword_control additionally costs 60 stamina; dodge costs 20 stamina. All costs atomic at startup. Sword_wave remains the existing early sword-qi ability. See 20 for lifecycle and tests; boss baseline 1200 remains provisional.


## Bổ sung hình tham chiếu triển khai — Review Candidate

Đọc telegraph và feedback; hit shapes, range, CD, timing và boss tuning theo 06/14/20.

Xem [Visual Reference Implementation Guide](../art/21_VISUAL_REFERENCE_IMPLEMENTATION_GUIDE.md) để đọc từng khung, yêu cầu chức năng và quy tắc xử lý sai lệch ảnh. Ảnh không phải asset runtime, không thay đổi đặc tả, không là Golden Reference đã duyệt.

**VR03 — HUD / dialogue / combat / settings**

![VR03 — HUD / dialogue / combat / settings](../art/references/concept/03_hud_dialogue.png)

**VR11 — Skill / dodge / telegraph / thiền**

![VR11 — Skill / dodge / telegraph / thiền](../art/references/concept/11_combat_motion_vfx.png)

**VR10 — Trúc Lâm / Bãi Hoang / boss / Thanh Vân Phong**

![VR10 — Trúc Lâm / Bãi Hoang / boss / Thanh Vân Phong](../art/references/concept/10_biomes_boss_peak.png)


### Bổ sung visual detail
![CB01 — Logical geometry và projected telegraph](../art/references/technical/CB01_logical_combat_geometry.png)

Chỉ design reference; state, data, timing và gate theo contract gốc.
