# 02 — Narrative Design

Vạn Đạo Tu Tiên | Chapter 01 Vertical Slice

**Status:** Review Candidate — chưa được chủ dự án sign-off. Các số liệu là baseline đề xuất.

## Narrative premise
Nhân vật hiện đại bị cuốn vào Thiên Huyền Đại Lục sau cuộc chiến Chính–Tà. Mảnh pháp khí liên kết với ký chủ, gọi mình là Vạn Đạo Hệ Thống. Không xác định ai tạo nó, phe nào đúng, hay thân phận kiếp trước. Tên riêng dưới đây là canon candidate.
## Six-act screenplay / storyboard
| Act | Beat / staging | Dialogue / subtitle | Exit |
|---|---|---|---|
| 1 Chính Tà Chi Chiến | 3 tranh: thiên không, hai phe đối đầu, pháp khí nứt; 70s | Dẫn: “Trên Thiên Huyền Đại Lục, một cuộc tranh đoạt đã xé rách ranh giới giữa các giới.” | cinematic marker war_end |
| 2 Dị Giới Giáng Lâm | 2 tranh: người hiện đại, khe nứt; 70s | “Ta đang ở đâu?” / Hệ thống: “Phát hiện ký chủ. Liên kết chưa hoàn chỉnh.” | creation unlocked |
| 3 Thiên Phú Khởi Nguyên | tranh mảnh pháp khí, D6 UI, tỉnh bên suối; 100s cinematic tổng cộng với hai act trước, creation riêng | Hệ thống: “Khởi tạo mệnh cách. Kết quả không thể thay đổi.” | profile committed |
| 4 Thanh Khê Thôn | A Đào chỉ lối về đình; người chơi tự đi đến cọc gỗ | A Đào: “Ngươi tỉnh rồi! Đi qua ngõ Thanh Y, qua cổ thụ rồi lên từ đường.” | mq_02 claimed |
| 5 Sơn Lâm Thí Luyện | Trúc Lâm, dấu vết, đột phá, boss | Trưởng thôn: “Thú dữ bị thứ gì đó đuổi khỏi rừng sâu.” | mq_05 claimed |
| 6 Thanh Vân Nhập Môn | báo tin, đường núi, đá thử linh căn | Chấp sự: “Đặt tay lên đá.” Đá nứt. “Ai đã đưa ngươi mảnh pháp khí đó?” | chapter_complete |
Cinematic dùng 6 key illustrations, pan/zoom nhẹ, subtitle; không cần video render. Skip đưa tới đúng creation hoặc spawn, không bỏ qua commit D6. Không có thoại lồng tiếng bắt buộc.
## NPC registry
npc_a_dao A Đào (suối, hướng dẫn); npc_truong_thon Lý Bá Sơn (đình, main quest); npc_tho_ren Vương Thiết (lò rèn, equipment); npc_ba_thuoc Tôn bà bà (tiệm thuốc, consumables); npc_chap_su Lâm Thanh Hàn (sân thử, finale).
## Quest database
| ID | Prerequisite | Objective | Reward / unlock |
|---|---|---|---|
| mq_01 | spawn | talk A Đào, talk trưởng thôn | 10 tu vi, Mộc Kiếm |
| mq_02 | mq_01 claimed | move, attack dummy 3 lần, dodge 1 lần, talk trưởng thôn | 15 tu vi, 3 Hồi Huyết Đan, forest gate |
| mq_03 | mq_02 claimed | kill 5 Thanh Lang, return thợ rèn | 35 tu vi, Thiết Kiếm, Kiếm Khí Trảm, wasteland gate |
| mq_04 | mq_03 claimed | inspect 3 distinct traces, kill 3 Thiết Bì Trư | 40 tu vi, Toàn Phong Trảm, công pháp, breakthrough unlocked |
| mq_05 | mq_04 claimed + realm.qi_1 | kill boss | Tinh Hạch, mountain gate after report |
| mq_06 | mq_05 claimed | report trưởng thôn, talk chấp sự, inspect stone | chapter_complete |
| sq_01 | mq_02 claimed | deliver 3 Nanh Sói to bà thuốc | 2 HP pills, 2 Qi pills, Ngọc Bội |
| sq_02 | mq_02 claimed | deliver 3 Da Trư to thợ rèn | Da Trư Giáp |
Quest mq_04/05 auto claim tại chỗ; các quest khác claim qua NPC hoặc finale. Side quests có thể nhận trước khi đi săn. Inspect là interaction, không phải gathering system. Không tính kill trước khi quest active; vật phẩm đã có vẫn tính delivery.
## Dialogue Node Graph
| Node ID | Speaker | Condition | Text | Next node | Event on advance |
|---|---|---|---|---|---|
|dlg_01|npc_a_dao|mq_01 active|Ta thấy ngươi bên suối. Có bị thương không?|dlg_01a|none|
|dlg_01a|npc_a_dao|true|Thanh Khê Thôn. Đi qua ngõ Thanh Y, qua cổ thụ rồi lên từ đường gặp trưởng thôn.|END|talk_a_dao|
|dlg_02|npc_truong_thon|mq_01 active; talked_a_dao|Người lạ, cứ nghỉ ở đây. Nhưng đường rừng đang nguy hiểm.|dlg_02a|none|
|dlg_02a|npc_truong_thon|true|Cầm kiếm này. Thử thân thủ ở cọc gỗ.|END|claim_mq_01|
|dlg_03|npc_truong_thon|mq_02 objectives complete|Khá lắm. Hãy tìm năm con Thanh Lang, rồi gặp Vương Thiết.|END|claim_mq_02|
|dlg_04|npc_tho_ren|mq_03 objectives complete|Ngươi đã trở về. Kiếm sắt này sẽ hữu dụng hơn.|dlg_04a|claim_mq_03|
|dlg_04a|system|mq_03 claimed|Lĩnh ngộ Kiếm Khí Trảm.|END|none|
|dlg_05|npc_truong_thon|mq_03 claimed|Ở Bãi Hoang có dấu chân lạ. Hãy cẩn thận.|END|none|
|dlg_06a|system|mq_04 active; trace_1 inspected|Dấu chân lớn bất thường.|END|none|
|dlg_06b|system|mq_04 active; trace_2 inspected|Vết cào còn mới.|END|none|
|dlg_06c|system|mq_04 active; trace_3 inspected|Yêu khí tụ về phía hang.|END|none|
|dlg_07|system|mq_04 claimed|Tu vi đạt ngưỡng. Hãy vận chuyển Thanh Khê Dưỡng Khí Quyết tại điểm an toàn.|END|none|
|dlg_08|system|realm.qi_1|Luyện Khí tầng một. Lĩnh ngộ Linh Chỉ.|END|none|
|dlg_09|system|mq_05 claimed|Yêu khí đã tan. Thu được tinh hạch.|END|none|
|dlg_10|npc_truong_thon|mq_05 claimed; not reported_boss|Ngươi đã giúp làng tránh một tai họa. Hãy lên Thanh Vân Phong tìm con đường của mình.|END|report_boss|
|dlg_11|npc_chap_su|reported_boss|Ngươi đến cầu đạo?|dlg_11a|none|
|dlg_11a|npc_chap_su|true|Đặt tay lên đá thử.|END|authorize_test|
|dlg_12|npc_chap_su|test_authorized; stone sequence complete|Chuyện này… ai đã đưa ngươi mảnh pháp khí đó?|dlg_12a|none|
|dlg_12a|system|true|Dữ liệu không thể truy cập. Phát hiện khí tức tương đồng. Nguồn gốc: Thanh Khê Thôn. Quyền hạn hiện tại không đủ để truy vấn.|END|complete_chapter|
|dlg_sq_01_offer|npc_ba_thuoc|mq_02 claimed; sq_01 not started|Mang ba nanh sói về, ta sẽ đổi thuốc.|END|accept_sq_01|
|dlg_sq_01_wait|npc_ba_thuoc|sq_01 active; delivery incomplete|Vẫn chưa đủ.|END|none|
|dlg_sq_01_claim|npc_ba_thuoc|sq_01 active; delivery ready|Đây là phần thưởng của ngươi.|END|claim_sq_01|
|dlg_sq_02_offer|npc_tho_ren|mq_02 claimed; sq_02 not started|Ba tấm da trư đủ may áo giáp.|END|accept_sq_02|
|dlg_sq_02_wait|npc_tho_ren|sq_02 active; delivery incomplete|Vẫn chưa đủ.|END|none|
|dlg_sq_02_claim|npc_tho_ren|sq_02 active; delivery ready|Đây là phần thưởng của ngươi.|END|claim_sq_02|
|dlg_ambient|npc_context|no eligible quest dialogue|Đường núi không yên bình, hãy cẩn thận.|END|none|

