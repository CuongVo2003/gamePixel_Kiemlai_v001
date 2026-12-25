# 21 — Visual Reference Implementation Guide

**Vạn Đạo Tu Tiên — Chapter 01 Vertical Slice**  
**Status: REVIEW CANDIDATE / chưa duyệt Golden Reference.** Phần bổ sung này phục vụ đọc yêu cầu, art review và triển khai sau khi milestone được phê duyệt; không thay đổi GDD, logic, dữ liệu, nội dung hay phạm vi đã ghi trong 01–20, 04A–P. Các ảnh AI concept là thiết kế nguyên bản dự kiến, không phải ảnh chụp runtime hoặc asset production đã nghiệm thu.

## A. Codex đọc ảnh đúng cách

1. Đọc [00 README](../production/00_README.md), AGENTS và file đặc tả có thẩm quyền trước khi đọc ảnh. Chọn đúng ID reference theo manifest bên dưới; mở trực tiếp ảnh cục bộ để xem hình, không suy đoán từ tên file.
2. Ưu tiên **logic/dữ liệu/định lượng/nhãn tiếng Việt trong tài liệu** > sơ đồ kỹ thuật vẽ theo tọa độ > concept board. Nếu ảnh có nhãn sai, nhiều/ít ô, camera sai nhẹ, vị trí không đúng hoặc có chi tiết vượt scope, bỏ phần sai; không bổ sung cơ chế mới. Không OCR ảnh làm nguồn text/runtime. Concept ảnh không có tỷ lệ xây level chính xác.
3. Mỗi concept board nhiều khung được đọc theo hàng từ trái sang phải, trên xuống dưới. Không dùng nguyên tấm board làm screen background của game. Các khung là ví dụ thiết kế; hãy dựng UI Control/Container/Theme và world Node2D/tile/module thật. Text, progress, inventory, cooldown, minimap, nút và các state phải bind dữ liệu thật.
4. Theo 04I/04K–P: minh họa chỉ dùng để xác định style, silhouette, màu, bố cục, vật liệu. Tách source art khỏi runtime; tạo/biên tập và duyệt sprite, portrait, tile, icon, VFX riêng; ghi hash, license, tool, reviewer, pivot, scale và trạng thái. Không dùng ảnh board làm texture, toàn map bake, sprite sheet animation, normal/specular mask hay asset đã duyệt.
5. Review trước M1, approve Golden Reference trước mass art. M4G và các gate cũ giữ nguyên. Không tự sign-off hay ghi PASS; chụp ảnh prototype thực, so sánh với reference và đo hiệu năng theo 04J/P.

## B. Visual bible — một ngôn ngữ thống nhất

| Thuộc tính | Áp dụng |
|---|---|
| Thể loại | Tiên hiệp cổ trang Đông phương, HD 2D hand-painted bán hiện thực; không pixel art, anime chibi, cyberpunk, UI sci-fi, 3D photoreal hoặc camera cinematic trong gameplay |
| Camera | Fixed 2:1 isometric theo 10; gameplay 1920×1080, kiểm tra 1280×720; feet pivot bottom-center; projection và collision đúng spec |
| Màu giao diện | Jade black `#142522`, jade `#355B50`, antique gold `#BFA16B`, rice paper `#E5DBC3`, Qi `#548DA9`, danger `#A34D45` (04G). HP/ki/stamina luôn phân biệt bằng text/icon và màu, không phụ thuộc màu duy nhất |
| Màu môi trường | Đất nung, nâu gỗ, xám mái ngói, xanh rêu/celadon, ngọc trầm; nắng vàng ấm từ trái trên, fill xanh mát; không phủ cam toàn cảnh; giữ local colors |
| Chất liệu | Gỗ thớ dọc, đá mòn cạnh, ngói xếp lớp, đồng patina, vải gấp tự nhiên, nước reflections vừa đủ, đất/cỏ chuyển mềm. Macro–meso–micro theo 04L; diffuse-first theo 04K |
| Chiều sâu | Tiền cảnh làm khung, trung cảnh gameplay rõ, xa giảm contrast/saturation; cast/contact/form shadow nhất quán, shadow actor riêng; không giấu lối đi, tương tác, telegraph |
| Kiểu UI | Viền kim cổ mảnh, nền ngọc đen trầm, giấy ngà cho tooltip, trang trí mây/cổ văn có tiết chế; ưu tiên chữ tiếng Việt rõ, nút focus/disabled/hover phân biệt; bỏ chữ minh họa ảnh, không dùng font khó đọc |
| Sức mạnh | Chapter 1 chỉ phàm nhân → Luyện Khí tầng một; VFX nhỏ, màu ngọc trắng, không giáp thần hay vũ khí bay làm phương tiện |

