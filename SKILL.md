---
name: xxd-panel-460
description: "XXD Panel 460｜Pastel Guide Map: keeps the photograph above and redraws the lower half as a Japanese flat line-art wayfinding illustration in pale tinted negative space, with shifted icons in a scenery band. Even outlines, flat hard-edged fills and layered silhouettes; depth is only overlap, not gradients. Hues follow the photo: a high-key pastel of low-contrast colour and warm accents, bright and clear. Sides rise around the axis, unevenly; the band runs off left, right and bottom, the top stays open. A few symbols sit in the open tint. Title and small subtitle name a place or object from the photo. A bubble above holds one short line in any language; Chinese, when used, is simplified, no musings. Outputs PNG top-bottom or left-right comparisons, design-only images, or phone/tablet/desktop/watch wallpapers, from one photo or a folder. Use when the user invokes xxd-panel-460 or asks for a pastel guide map, flat line-art wayfinding or tinted scenery band from a photo."
---

# XXD Panel 460

Create finished PNG artwork from the current user-supplied photograph or image directory. Read `references/original-prompt/zh-CN.md` completely immediately before every generation. That Chinese source brief is the sole creative and aesthetic authority; never summarise, translate, blend, or replace it with this file, a README, a sample, or another Panel.

Read `references/soldier-runtime.md` completely immediately before building every generation request. It is the sole family runtime contract for parameters, preference reuse, directory batches, preflight, prompt assembly, bitmap execution, output isolation, and acceptance. This Skill must not write a second art direction or a second runtime.

## Panel-specific overlay

The transformed design keeps the photograph in the upper half, without added words, and turns the lower half into a Japanese flat line-art wayfinding illustration in pale tinted negative space. The subject, the objects and the spatial structure are distilled into icon-like symbols and stacked, with scale shifted, into an undulating band of scenery. Contours stay one even weight, fills are hard-edged and flat with no gradients, and silhouettes layer so depth comes from overlap rather than from light and shadow. Hues follow the photograph and lock to a high-key pastel, unified in low-contrast analogous colour with warm accents, clean, translucent, bright and friendly. A valley skeleton stands high on both sides and cradles the central axis, with asymmetric weight left and right. The scenery band bleeds off the left, the right and the bottom; the top edge keeps an even margin, and the upper centre is one tinted empty field with only a few small symbols. Just above centre on the axis, one title line and a small subtitle name a place or an object from the photograph, and high up one speech bubble holds one short line of dialogue. Text may be in any language, and Chinese, when used, is in simplified characters, with no musings. Reject gradients, depth modelled by light and shadow, a dark or high-contrast palette, a symmetrical layout, a scenery band that stops inside the side or bottom edges, a crowded upper field, musings or extra blocks of text, traditional Chinese characters, and a lower half that remains a photograph.

These overlay rules add to `references/soldier-runtime.md`. They never replace the source brief or the family runtime contract.

Write every selected final PNG directly inside one fresh task directory under `~/Desktop/xxd/xxd-panel-460/` (or the explicit `--out` root). Use collision-safe filenames; do not create source, mode, or size subdirectories and do not generate an automatic contact sheet.

## References

- `references/soldier-runtime.md` — family runtime contract used at generation time
- `references/original-prompt/zh-CN.md` — canonical source brief used at runtime
- `references/original-prompt/README.md` — translation index and authority note
- `references/runtime-preferences.md` — safe delivery-preference reuse
- `references/sample-workflow.md` — sample-artwork maintenance only; never a runtime prerequisite
- `references/xxd-panel-460-prompt.zh-CN.md` and `.en.md` — delivery adapter notes matching the family runtime blocks
