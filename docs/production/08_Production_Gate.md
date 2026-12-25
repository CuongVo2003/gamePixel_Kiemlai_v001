# 08 — Production Gate

Vạn Đạo Tu Tiên | Chapter 01 Vertical Slice

**Status:** Review Candidate — chưa được chủ dự án sign-off. Các số liệu là baseline đề xuất.

## Design freeze checklist
Owner approval required for 01 scope, 02 canon, 03 architecture, 04 art sample, 05/06 balance, 07 save. All five owner decisions approved. Repository, hardware, customization scope and hybrid pipeline approved; feasibility and asset ownership/licensing still require validation. No M0 production until these are resolved; prototype exceptions explicitly authorized.
## Execution protocol
Read approved dependencies; inspect repository and git status; report planned files and tests; implement only authorized milestone; run headless tests and manual playtest; report PASS/FAIL/BLOCKED with evidence; owner sign-off before next milestone. Do not overwrite untracked user assets or commit without authorization. AGENTS.md records these rules, exact test commands and engine version once known.
## Change request
CR ID, reason, affected requirements, data migration, asset impact, test impact, owner decision. Balance tuning after playtest is allowed through CR. No new feature as bug fix.
## Definition of done
No unresolved blocker, acceptance tests passed, manual evidence attached, docs synchronized, no unrelated changes. A proposed spec is not implementation evidence.

## Expanded scope freeze
Review 12A–I, 90 building instances / 48 NPC / 8 interiors budget, critical-path blockout, asset ownership và benchmark. Chốt tên canon, exact Godot version, repository, target hardware trước production. Không xem đề xuất 160×160 là benchmark đã pass. Nếu quá ngân sách, giảm density hoặc Tier B/C qua CR, giữ critical path.

## Owner Decision Register — 2026-12-25
| ID | Decision | Status | Remaining validation |
|---|---|---|---|
| DEC-01 | Godot 4.8 | APPROVED | Verify installed build and matching export templates |
| DEC-02 | New repository, no reuse of old code | APPROVED | Owner supplies path; Git baseline in M0 |
| DEC-03 | Windows reference PC i5-10400F / RX 5600 XT / RAM 16 GB; 1920×1080, target 60 FPS | APPROVED | M1 benchmark; minimum spec unknown |
| DEC-04 | Two fixed male/female archetypes, HD portraits | APPROVED | Prototype both archetypes; name length remains proposed 1–16 |
| DEC-05 | AI-assisted art + licensed asset packs + manual editing | APPROVED | Assign actual asset owners; verify provenance and licenses |
Approval of these choices is not approval of all content or implementation. M0 production remains blocked. Separately authorized prototypes only.

M4G greybox playtest is a mandatory gate before M5 production; fixture progression and placeholder content allowed only in test scenes. See 19. Final balance and art feasibility remain unapproved.

## Scope Change Register — owner approved
| ID | Source baseline | Candidate demo scope | Status |
|---|---|---|---|
| SC-01 | Multiple save slots (source section 11) | Three independent slots + per-slot backup | APPROVED |
| SC-02 | Minimap (source section 10) | Basic minimap | APPROVED |
| SC-03 | Heavenly Tribulation distinct from breakthrough (source terminology) | Breakthrough only; defer tribulation | APPROVED |
| SC-04 | Shop in source system terminology | Basic merchant system | APPROVED |
All four scope decisions approved. Numerical contracts in 20 remain proposed; owner sign-off required.

## Master art integration
Art gate: 04A–J and owner-approved Golden Reference required before bulk asset production. Prototype authorization is separate from final freeze.


## Bổ sung hình tham chiếu triển khai — Review Candidate

Các ảnh pending chỉ phục vụ review M1, không ký design freeze hoặc mở gate.

Xem [Visual Reference Implementation Guide](../art/21_VISUAL_REFERENCE_IMPLEMENTATION_GUIDE.md) để đọc từng khung, yêu cầu chức năng và quy tắc xử lý sai lệch ảnh. Ảnh không phải asset runtime, không thay đổi đặc tả, không là Golden Reference đã duyệt.

**VR01 — Gameplay benchmark / street slice**

[VR01 — Gameplay benchmark / street slice](../art/references/concept/01_gameplay_target.png)

**VR06 — Hai archetype cố định / turnaround / portrait**

[VR06 — Hai archetype cố định / turnaround / portrait](../art/references/concept/06_character_identity.png)

**VR11 — Skill / dodge / telegraph / thiền**

[VR11 — Skill / dodge / telegraph / thiền](../art/references/concept/11_combat_motion_vfx.png)