## C. Bộ reference concept và mô tả chức năng

### VR01 — Đích chất lượng gameplay / M1 street slice

![VR01 gameplay target](references/concept/01_gameplay_target.png)

- Chủ đích: 1 khung tổng thể nhìn như gameplay có thể chơi; NPC nhỏ đúng kích thước thế giới, suối, cầu, kiến trúc cổ trang, cây cổ thụ, vật liệu giàu chi tiết nhưng đường đi đọc được.
- Đọc ảnh để cân đối môi trường/HUD. Bỏ dữ liệu minh họa Lv.18, HP/Qi/Stamina số cao, “Tu Hành Sơ Khởi”, nhiệm vụ dược liệu, zoom minimap và icon sai slot; không thêm merchant “Tạp Hóa” ngoài forge/pharmacy, không thêm item hay quest. Chúng chỉ là minh họa aesthetic, không nằm trong scope. UI: chân dung và HP/Qi/Stamina trên-trái; minimap 220×220 px trên-phải, quest dưới nó; action bar trung tâm dưới. Camera và scale theo 10, 17, 20, không đo bằng pixel từ concept.
- Tách roof/wall/ground/prop/foliage/shadow; thử Y-sort, roof fade, nhân vật đi qua cửa/cầu; giữ navigation/collision thật.
- M1 evidence: hai actor, NPC, suối/cầu/nhà, HUD, shadow, sword wave, snapshot fixed camera; đo fps và memory thật theo 04J/04P. Không gọi ảnh này là Golden Reference khi chưa duyệt.
- Authority: 01, 04, 04A/D/E/J/K–P, 10, 12G, 17, 20.

### VR02 — Entry flow: Title, Continue, Creation, D6

![VR02 entry flow](references/concept/02_entry_flow.png)

| Khung | Ý nghĩa bố cục | Yêu cầu triển khai và state |
|---|---|---|
| TL | Main menu trên nền núi/tiên môn | New Game, Continue, Settings, Quit; Quit confirm; background trang trí không tương tác |
| TR | Ba SaveSlotCard | EMPTY, VALID, RECOVERABLE, CORRUPT, UNSUPPORTED; valid: portrait, name, realm, location, playtime, timestamp; explicit recover/delete/overwrite; không load GameSession chỉ để đọc slot |
| BL | Chọn nhân vật | đúng char_male/char_female, 1–16 ký tự tên; ảnh portrait HD; không body/hair/palette sliders; ngoại hình không ảnh hưởng chỉ số |
| BR | D6 và kết quả | 1 nút roll, animation 1.5s; ghi draft trước confirm và commit một lần; kết quả thực theo 05; retry lỗi ghi, không reroll khi restart |

Flow đúng 11: New Game → chọn slot → Act 1–2 → Creation → D6 → atomic save → wake scene. Continue → 3 card → validate → checkpoint. Không bỏ D6 khi skip. VR02 chỉ minh họa result 4, không bỏ qua nút gieo và nội dung modifier; VR14 bổ sung trạng thái slot lỗi/trống. Settings có display/audio, và keyboard/mouse focus. Authority: 05, 07, 11, 20.

### VR03 — HUD, Dialogue, Targeting, Pause

