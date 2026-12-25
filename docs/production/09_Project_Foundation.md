# 09 — Project Foundation

Vạn Đạo Tu Tiên | Chapter 01 Vertical Slice

**Status:** Review Candidate — chưa được chủ dự án sign-off. Các số liệu là baseline đề xuất.

## M0 | Dependencies 01–08 approved
Create a new repository only after production authorization and path confirmation. Do not import old project code. project.godot 1920×1080 canvas_items stretch, 16:9 reference, compatibility renderer proposed pending benchmark. Set input actions per 06. Directory scenes/{core,player,zones,enemies,ui}, scripts/{core,domain,services}, data/{items,quests,abilities,enemies,zones,dialogue}, assets, tests, docs/production. Add AGENTS.md and README build instructions.
## Collision matrix
Layer1 world solid; 2 player body; 3 enemy body; 4 player hurtbox; 5 enemy hurtbox; 6 player hitbox (mask5); 7 enemy hitbox (mask4); 8 interactable; 9 portal. Body masks world and opposing body; portals detect player only. Hitboxes disabled outside active window.
## Deliverables
Boot scene, menu placeholder for test only, definition validator, test runner, scene router interface, event contract. No content or combat yet. Record engine executable and command `godot --headless --path . --script res://tests/run_all.gd` after implementing runner; export preset Windows x86_64.
## Acceptance
Clean boot, input action validation, collision matrix test, invalid data fails with clear ID, headless exit code nonzero on failure. Capture git baseline and test output.

## M0 deliverable extension
Register zone/district/POI/portal/discovery schemas; add data/zones/ thanh_khe layout definitions and validator fixtures. Root AGENTS.md candidate đi kèm gói; đối chiếu AGENTS.md hiện có trước merge, không overwrite tự động.

## Owner decision update — 2026-12-25
DEC-01 exact version and matching templates must be recorded before M0 execution. Reference hardware per 08. Do not overwrite an existing directory.

Engine pin: Godot 4.8; record actual executable --version output and matching export templates before implementation. Do not substitute another version without CR.


## Bổ sung hình tham chiếu triển khai — Review Candidate

Tham chiếu để xác định asset/UI pipeline, không tự triển khai khi chưa được phép.

Xem [Visual Reference Implementation Guide](../art/21_VISUAL_REFERENCE_IMPLEMENTATION_GUIDE.md) để đọc từng khung, yêu cầu chức năng và quy tắc xử lý sai lệch ảnh. Ảnh không phải asset runtime, không thay đổi đặc tả, không là Golden Reference đã duyệt.

**VR01 — Gameplay benchmark / street slice**

[VR01 — Gameplay benchmark / street slice](../art/references/concept/01_gameplay_target.png)

**UI01 — HUD 1920×1080 anchor contract**

[UI01 — HUD 1920×1080 anchor contract](../art/references/technical/UI01_hud_anchor_contract.png)
