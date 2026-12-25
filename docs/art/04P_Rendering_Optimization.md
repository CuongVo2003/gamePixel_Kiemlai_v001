# 04P — Rendering Optimization

Status: REVIEW CANDIDATE; technical baseline pending M1 validation.

## Objective
HD hand-painted 2.5D, warm key/cool fill, painterly shadows and spatial depth; preserve fixed isometric camera and existing gameplay scope.

## Visual reference
![Annotated technical study](references/ref_texture_optimization.png)

Reference is an original procedural illustration, not production art or a Golden Reference. Read labels and compare properties, not copy pixels.

## Budget and measurement
Reference PC i5-10400F/RX 5600 XT/16GB, 1920x1080, 60 FPS target. Proposed p95 frame time <=16.7 ms; measure actual renderer, build, GPU memory and frame time in M1/M6/M7. Uncompressed RGBA8 bytes = width*height*4; 2048² = 16 MiB, full mip chain ~21.3 MiB; three such maps ~64 MiB with mips. Disk PNG size is not GPU residency. Compression format and actual residency must be measured.
## Import and runtime
Use linear filtering for HD art; test mipmaps under minification. Atlas padding/extrusion baseline 4 px, increase for mip bleed; validate at all used zooms. Proposed atlas maximum 2048 initially, 4096 only after benchmark. Keep portraits separate from world atlas. Group by material and zone; avoid unnecessary unique shader materials, overlapping transparent layers and excessive lights. Load/unload by existing zone lifecycle, not a new streaming system.
## Test protocol
Same camera, route, resolution and build; warm up 30s, capture 120s, compare diffuse-only vs selective vs hero tier; record p50/p95/p99 frame time, draw calls, texture memory where available and screenshots. No invented GPU counters. If budget fails, reduce optional maps/lights, overdraw and texture sizes before lowering visual target; owner approves material tradeoffs.
## Acceptance
No visible atlas bleed, shimmer, missing texture or material identity loss. Report actual measurements and hardware; no PASS before runtime evidence.

## Dependencies / Definition of Done
04A, 04D, 04E, 04I, 04J and 04K–P as applicable; M1 prototype authorized separately under 08. Owner approves reference, material manifest, screenshots and measured feasibility before mass production. No runtime implementation or benchmark claimed here.


## Bổ sung hình tham chiếu triển khai — Review Candidate

Giữ readability khi tối ưu, không suy ra performance từ ảnh.

Xem [Visual Reference Implementation Guide](21_VISUAL_REFERENCE_IMPLEMENTATION_GUIDE.md) để đọc từng khung, yêu cầu chức năng và quy tắc xử lý sai lệch ảnh. Ảnh không phải asset runtime, không thay đổi đặc tả, không là Golden Reference đã duyệt.

**VR01 — Gameplay benchmark / street slice**

[VR01 — Gameplay benchmark / street slice](references/concept/01_gameplay_target.png)

**VR08 — Thanh Khê: diện mạo district**

[VR08 — Thanh Khê: diện mạo district](references/concept/08_township_art.png)

**VR09 — Interior / modular materials**

[VR09 — Interior / modular materials](references/concept/09_interiors_modules.png)