![VR03 HUD dialogue combat pause](references/concept/03_hud_dialogue.png)

| Khung | Thành phần hiển thị / state |
|---|---|
| TL | Explore: HP/Qi/stamina + portrait; minimap north-fixed, quest tracker, E khi gần đối tượng hợp lệ; safe-zone action bar giảm opacity nhưng đọc được; không enemy radar |
| TR | Dialogue bottom 25–30%, portrait NPC quan trọng, tên/text/choices; dùng chính xác node 02, E advance, first click hoàn chữ rồi next; input world khóa; ambient bubble tối đa 2 dòng |
| BL | Combat: target bar top-center chỉ khi lock, hit flash/numbers vừa đủ, cooldown overlay, range/resource errors; action buttons = LMB basic, 1–4 ability, 5–6 pill, Space dodge |
| BR | Esc pause/setting modal trên backdrop; master/music/SFX/ambience, resolution/display, subtitle speed; close top modal trước; pause timer, không leak input |

UI dựng CanvasLayer độc lập camera, Control/Container/Theme và focus; 1 modal tại thời điểm; 720p phải reflow. Thêm state death (respawn miễn phí), save indicator/retry, locked gate reason, chapter complete theo VR10 + 18, không tạo nút placeholder. Authority: 06, 12, 17, 20.

**UI01 — Sơ đồ anchor chính xác chức năng** (kích thước mockup được scale về 75% cho bố cục sơ đồ; baseline minimap trong runtime 220×220). Các giá trị là sample state, không phải default stats.

![UI01 HUD anchor contract](references/technical/UI01_hud_anchor_contract.png)

[SVG editable UI01](references/technical/UI01_hud_anchor_contract.svg). Gameplay vùng giữa thoáng; sơ đồ không yêu cầu thêm nút ngoài spec. Text tiếng Việt, bind số liệu thật; bỏ HUD level, dấu + zoom map, save/load sidebar hoặc skill/pill biểu tượng sai nếu ảnh concept tự thêm. Không mở modal trên passive HUD nếu người chơi chưa nhập lệnh.

### VR04 — Inventory, Character, Merchant, Item Atlas

![VR04 inventory equipment merchant icons](references/concept/04_inventory_merchant.png)

| Khung | Yêu cầu |
|---|---|
| TL | I: 20 slot thường (5×4 là bố cục gợi ý, count bắt buộc 20); 3 gear slot weapon/armor/accessory; quest pouch riêng, không storage tự do; tooltip tên/stat/stack; trạng thái full, equip reject, mandatory overflow |
| TR | C: portrait/profile riêng, tên/mệnh cách/realm, base/derived stats STR CON AGI INT SPR và derived 05; không điểm cộng thủ công |
| BL | Merchant: forge/pharmacy, chỉ stock và giá 20; gold, buy/sell, item name/stat, quantity, confirm; transaction errors và protected material; atomic wallet+inventory, save retry; không crafting |
| BR | Nghiên cứu tạo 10 icon riêng; dùng bảng ID 15 làm authority, không có item nào khác. Mask/silhouette rõ ở kích thước nhỏ; khung icon tách khỏi illustration |

Các item mẫu ngoài danh mục 15 trong TL/BL (cây thuốc, đá, tài liệu, v.v.), tên nhân vật/thợ rèn, level/path/sect hoặc chỉ số và giá trong concept **không thuộc demo và không được triển khai**. BR là khung đúng 10 icon cần lấy tinh thần mỹ thuật. Danh mục chính xác: wood_sword / Mộc Kiếm; iron_sword / Thiết Kiếm; cloth / Vải Y; boar_armor / Da Trư Giáp; jade_pendant / Ngọc Bội; hp_pill / Hồi Huyết Đan; qi_pill / Hồi Khí Đan; fang / Nanh Sói; hide / Da Trư; boss_core / Lang Vương Tinh Hạch. Mỗi normal stack vật phẩm vật liệu/consumable cap 20; gear 1. Không nhận diện vật phẩm bằng hình/color duy nhất. Authority: 05, 15, 17, 20.

