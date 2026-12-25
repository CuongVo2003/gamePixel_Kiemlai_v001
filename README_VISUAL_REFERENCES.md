# Vạn Đạo Tu Tiên — Bộ hình tham chiếu triển khai

**Chapter 01 • Vertical Slice • Visual Reference Pack • Review Candidate**

Bản này bổ sung hình tham chiếu trực quan vào kế hoạch gốc để Codex hiểu chất lượng art, chức năng và cách triển khai. Tên dự án giữ theo tên trong ZIP/GDD gốc (Vạn Đạo Tu Tiên); người dùng gọi là Vạn Giới Tu Tiên ở yêu cầu bổ sung, chưa đổi tên canon trong tài liệu. Không có thay đổi gameplay, số liệu, canon hoặc trạng thái phê duyệt.

![Mục tiêu mỹ thuật tổng thể](docs/art/references/concept/01_gameplay_target.png)

## Bắt đầu

**Xem trực quan:** mở [Visual Reference Gallery (HTML)](VISUAL_REFERENCE_GALLERY.html) sau khi giải nén ZIP để duyệt toàn bộ ảnh trên một trang; mở ảnh gốc từ mỗi thẻ.

1. Đọc [AGENTS.md](AGENTS.md) và [00 README kế hoạch sản xuất](docs/production/00_README.md).
2. Đọc [21 — Visual Reference Implementation Guide](docs/art/21_VISUAL_REFERENCE_IMPLEMENTATION_GUIDE.md): mô tả chức năng từng ảnh và từng khung, authority và acceptance.
3. [Visual Reference Index](docs/art/VISUAL_REFERENCE_INDEX.md) là mục lục đầy đủ, gồm 12 sơ đồ gốc và bộ mới.
4. [Reference manifest JSON](docs/art/VISUAL_REFERENCE_MANIFEST.json) cho tra cứu bằng công cụ. Mở ảnh trực tiếp; các tài liệu 01–20, 04A–P đã được bổ sung liên kết.

## Tra nhanh

| Cần thiết kế | Hình xem |
|---|---|
| Trải nghiệm gameplay tổng thể | [VR01](docs/art/references/concept/01_gameplay_target.png) |
| Title, Continue 3 slot, tạo nhân vật, D6 | [VR02](docs/art/references/concept/02_entry_flow.png) |
| HUD, dialogue, combat lock, pause/settings | [VR03](docs/art/references/concept/03_hud_dialogue.png) · [UI01 sơ đồ](docs/art/references/technical/UI01_hud_anchor_contract.png) |
| Inventory, nhân vật, merchant, 10 item icons | [VR04](docs/art/references/concept/04_inventory_merchant.png) |
| Tu luyện, thiền, đột phá, Vạn Đạo Hệ Thống | [VR05](docs/art/references/concept/05_cultivation_system.png) |
| Hai archetype, turnaround và portrait | [VR06](docs/art/references/concept/06_character_identity.png) |
| NPC, sói, dây độc, heo rừng, Lang Vương | [VR07](docs/art/references/concept/07_npc_enemies.png) |
| Thanh Khê — district art | [VR08](docs/art/references/concept/08_township_art.png) · [TK01 tọa độ](docs/art/references/technical/TK01_logical_layout.png) |
| 8 nội thất, nhà, vật liệu | [VR09](docs/art/references/concept/09_interiors_modules.png) · [VR15](docs/art/references/concept/15_remaining_interiors.png) |
| Trúc Lâm, Bãi Hoang, boss, peak | [VR10](docs/art/references/concept/10_biomes_boss_peak.png) · [TK02 tọa độ](docs/art/references/technical/TK02_hunting_peak_layout.png) |
| Skill, dodge, telegraph, thiền | [VR11](docs/art/references/concept/11_combat_motion_vfx.png) · [CB01 hình học](docs/art/references/technical/CB01_logical_combat_geometry.png) |
| Cinematic mở đầu | [VR12](docs/art/references/concept/12_cinematic_storyboard.png) |
| Animation key poses / 8-way | [VR13](docs/art/references/concept/13_animation_pose_study.png) |
| Save states, death, retry, chapter complete | [VR14](docs/art/references/concept/14_ui_terminal_states.png) |

## Quy tắc dùng cho Codex và designer

- Ảnh concept mang tính thẩm mỹ: Đông phương cổ trang, HD hand-painted, matte jade/ink/aged gold, warm key + cool fill, 2:1 isometric gameplay target.
- Ảnh AI có thể sai chữ tiếng Việt, lệch count, góc nhìn, scale hay số liệu. Không copy text, số liệu, chức năng phát sinh, UI tĩnh hoặc hình học va chạm từ concept. Spec gốc là authority. Sơ đồ TK/UI là tham chiếu kỹ thuật riêng.
- Không dùng ảnh concept nguyên board làm gameplay asset. Tạo asset thành phần riêng có nguồn/licensing/hash/pivot/import/reviewer.
- Design freeze và Golden Reference chưa duyệt; không triển khai tự động chỉ vì có reference. Không ghi test PASS. Hãy review/duyệt các hình trước khi sử dụng chúng làm mục tiêu sản xuất.


## Xác thực bàn giao

Xem [kiểm tra bàn giao](VISUAL_REFERENCE_DELIVERY_CHECK.md) và manifest để biết số tệp, SHA-256 ảnh, độ phân giải và sai khác concept/spec.
