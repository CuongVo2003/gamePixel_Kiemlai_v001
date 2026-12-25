# 04H — Motion comic

Status: REVIEW CANDIDATE; proposed technical baseline.

## System objective and functional requirements
Six illustrated beats from 02; war, relic, transmigration, system, creation transition, stream awakening. Warm mortal world contrasts with supernatural conflict. Do not reveal spiritual root in finale.

## Technical specification / data contract
AnimationPlayer timeline, layered textures, camera pan/zoom, subtitles, audio buses, skip idempotently commits story flags; no gameplay input during cutscene.

## Visual reference
![Original schematic](references/ref_env_depth.png)
Reference is a schematic, not finished concept art or approved Golden Reference.

## Execution pipeline
Read 04 and 08; produce a small prototype, capture evidence, review with owner, then batch only approved assets.

## Acceptance criteria / Definition of Done
Verify skip/replay, subtitle timing, no duplicate D6 roll, correct spawn and save state; storyboard approval before illustration batch.

## Dependencies and out of scope
04, 10, 12G, 17, 19, 20 as applicable. No unapproved art style changes, no pixel substitution, no mass production before gate.


## Bổ sung hình tham chiếu triển khai — Review Candidate

Storyboard opening và thiết kế vùng finale. 02/18 là authority.

Xem [Visual Reference Implementation Guide](21_VISUAL_REFERENCE_IMPLEMENTATION_GUIDE.md) để đọc từng khung, yêu cầu chức năng và quy tắc xử lý sai lệch ảnh. Ảnh không phải asset runtime, không thay đổi đặc tả, không là Golden Reference đã duyệt.

**VR12 — Storyboard 6 nhịp mở đầu**

![VR12 — Storyboard 6 nhịp mở đầu](references/concept/12_cinematic_storyboard.png)

**VR10 — Trúc Lâm / Bãi Hoang / boss / Thanh Vân Phong**

![VR10 — Trúc Lâm / Bãi Hoang / boss / Thanh Vân Phong](references/concept/10_biomes_boss_peak.png)