### VR05 — Cultivation / Vạn Đạo Hệ Thống

![VR05 cultivation system](references/concept/05_cultivation_system.png)

| Khung | Yêu cầu |
|---|---|
| TL | K modal: tu vi hiện tại/100; tên Thanh Khê Dưỡng Khí Quyết; checklist mq_04, tu vi, manual, safe point, alive, no combat; disabled giải thích nếu thiếu |
| TR | Confirm → thiền 5s trên safe point, tiến trình từ runtime, cancel hợp lệ trước completion không mất tu vi; giữ camera; không thụ động farm |
| BL | H system: Mệnh cách, Tu luyện, Cơ duyên đã gặp, Quest details, Tutorial replay; không tab tương lai giả; mở từ story act 2 theo 01/02 |
| BR | Thành công: atomic consume 100, Luyện Khí tầng một, refill HP/Qi/Stamina, unlock Linh Chỉ + Ngự Kiếm Thuật + mq_05, save; notify một lần; ảnh không là gameplay frame/timing thật |

Ảnh VR05 có chữ minh họa “Luyện Khí Sơ Kỳ/Trung Kỳ”, “Luyện Khí Quyển”, “Kỳ Ngộ”, “Tầm Mạch Linh Khí”, “Chỉ Pháp/Ngự Kiếm” và một cảnh thiền kiểu sân núi: **không dùng các nhãn, realm, nhiệm vụ hoặc vị trí giả này**. Chuẩn là Phàm nhân → Luyện Khí tầng một, Thanh Khê Dưỡng Khí Quyết, Cơ duyên đã gặp, mq_04/mq_05, Linh Chỉ và Ngự Kiếm Thuật; thiền ở safe point Bãi Hoang (33,25).

Nút/modal không được tự đổi dữ liệu; hệ thống dispatch command; view nhận snapshot. Không có random failure, tribulation, skill tree, realm thêm hay flying sword traversal. Authority: 01, 02, 16, 17, 20.

### VR06 — Two fixed archetypes

![VR06 character identity](references/concept/06_character_identity.png)

- Trái: char_male, phải: char_female; turnaround, portrait và gợi ý hình dáng ở góc game. Màu và costume là concept candidate; hai actor hoàn toàn giống rule/stats.
- Giữ khuôn mặt, form tóc, lớp áo, sash, giày, silhouette thống nhất giữa front/side/back, HUD crop, 2:3 SaveSlotCard, profile illustration và gameplay actor. Không dùng sprite cho Continue. Những view do AI tạo có thể lệch chi tiết; họa sĩ cần redraw identity sheet trước khi rig.
- Reference scale theo 04/04B: actor dự kiến 192px, profile 1024×1536, pivot chân. Tách shadow; không lấy turnaround làm sheet 8 hướng hoặc animation. Duyệt đủ 8 hướng × 8 slot × 2, cộng 2 meditation slot theo 04C; gameplay anim do state machine điều khiển, không root motion.
- Authority: 04, 04B/C/I, 05, 11, 20.

### VR07 — NPC and enemies

![VR07 NPC enemies](references/concept/07_npc_enemies.png)

- Hàng NPC: A Đào (trẻ trong áo vải), Lý Bá Sơn (trưởng lão), Vương Thiết (thợ rèn, tạp dề/soot), Tôn bà bà (hiệu thuốc), Lâm Thanh Hàn (chấp sự, áo thanh nhã). Mỗi NPC có vai trò, vùng, thoại theo 02/12D. Chấp sự ở peak, không tính vào 48 dân làng.
- Hàng enemy: Thanh Lang (sói xanh xám, agile), Độc Đằng (dây leo độc đứng yên), Thiết Bì Trư (heo rừng thân dày màu sắt), Lang Vương (sói lớn có dấu linh khí hạn chế). Gameplay scale, hit, telegraph, HP/ATK không suy ra từ hình.
- Dùng chung 6 rig NPC / 40 appearance variants theo 12G; 20 named + 28 background. Quan trọng: chỉ 4 quest NPC trong làng, ambient NPC không quest marker. AI idle/patrol/work cho dân làng, enemy state theo 14; 4 hướng enemy và 5 clip thường / boss thêm summon. Không quái trong làng/peak.
- Authority: 02, 04, 12D/G, 14.

