# 12B Thanh Khe Master Layout

**Status: Review Candidate.** Vạn Đạo Tu Tiên — Chapter 01.

## Coordinate contract
Grid u,v 0–159, Bắc là v=0, Đông u=159; projection theo 10. Các rectangle là zoning envelope, không phải collision polygon. Đường chính rộng 3–5 cells, ngõ 2, không dùng layout ô bàn cờ. Suối u≈20–32 chạy Bắc–Nam; cầu tại (27,80). Trục chính u≈80, đường Đông v≈80. Camera fixed. 25 chunks 32×32.
| District | Bounds u / v | Landmark | Building instances |
|---|---|---|---:|
|dist_01 Bờ Thanh Khê|0–39 / 112–159|bến nước|4|
|dist_02 Thanh Y Hạng|40–69 / 100–139|nhà nghỉ|15|
|dist_03 Trung tâm|60–99 / 65–99|cổ thụ|5|
|dist_04 Thương Phố|100–159 / 65–109|quán trà|14|
|dist_05 Bạch Ngọc|100–159 / 20–64|gia trạch|12|
|dist_06 Bách Nghệ|40–69 / 20–64|lò rèn|12|
|dist_07 Nam Môn dân cư|100–159 / 110–149|sân dân cư|15|
|dist_08 Cổ Miếu Sơn|120–159 / 0–19|miếu|2|
|dist_09 Từ đường/học đường|70–99 / 10–64|từ đường|5|
|dist_10 Ruộng/bến|0–39 / 0–64|ruộng|3|
|dist_11 Vọng Khê Kiều|0–59 / 65–99|cầu|1|
|dist_12 Nam Môn|70–99 / 140–159|cổng|2|
Total 90 instances. Remaining cells landscape/connectors.
## Anchor registry (u,v)
cp_stream (34,130), A Đào (36,130), home (54,119), plaza (80,80), cp_village (80,88), elder (80,40), forge (55,45), pharmacy (115,85), dummy (88,52), east exit (159,80), east return (155,80), north exit (80,0), north return (80,3), south gate (80,159). Interior anchors in 12E.
## Critical path
Stream→home alley→plaza→elder→training→elder→east gate. Return from forest via plaza to forge, then east gate. Boss report elder→north gate. Optional loop plaza→bridge→farmland→craft district→academy→plaza; east loop market→wealthy district→shrine→academy. No mandatory backtracking beyond quest returns. Greybox time target 10–15 min total village interactions; adjust routes through CR if excessive.
## Acceptance
All anchors on walkable cells, no overlapping blocking footprints; path to each mandatory NPC; east/north gate conditions per 12/18; south scenery clearly blocked.

Checkpoint anchors mirror canonical registry 07; do not create a second runtime registry.

Training anchor belongs to dist_09 courtyard; reserve walkable approach and avoid archive (90,45). Elder-to-dummy straight-line distance sqrt(8²+12²)=14.42 cells; greybox route target <=20 cells and <=10 seconds each way at actual movement speed.


## Bổ sung hình tham chiếu triển khai — Review Candidate

TK01 là sơ đồ coordinate, VR08 art direction. 12B là source of truth về anchors.

Xem [Visual Reference Implementation Guide](../art/21_VISUAL_REFERENCE_IMPLEMENTATION_GUIDE.md) để đọc từng khung, yêu cầu chức năng và quy tắc xử lý sai lệch ảnh. Ảnh không phải asset runtime, không thay đổi đặc tả, không là Golden Reference đã duyệt.

**TK01 — Thanh Khê logical layout**

![TK01 — Thanh Khê logical layout](../art/references/technical/TK01_logical_layout.png)

**VR08 — Thanh Khê: diện mạo district**

![VR08 — Thanh Khê: diện mạo district](../art/references/concept/08_township_art.png)
