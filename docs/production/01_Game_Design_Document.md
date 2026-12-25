# 01 — Game Design Document

Vạn Đạo Tu Tiên | Chapter 01 Vertical Slice

**Status:** Review Candidate — chưa được chủ dự án sign-off. Các số liệu là baseline đề xuất.

## Product definition
PC Windows, offline single-player narrative RPG, MMO-inspired UI, HD hand-painted 2D giả lập 2.5D, fixed 2:1 isometric. 1920×1080. Godot 4.8 GDScript; verify installed build and matching export templates in M0. Repository mới hoàn toàn; không tái sử dụng code dự án cũ.
## Game pillars
Khám phá có mục đích; chiến đấu đọc telegraph; tu luyện có tiến trình; bí ẩn hệ thống. Core loop: Explore → Interact → Quest → Combat → Reward → Progression → Unlock. Không grind bắt buộc.
## Scope budget
| Segment | Target minutes | Exit condition |
|---|---:|---|
| Opening | 4 | Hệ thống nhận diện |
| Creation | 3 | D6 committed |
| Village | 10 | Tutorial complete |
| Bamboo forest | 12 | mq_03 claimed |
| Wasteland | 12 | Boss defeated |
| Peak | 6 | Chapter completed |
Tổng 47 phút; 30–60 là acceptance target cho người chơi mới, không phải số đo.
6 main quests, 2 optional delivery quests, 5 quest NPC toàn chương + dân cư cổ trấn theo 12D, 3 enemy archetypes + boss, 10 items, 4 skills + basic attack, 1 breakthrough. Có basic merchant và minimap; không gathering node, crafting, multiplayer, tribulation, open world streaming bắt buộc. Optional quest không chặn main path.
## Vạn Đạo Hệ Thống
Module presentation + unlock registry, không sở hữu HP, inventory hay quest. Mở khi cinematic đến act 2; hiển thị profile, quest tracker, tu vi, skill unlock notifications. Tab H mở panel; các mục chưa mở không có nút giả. Không cho nhiệm vụ ngẫu nhiên, không hồi sinh bằng tiền, không tiết lộ nguồn gốc. Sự bất thường ở đá linh căn là hook, không xác nhận sức mạnh vô hạn.
## Acceptance
Một new game đi đến credits không cần console/debug, mọi chức năng trên main path có UI thật, không có mandatory grind.

## Township scope amendment
Thanh Khê Thôn: 160×160 logical cells, 12 districts, 31 POI, 90 công trình mục tiêu, 48 NPC instance (20 có tên, gồm 4 quest NPC làng), 8 interior playable. Main path 10–15 phút, khám phá tùy chọn có thể thêm 30–45 phút; không tính vào main-route target. 35/40/25% là phân bổ effort định hướng A/B/C, không phải tỷ lệ diện tích. Tier C chỉ scenery, không hứa chức năng. Có merchant tại lò rèn và hiệu thuốc; không crafting. Mở rộng làng không thêm quest bắt buộc. 12A–I là chi tiết thực thi.

## Owner decision update — 2026-12-25
Reference PC: i5-10400F / RX 5600 XT / 16 GB, 1080p target 60 FPS. Customization: 2 fixed archetypes. Hybrid asset pipeline per 04.

Fixed male/female archetypes; 3 independent save slots; stamina resource and sword_control ability after Qi Refining. See 20 for normative contracts.


## Bổ sung hình tham chiếu triển khai — Review Candidate

Hình tổng thể gameplay, entry và biomes là visual target; không thay scope 30–60 phút.

Xem [Visual Reference Implementation Guide](../art/21_VISUAL_REFERENCE_IMPLEMENTATION_GUIDE.md) để đọc từng khung, yêu cầu chức năng và quy tắc xử lý sai lệch ảnh. Ảnh không phải asset runtime, không thay đổi đặc tả, không là Golden Reference đã duyệt.

**VR01 — Gameplay benchmark / street slice**

![VR01 — Gameplay benchmark / street slice](../art/references/concept/01_gameplay_target.png)

**VR02 — Title / Continue / Create / D6**

![VR02 — Title / Continue / Create / D6](../art/references/concept/02_entry_flow.png)

**VR10 — Trúc Lâm / Bãi Hoang / boss / Thanh Vân Phong**

![VR10 — Trúc Lâm / Bãi Hoang / boss / Thanh Vân Phong](../art/references/concept/10_biomes_boss_peak.png)
