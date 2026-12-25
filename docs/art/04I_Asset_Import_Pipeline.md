# 04I — Asset lifecycle

Status: REVIEW CANDIDATE; proposed technical baseline.

## System objective and functional requirements
Keep editable source outside runtime assets; import approved PNG/WebP as appropriate; linear filtering, test mipmaps and atlas padding. Record license, author/tool, source hash, pivot, scale, status and reviewer. References are not runtime assets.

## Technical specification / data contract
AssetManifest fields asset_id, path, source, license, hash, pivot, dimensions, status, owner. Godot import settings versioned; validate missing references and duplicate IDs.

## Visual reference
![Original schematic](references/ref_character.png)
Reference is a schematic, not finished concept art or approved Golden Reference.

## Execution pipeline
Read 04 and 08; produce a small prototype, capture evidence, review with owner, then batch only approved assets.

## Acceptance criteria / Definition of Done
Clean import, no missing textures, alpha fringes or atlas bleed; license evidence and assigned producer before batch.

## Dependencies and out of scope
04, 10, 12G, 17, 19, 20 as applicable. No unapproved art style changes, no pixel substitution, no mass production before gate.


## Bổ sung hình tham chiếu triển khai — Review Candidate

Các board dùng làm reference tạo asset riêng, không phải atlas/sprite/texture import.

Xem [Visual Reference Implementation Guide](21_VISUAL_REFERENCE_IMPLEMENTATION_GUIDE.md) để đọc từng khung, yêu cầu chức năng và quy tắc xử lý sai lệch ảnh. Ảnh không phải asset runtime, không thay đổi đặc tả, không là Golden Reference đã duyệt.

**VR06 — Hai archetype cố định / turnaround / portrait**

[VR06 — Hai archetype cố định / turnaround / portrait](references/concept/06_character_identity.png)

**VR09 — Interior / modular materials**

[VR09 — Interior / modular materials](references/concept/09_interiors_modules.png)

**VR11 — Skill / dodge / telegraph / thiền**

[VR11 — Skill / dodge / telegraph / thiền](references/concept/11_combat_motion_vfx.png)