Choices: dlg_01: “Ta không nhớ gì.” / “Đây là đâu?” both target dlg_01a; dlg_11: “Vâng.” / “Ta muốn tìm hiểu linh căn.” both target dlg_11a. END is terminal, not a node. true means no extra condition beyond entry. Semicolon means AND. Events are whitelisted commands on advance, never on rendering. Claim/report/complete commands validate state and are idempotent; failure blocks advance with retry. Trace inspection, breakthrough and boss reward are committed by their owning systems before notification; dialogue never repeats them. mq_04/05 auto claim as specified above. mq_06 report objective and core consumption are atomic in report_boss; complete_chapter follows 18. Ambient lines in 12D use terminal nodes with no event. Cinematic subtitles are presentation cues, not dialogue nodes.
## Acceptance
Mọi dialogue có ID, next node, condition và event; lựa chọn dlg_01/dlg_11 chỉ đổi lời đáp, không tạo nhánh canon. Không phát thưởng qua text callback lặp.

## Township narrative integration
Act 4: A Đào đứng tại bến nước, chỉ lối qua Thanh Y Hạng, cổ thụ và từ đường; người chơi tự di chuyển. Nhìn thấy thương phố và gia tộc từ đường chính; không bắt buộc khám phá. Trưởng thôn cho ở căn nhà trống; hướng dẫn nghỉ và luyện võ. Act 5: quay về trấn trả mq_03, sau đó ra Bãi Hoang; sau boss trở lại báo tin. Act 6: đi từ từ đường qua cổng Bắc lên Thanh Vân Phong. Optional lore theo 12F không thay đổi kết thúc. dlg_12a hiển thị thông báo: “Phát hiện khí tức tương đồng. Nguồn gốc: Thanh Khê Thôn. Quyền hạn hiện tại không đủ để truy vấn.” Đây là nhận định hệ thống, không xác nhận nguồn gốc pháp khí. Không sao chép địa danh hoặc nhân vật Kiếm Lai.