### VR08 — Thanh Khê art zones

![VR08 township looks](references/concept/08_township_art.png)

- TL: bờ Thanh Khê, cầu Vọng Khê, Thanh Y Hạng; nhà vách vá, suối, bến, giếng, đồ phơi.
- TR: cổ thụ trung tâm, từ đường/học đường, sân tập; khoảng trống làm đường chính và dummy reachable.
- BL: Thương Phố, Bách Nghệ; quán trà, hiệu thuốc, lò rèn, xưởng gốm/mộc; awning, khói, dụng cụ; merchant đúng NPC.
- BR: Bạch Ngọc, Cổ Miếu Sơn, ruộng/bến; tường cao, cổng niêm phong, miếu rêu, đất ruộng. Nam Môn dân cư và cổng Nam theo 12C; không suy ra thêm enterable house.

Ảnh là các góc tham khảo vật liệu/thẩm mỹ (nhiều khung là phối cảnh thấp/cinematic hơn 2:1), không phải gameplay camera, atlas hay một level nối liền. Dùng công thức 10 để dựng level thực; không đổi góc camera theo ảnh. Dùng 12B/12C để đặt 12 district, 31 POI, 90 công trình, 25 chunks; bố trí 48 NPC theo 12D. Phân biệt Tier A/B/C; scenery không fake prompt. Authority: 12A–I, 04D/E, 04K–P.

### TK01 — Sơ đồ tọa độ Thanh Khê cho Codex

![TK01 logical layout](references/technical/TK01_logical_layout.png)

Sơ đồ 160×160 tọa độ logical, envelope district và anchor được chép từ 12B; đường/suối chỉ biểu diễn trục xấp xỉ. [SVG editable](references/technical/TK01_logical_layout.svg). Không phải ảnh in-game isometric. Không bake làm minimap cuối; runtime minimap transform tọa độ logical theo 20 và chỉ hiện marker hợp lệ. 12B/12C là source of truth; kiểm tra đường đi thật, tránh archive (90,45), training dummy (88,52) ≤20 cell đường đi từ elder, 10s target; không thêm anchor vào save registry. Gate Đông → Trúc Lâm, Bắc → Thanh Vân Phong, Nam blocked scenery.

### VR09 — Interior cutaway / modules

![VR09 interiors and material](references/concept/09_interiors_modules.png)

- TL nhà nghỉ (giường, chiếu, chum; rest sau mq_01, không chest loot). Dải module bên phải: mái ngói/khung gỗ/sàn/tường rời; dải props dưới: chum, giỏ, đèn, sách, vải/gốm và dược liệu làm set dressing (không item/gathering mới). TR từ đường (gia phả, ban thờ). BL lò rèn (đe, bếp; không crafting). BR tiệm thuốc (tủ dược, shelves, herbs; merchant).
- Bốn interior còn lại theo 12E: quán trà (bàn/ấm), học đường (bàn/sách/missing-page clue), xưởng gốm (lò/chum và clue), cổ miếu (tượng/vật thờ/clue). Áp cùng tỷ lệ, vật liệu và tách module, không tự thêm interior playable thứ 9. Xem trực tiếp VR15 cho bốn phòng này, VR08 cho district tương ứng.
- 8 interior riêng, 8×8 đến 12×12 logical cells prototype; E door, fade, return paired, save/load outdoor checkpoint, không trap. Exterior roof fade riêng, NPC bắt buộc vẫn exterior.
- Authority: 12E/G/H, 04D/I/K/L/O.

