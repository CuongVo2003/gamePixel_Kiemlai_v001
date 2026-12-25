# 00 — README

Vạn Đạo Tu Tiên | Chapter 01 Vertical Slice

**Status:** Review Candidate — chưa được chủ dự án sign-off. Các số liệu là baseline đề xuất.

## Document control
Đọc 01–08 trước khi triển khai 09–19. 01 là scope authority; 02 là narrative authority; 05–06 là balance authority; 07 là persistence authority. Nếu mâu thuẫn, báo blocker, không tự chọn. Mỗi file có một phạm vi trách nhiệm. Không dùng nhãn Prompt.
Nguồn: code game.txt (quyết định Hybrid Combat, Free 8-way, Custom Character (historical; superseded by fixed archetypes), Single D6, Fixed Camera), kế hoạch 20 file trước và Content Bible trong trao đổi. Thời lượng 30–60 phút đã xác nhận; nội dung mới chưa duyệt. Ba slot độc lập đã duyệt; xem 07. Đọc 20 cho các contract mới.
## Reading order
01 GDD; 02 Narrative; 03 Technical; 04 Art; 05 Character; 06 Combat; 07 Save; 08 Gate; 09 Foundation; 10 Prototype; 10A Gameplay Foundation; 11 Creation; 12 Village; 13 Combat Core; 14 Hunting; 15 Inventory; 16 Cultivation; 17 UI; 18 Finale; 19 QA.
## Implementation order
M0:09 → M1:10 → M2:10A (03,05,07,15 core) → M3:11, quest/dialogue/system core (12) → M4:13,14 → M4G: greybox playtest (19) → M5:15 equipment,16,17 → M6:12 content,14 content,18 → M7:19. 04 prototype trước mass production. Các file thiết kế không phải lệnh thực thi đồng thời.
## Change control
Mỗi thay đổi ghi ID, lý do, impacted files, test impact, approval. Không đánh dấu PASS nếu chưa chạy test. Không có repository audit trong gói này. AGENTS.md sẽ được tạo ở M0 từ quy tắc 08–09, không giả định đã tồn tại.

## Expanded township package
12A–12I là normative supplements của 12; đọc theo thứ tự A→I trước M6. 12B là authority về tọa độ làng; 12C về district; 12D về NPC; 12E về interior; 12F về discovery; 12G về asset; 12H về runtime; 12I về production. 01–08 và toàn bộ content specs 11–18 cần review trước freeze; không chỉ duyệt khung kỹ thuật. M1 prototype được phép theo phê duyệt riêng để kiểm chứng quy mô. Source snapshot nằm tại docs/source/code game.txt. AGENTS.md ở root là bản đề xuất, chưa phải quy tắc đã ký duyệt.

## Owner decision update — 2026-12-25
DEC-01–05 approved; Godot 4.8 selected. See 08 and DESIGN_FREEZE_REVIEW.md. No production authorization yet.

## Master art integration
Read docs/art/04A–J and VISUAL_REFERENCE_INDEX before M1; local PNG references are schematic only.


## Advanced texture and material extension
Read docs/art/04K–04P and VISUAL_REFERENCE_INDEX.md. Six local annotated procedural studies accompany the six contracts. Diffuse-first, selective 2D normal/specular, terrain blending, shared material registry and measured optimization are required design review topics at M1. Numeric budgets are proposed; no runtime validation or Golden Reference approval. Existing freeze and authorization gates remain unchanged.


## Visual reference package bổ sung (Review Candidate)
Bắt đầu từ [README_VISUAL_REFERENCES](../../README_VISUAL_REFERENCES.md), [Visual Reference Index](../art/VISUAL_REFERENCE_INDEX.md) và [21 — Visual Reference Implementation Guide](../art/21_VISUAL_REFERENCE_IMPLEMENTATION_GUIDE.md). Bộ VR01–VR15 là concept boards cổ trang; TK01, TK02, UI01 và CB01 là sơ đồ kỹ thuật. Các file liên quan có link trực tiếp. 12 sơ đồ PNG cũ và toàn bộ nội dung đặc tả gốc được giữ lại. Không thay scope, không tự duyệt Golden Reference, không bắt đầu production trước gate.
