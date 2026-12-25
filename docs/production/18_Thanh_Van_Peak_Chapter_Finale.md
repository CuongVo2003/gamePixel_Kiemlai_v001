# 18 — Thanh Van Peak Chapter Finale

Vạn Đạo Tu Tiên | Chapter 01 Vertical Slice

**Status:** Review Candidate — chưa được chủ dự án sign-off. Các số liệu là baseline đề xuất.

## M6 | Dependencies 02,12,14,16,17
Zone z_thanh_van 30×30. Mountain entrance (15,29), cp_peak (15,26), registry 07, stair path width 3 to courtyard (15,12), chấp sự (15,10), test stone (15,6). No enemies, no second boss. Main climax is Lang Vương; finale is narrative payoff. Mountain gate opens after mq_05 claimed and report to trưởng thôn. mq_06 active automatically after boss claim.
## Finale sequence
1. Return village, dlg_10 sets flag.reported_boss; do not consume core until report transaction (remove from quest pouch).
2. Enter peak, ambient/BGM crossfade, save checkpoint.
3. E chấp sự, dlg_11 choices converge; set flag.test_authorized.
4. E stone, lock input, camera remains fixed, 2s glow + 1s crack VFX, dlg_12. No root type revealed; mystery preserved.
5. Atomic mq_06 claim + chapter_complete=true; save before fade. If save fails, show retry; no replay reward.
6. Fade to title card “HẾT CHƯƠNG 1 — Con đường cầu đạo chỉ vừa bắt đầu”, credits with asset attribution, return menu. Continue on completed save loads peak checkpoint with completed banner and replay finale option (presentation only, no state mutation).
## Acceptance
Gate locked before report, stone blocked before dialogue, no duplicate core consumption, skip presentation still commits completion, reload at each checkpoint, credits accessible, no Chapter 2 placeholder gameplay. End-to-end main path without side quests.

## Narrative payoff extension
dlg_12 theo 02: sau câu chấp sự, hiển thị “Phát hiện khí tức tương đồng. Nguồn gốc: Thanh Khê Thôn. Quyền hạn hiện tại không đủ để truy vấn.” Luôn xuất hiện dù bỏ qua optional lore; không cần discovery flag để kết chương. Không thêm boss thứ hai. Return village dùng cổng Bắc tại (80,0), peak return (80,3).


## Bổ sung hình tham chiếu triển khai — Review Candidate

Thanh Vân Phong, đá thử, finale mystery và art transition; không thêm boss.

Xem [Visual Reference Implementation Guide](../art/21_VISUAL_REFERENCE_IMPLEMENTATION_GUIDE.md) để đọc từng khung, yêu cầu chức năng và quy tắc xử lý sai lệch ảnh. Ảnh không phải asset runtime, không thay đổi đặc tả, không là Golden Reference đã duyệt.

**VR10 — Trúc Lâm / Bãi Hoang / boss / Thanh Vân Phong**

![VR10 — Trúc Lâm / Bãi Hoang / boss / Thanh Vân Phong](../art/references/concept/10_biomes_boss_peak.png)

**TK02 — Trúc Lâm / Bãi Hoang / peak logical anchors**

![TK02 — Trúc Lâm / Bãi Hoang / peak logical anchors](../art/references/technical/TK02_hunting_peak_layout.png)

**VR12 — Storyboard 6 nhịp mở đầu**

![VR12 — Storyboard 6 nhịp mở đầu](../art/references/concept/12_cinematic_storyboard.png)


### Bổ sung visual detail
![VR14 — SaveSlot states, death, retry và chapter complete](../art/references/concept/14_ui_terminal_states.png)

Chỉ design reference; state, data, timing và gate theo contract gốc.