### VR10 — Trúc Lâm, Bãi Hoang, boss, Thanh Vân Phong

![VR10 biomes boss and peak](references/concept/10_biomes_boss_peak.png)

| Khung | Dấu hiệu nghệ thuật | Logic tuyệt đối theo spec |
|---|---|---|
| TL Trúc Lâm | xanh trúc, lá khô, khe thoáng, sói và dây độc | 50×40, cp(3,20), 3 pack×2 wolf, 2 vines, portal sang waste locked until mq_03 |
| TR Bãi Hoang | đá xám, đất khô ochre, dấu chân/vết cào, boar, đá thiền an toàn | 50×50, distinct trace(12,18)/(23,25)/(32,32), 3 boar, safe point(33,25) radius1; arena không cần mở mới tới thiền |
| BL Boss | một lang vương, khoảng né rõ, warning màu danger, đá làm khung | center(43,25), radius6 logical, gate realm.qi_1; pounce/sweep/summon once at ≤50%; death reset; one core, no respawn |
| BR Peak | đường bậc núi, sương, sân thanh tịnh, chấp sự + đá thử | 30×30, stair (15,29)→(15,12), chap(15,10), stone(15,6); không quái/second boss; 2s glow + 1s crack, không root type reveal |

Hunting/peak layout và góc camera không lấy theo ảnh (VR10 thiên về concept phối cảnh; riêng telegraph minh họa không đúng shape cuối); tọa độ, pack, radius, cost, timer 06/14/18. Finale: report → peak → dialogue authorize → stone → mystery dialogue → atomic save → chapter title/credits → return. Completed Continue state có replay finale presentation only. Death modal respawn theo 07/17, không paid revive.
Authority: 06, 14, 18, 20.

**TK02 — Tọa độ map hunting + peak:** đối chiếu các anchor, group spawn, khoảng cách thiền và arena, stair path với 14/18.

![TK02 hunting/peak layout](references/technical/TK02_hunting_peak_layout.png)

[SVG editable TK02](references/technical/TK02_hunting_peak_layout.svg). Dữ liệu hình chỉ mô tả anchor, không định nghĩa collision hay terrain; kiểm thử reachability thật.

### VR11 — Skill, dodge, telegraph, meditation

![VR11 combat motion VFX](references/concept/11_combat_motion_vfx.png)

| Vị trí / concept | Contract không được đổi |
|---|---|
| Hàng 1 cột 1 / basic | White short slash, cone100°, logical 1.1 |
| Hàng 1 cột 2 / sword_wave | Jade wave, logical line range4 full width0.7 |
| Hàng 1 cột 3 / whirlwind | Vòng ngắn radius1.8 logical, projected 2:1 ellipse |
| Hàng 1 cột 4 / spirit_finger | Chiếu ngắn, single-target range5 |
| Hàng 2 cột 1 / sword_control | một kiếm bay; single-target range6; 15 Qi + 60 stamina, CD18; startup/active/recovery theo 06/20, one hit rồi kiếm về; không actor/pet khác |
| Hàng 2 cột 2 / dodge | Vệt ngắn, tối đa1.4 tile, stamina20; invulnerability theo 06 |
| Hàng 2 cột 3 / telegraph | Danger outline riêng, boss pounce/sweep/summon theo 14; project từ chính logical geometry 06, hình art không quyết định damage |
| Hàng 2 cột 4 / meditation | Làn Qi nhỏ, animation 5s/cancel; không nổ toàn màn |

Đá đích trong khung Ngự Kiếm chỉ là vật tạo bố cục minh họa; runtime phải có enemy target hợp lệ, không mở kỹ năng phá đá/cây. Vùng warning trước mặt sói là study màu/viền, không phải pounce/sweep cuối.

