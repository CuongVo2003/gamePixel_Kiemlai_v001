# 13 — Combat Core

Vạn Đạo Tu Tiên | Chapter 01 Vertical Slice

**Status:** Review Candidate — chưa được chủ dự án sign-off. Các số liệu là baseline đề xuất.

## M4A | Dependencies 06,10,M2 runtime
Implement CombatController, TargetingService, AbilityExecutor, DamageResolver, Hitbox/Hurtbox, CombatStateMachine. AbilityDefinition stores timing, cost, range, shape, unlock ID. Target selection under cursor filters alive enemies; Tab sorts distance then stable instance ID. Aim snapshot at startup; single-target skill validates range/line of sight at startup and active; if lost after startup, whiff. World collision blocks line attacks. No friendly fire.
## Execution
Input → validate state/cost/target → commit cost/CD → startup → active hit query → damage once per target → recovery → locomotion. Death interrupts all states, clears active hitboxes, emits one death event. UI receives combat feedback events; animation cannot apply damage itself. Use physics tick timing; no dependence on FPS.
## Acceptance
Automated damage and timing matrix per 06, dummy integration, lock/unlock, attack facing, obstacle, Qi shortage, pause, dead target, no repeated overlap damage. Manual feel test at 30/60 FPS. No enemy content until core passes.

Implement logical hit geometry per 06, not circular projected Area2D damage. M4G gate per 19 before M5.

AbilityDefinition adds stamina_cost and execution_type; sword_control uses targeted remote sword VFX, not a second actor or autonomous AI. CombatController validates both resources atomically. See 20.


## Bổ sung hình tham chiếu triển khai — Review Candidate

Input/target/cost/state/VFX; visual effects không làm damage.

Xem [Visual Reference Implementation Guide](../art/21_VISUAL_REFERENCE_IMPLEMENTATION_GUIDE.md) để đọc từng khung, yêu cầu chức năng và quy tắc xử lý sai lệch ảnh. Ảnh không phải asset runtime, không thay đổi đặc tả, không là Golden Reference đã duyệt.

**VR03 — HUD / dialogue / combat / settings**

![VR03 — HUD / dialogue / combat / settings](../art/references/concept/03_hud_dialogue.png)

**VR11 — Skill / dodge / telegraph / thiền**

![VR11 — Skill / dodge / telegraph / thiền](../art/references/concept/11_combat_motion_vfx.png)


### Bổ sung visual detail
![CB01 — Logical geometry và projected telegraph](../art/references/technical/CB01_logical_combat_geometry.png)

![VR13 — Animation key poses và 8-way facing](../art/references/concept/13_animation_pose_study.png)

Chỉ design reference; state, data, timing và gate theo contract gốc.
