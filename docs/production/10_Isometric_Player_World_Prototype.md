# 10 — Isometric Player World Prototype

Vạn Đạo Tu Tiên | Chapter 01 Vertical Slice

**Status:** Review Candidate — chưa được chủ dự án sign-off. Các số liệu là baseline đề xuất.

## M1 | Dependency 09
Logical world tile (u,v) → art screen x=(u−v)×64, y=(u+v)×32. Inverse u=x/128+y/64, v=y/64−x/128. Origin configurable. Movement screen-relative, transform normalized input through inverse then normalize logical vector; speed 3 tiles/s. Physics collision in projected screen coordinates, logical distances for combat. Camera follows, no rotation/zoom changes. Y-sort by feet pivot; tall props split foreground if needed.
## Prototype scene
12×12 logical tiles, wall, tree, doorway, dummy, two height-like visual props (no actual elevation mechanics). Eight direction facing quantized by screen angle. Idle retains last facing. Skeleton locomotion and attack sprite transition tested with same pivot. No root motion.
## Acceptance
Roundtrip coordinate tests, eight directions, diagonal logical speed, wall collision, no jitter, occlusion, stable feet, fixed camera, 1080p readability. Approve art sample before building zones.

## Township prototype extension
Sau 12×12 prototype, greybox 160×160 với 25 chunk descriptors, 48 dummy NPC và 90 proxy buildings; đo frame time, memory, boundary transitions, y-sort và thời gian critical path. Chưa sản xuất art đại trà. Chọn activation-only trước; streaming là optimization có điều kiện.

## Owner decision update — 2026-12-25
Benchmark reference PC at 1920×1080; target 60 FPS. Record renderer, frame times and hardware. Test all 2 fixed archetypes before mass art production.

Combat uses inverse projection of world-space feet positions, not viewport pixels; see 06. With origin O, subtract O before inverse. M1 tests projected logical circles, cones and lines in all eight directions, including camera translation. Area2D broadphase cannot decide damage.


## Bổ sung hình tham chiếu triển khai — Review Candidate

Gameplay scale, camera fixed, pivot, depth; công thức 10 authoritative.

Xem [Visual Reference Implementation Guide](../art/21_VISUAL_REFERENCE_IMPLEMENTATION_GUIDE.md) để đọc từng khung, yêu cầu chức năng và quy tắc xử lý sai lệch ảnh. Ảnh không phải asset runtime, không thay đổi đặc tả, không là Golden Reference đã duyệt.

**VR01 — Gameplay benchmark / street slice**

![VR01 — Gameplay benchmark / street slice](../art/references/concept/01_gameplay_target.png)

**VR06 — Hai archetype cố định / turnaround / portrait**

![VR06 — Hai archetype cố định / turnaround / portrait](../art/references/concept/06_character_identity.png)

**VR08 — Thanh Khê: diện mạo district**

![VR08 — Thanh Khê: diện mạo district](../art/references/concept/08_township_art.png)

**TK01 — Thanh Khê logical layout**

![TK01 — Thanh Khê logical layout](../art/references/technical/TK01_logical_layout.png)


### Bổ sung visual detail
![CB01 — Logical geometry và projected telegraph](../art/references/technical/CB01_logical_combat_geometry.png)

![VR13 — Animation key poses và 8-way facing](../art/references/concept/13_animation_pose_study.png)

Chỉ design reference; state, data, timing và gate theo contract gốc.