VFX visual-only, tách particle/proxy khỏi hitbox và collision. Mỗi action combat gồm pose startup→active→recovery, giữ feet pivot, 8 directions; no root motion; 04C/06 là authority về action slots, thời gian và cleanup death/zone. Board không sprite sheet sản xuất và không định nghĩa frame count. Gợi ý skill icon silhouette: crescent jade, swirl, finger bolt, single sword; đúng 4 ability icons. Thêm basic hit/loot/pill/boss warning/breakthrough feedback trong 04. Authority: 04C/F, 06, 13, 14, 16, 20.

**CB01 — Hình học combat chính xác hơn artwork:** vẽ cùng shape ở logical và projected space theo 06/10. Vòng tầm 5/6 chỉ là kiểm tra single-target, không AoE. Boss warning minh họa trong VR10/11 không thay pounce radius1.2, rear/side sweep 240° radius2; summon không damage.

![CB01 geometry](references/technical/CB01_logical_combat_geometry.png)

[SVG editable CB01](references/technical/CB01_logical_combat_geometry.svg). Hình học được normalize từng panel; không đo kích thước giữa các panel, luôn áp dụng phép chiếu/inverse thật. Origin actual và target validation theo 06/20.

### VR12 — Opening motion comic

![VR12 cinematic storyboard](references/concept/12_cinematic_storyboard.png)

Sáu key illustration concept (3 cột × 2 hàng, đọc trái sang phải rồi xuống dưới): chính–tà đối đầu trên thiên không; pháp khí nứt; người hiện đại/khe nứt; mảnh pháp khí liên kết/hệ thống; motif chuyển sang creation D6; tỉnh bên suối Thanh Khê. Nhân vật thức tỉnh phải khớp archetype chọn hoặc góc tránh lộ identity không phù hợp. D6 thật là UI interactive 11, không xảy ra bằng render cinematic. Chỉ dùng 6 key illustration theo 02/04H; panel là nhịp hình ảnh, không đổi thứ tự act/thoại/thời gian gốc. Tách layer tiền/trung/hậu cảnh để pan/zoom, phụ đề chính xác 02, skip idempotent. Finale peak và mystery theo VR10 + 18; không reveal linh căn hoặc phe thiện ác. Không dùng hình miễn duyệt làm source loading game.

### VR13 — Directional animation key poses (bổ sung)

![VR13 animation key poses](references/concept/13_animation_pose_study.png)

- Tấm pose study theo nhân vật mẫu char_male; dùng cùng style cho char_female. Hàng trên là ý tưởng 8 hướng screen-relative, hàng dưới các pose chức năng: idle, locomotion, attack, dodge, hit, death, cast, meditation. Hình có thể sai hướng/pose/identity; enumerate 8 directions bằng thuật toán 10 và 04C, không dựa số nhân vật trong ảnh.
- Animation slot thứ tám sword_control là cast riêng hoặc reuse có duyệt, kèm kiếm proxy bay và quay về theo 20/VR11. Nếu ảnh có kiếm trong bao và kiếm bay đồng thời, đó chỉ là pose study; runtime hiển thị một kiếm theo lifecycle visual, không nhân đôi vũ khí. Meditation thêm 2 slot fixed-direction (mỗi archetype một); không phải slot trong 128. Kiểm tra pivot và silhouette 8 hướng, startup/active/recovery do 06/20; không tự định nghĩa frame count từ ảnh.
- Authority 04B/C, 06, 10, 20. Đây là pose/turnaround reference, không dùng làm animation atlas hay runtime sprite.

### VR14 — Terminal states và phản hồi lỗi

![VR14 terminal UI states](references/concept/14_ui_terminal_states.png)

| Khung | Contract UI |
|---|---|
| TL | SaveSlotCard variants; luôn chính xác 3 slot độc lập. EMPTY có New Game; VALID có metadata; RECOVERABLE chỉ recover khi backup hợp lệ; CORRUPT hoặc UNSUPPORTED giải thích và các thao tác explicit theo 07/20. Không silent overwrite. |
| TR | Death overlay, respawn miễn phí với checkpoint 07; HUD/modal được đóng phù hợp; không paid revive. |
| BL | Save failed: retry, không chuyển scene hoặc phát thưởng/commits lần 2; confirm overwrite và delete tách riêng. Text/status thật theo runtime. |
| BR | Chapter complete “HẾT CHƯƠNG 1 — Con đường cầu đạo chỉ vừa bắt đầu”; lưu chapter complete trước fade, credits attribution, return title; không Chapter 2 hoặc gameplay giả. |

