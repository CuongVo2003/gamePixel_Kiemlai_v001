# 16 — Cultivation Progression

Vạn Đạo Tu Tiên | Chapter 01 Vertical Slice

**Status:** Review Candidate — chưa được chủ dự án sign-off. Các số liệu là baseline đề xuất.

## M5 | Dependencies 05,06,07,12,15
Realm mortal → realm.qi_1 only. Cultivation currency integer, quest rewards 10+15+35+40=100. No passive gain, no kill gain, no repeatable quest gain. Thanh Khê Dưỡng Khí Quyết unlocked by mq_04. Meditation is a deliberate breakthrough action, not grind.
## Breakthrough flow
K opens cultivation panel; requirements: mq_04 claimed, cultivation≥100, manual learned, at safe meditation point, alive, no combat. Confirm → 5s meditation animation, cancel before completion without cost → atomic consume 100, set realm.qi_1, HPmax+30 Qimax+20 ATK+3, refill HP/Qi, unlock spirit_finger, sword_control and mq_05, save. No RNG failure, tribulation or extra realms. D6 does not block breakthrough. Panel shows progress and exact missing requirements.
## Acceptance
All profiles reach 100 on main route, no duplicate cultivation, cancel safe, interrupted/invalid action rejected, reload after breakthrough preserves realm and skill, boss gate unlocks. No extra stat allocation.

Sword_control is a realm.qi_1 unlock, not a separate quest or tribulation. Refill stamina on breakthrough. Teach Qi absorption and remote sword control in the breakthrough UI.


## Bổ sung hình tham chiếu triển khai — Review Candidate

Panel tu luyện, thiền & unlock; không mở realm/skill tree khác.

Xem [Visual Reference Implementation Guide](../art/21_VISUAL_REFERENCE_IMPLEMENTATION_GUIDE.md) để đọc từng khung, yêu cầu chức năng và quy tắc xử lý sai lệch ảnh. Ảnh không phải asset runtime, không thay đổi đặc tả, không là Golden Reference đã duyệt.

**VR05 — Cultivation / meditation / H system**

![VR05 — Cultivation / meditation / H system](../art/references/concept/05_cultivation_system.png)

**VR11 — Skill / dodge / telegraph / thiền**

![VR11 — Skill / dodge / telegraph / thiền](../art/references/concept/11_combat_motion_vfx.png)