## Dialogue entry routing
`dlg_04a` ends the forge interaction. `dlg_05` is a separate optional E interaction at the elder anchor, only after mq_03 claimed and before mq_05 claimed; never auto-start remotely. mq_04 remains available after mq_03 without requiring this optional dialogue. At boss report dlg_10 takes priority. A Đào never escorts or moves during mq_01.


## Bổ sung hình tham chiếu triển khai — Review Candidate

Mô tả staging 6 key-art, NPC quan trọng và climax/finale. Thoại và canon luôn lấy 02.

Xem [Visual Reference Implementation Guide](../art/21_VISUAL_REFERENCE_IMPLEMENTATION_GUIDE.md) để đọc từng khung, yêu cầu chức năng và quy tắc xử lý sai lệch ảnh. Ảnh không phải asset runtime, không thay đổi đặc tả, không là Golden Reference đã duyệt.

**VR12 — Storyboard 6 nhịp mở đầu**

![VR12 — Storyboard 6 nhịp mở đầu](../art/references/concept/12_cinematic_storyboard.png)

**VR07 — NPC quan trọng / enemy silhouettes**

![VR07 — NPC quan trọng / enemy silhouettes](../art/references/concept/07_npc_enemies.png)

**VR10 — Trúc Lâm / Bãi Hoang / boss / Thanh Vân Phong**

![VR10 — Trúc Lâm / Bãi Hoang / boss / Thanh Vân Phong](../art/references/concept/10_biomes_boss_peak.png)