Authority: 07, 11, 17, 18, 20. UI tiếng Việt và chức năng lấy từ spec. Không copy literal tên mẫu, mục Cấp 12, địa danh Thôn Thanh Trúc, portraits sai identity hoặc button phát sinh; không có level system hoặc địa danh đó trong demo.

### VR15 — Nội thất còn lại (12E coverage)

![VR15 tea house academy pottery shrine](references/concept/15_remaining_interiors.png)

| Khung | Interior ID | Chức năng và giới hạn |
|---|---|---|
| TL | int_tea | Bàn, ghế, ấm nước; lời ambient/lore. Không merchant thứ ba. |
| TR | int_academy | Bàn học và sách; disc_book missing-page clue theo 12F. |
| BL | int_pottery | Lò nung, gốm, dấu hoa văn; disc_pottery, không crafting. |
| BR | int_shrine | Tượng mất mặt, hương, rêu; disc_statue, không loot/truyền thừa. |

Dùng VR09 + VR15 cho đủ 8 interior trong 12E; mẫu 8×8–12×12 cells, entry E/fade/return và state theo spec. Không suy ra tường/collision từ concept, không tạo 9th interior hoặc loot giấu. Tất cả mandatory NPC vẫn exterior. Reference art phải tách ground, wall, props/roof, không bake nguyên diorama thành texture.
Authority: 12E/F/G/H, 04D/K/O.

## D. Reference coverage và kiểm soát bàn giao

| Nhóm triển khai | Reference | File thẩm quyền |
|---|---|---|
| M0 setup / import | VR01, VR06, VR09, sơ đồ 04K–P sẵn có | 03, 04I, 09 |
| M1 iso prototype / art benchmark | VR01, VR06, VR08, VR09, VR11, VR13, TK01 | 04, 04A–P, 10, 12G |
| M2 runtime / save / inventory core | VR02, VR03, VR04, VR05, VR14 | 03, 05, 07, 10A, 15, 20 |
| M3 menu / NPC quest/dialogue | VR02, VR03, VR06, VR07, VR12, VR14 | 02, 11, 12, 20 |
| M4, M4G combat/AI | VR03, VR07, VR10, VR11, VR13, CB01 | 06, 13, 14, 19, 20 |
| M5 character/inventory/shop/UI/cultivation | VR03, VR04, VR05, UI01 | 15, 16, 17, 20 |
| M6 world/finale/content | VR01, VR07, VR08, VR09, VR10, VR12, VR14, VR15, TK01, TK02 | 12A–I, 14, 18 |
| M7 QA/release | all + screenshot evidence | 08, 19 |

Mỗi task triển khai sau approval phải ghi: spec authority, reference ID, phần hình ảnh đang dùng, trạng thái dữ liệu UI tương ứng, phần artwork cần sản xuất/tách lớp, acceptance/test log, screenshot actual tại 1080p và 720p nếu UI, crop chi tiết texture nếu art. Nếu không thể thực hiện hình ảnh chất lượng tương đương bằng nguồn hiện có, báo blocker và yêu cầu owner duyệt asset pipeline; không thay concept bằng hình kém chất lượng rồi tuyên bố đạt.

**Các ảnh bổ sung chưa được duyệt, không phải tài sản runtime.** Chi tiết costume, viền UI, bố cục và màu sắc mới là đề xuất minh họa cần owner review. Các yêu cầu không được minh họa từng trạng thái (ví dụ mọi lỗi save, mọi hướng animation, toàn bộ nội thất/POI, tất cả frame và atlas) vẫn cần sản xuất/thiết kế sau khi phê duyệt theo contract gốc.
