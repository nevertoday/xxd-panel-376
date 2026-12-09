---
name: xxd-panel-376
description: "XXD Panel 376｜Primary Cut-Out Letters: keeps the photograph true to life and turns its core subject into a Matisse-style cut-out pop letter painting on a warm cream ground. The subject becomes a vivid single-colour silhouette with hard-edge flat colour, hand-cut organic edges, dry-brushed gouache, no inner shading and fine detail lines, pushed to full saturation from the photo's main hue. Stretching diagonally, it overlaps and threads through chunky hand-cut letters rotating through red, yellow, blue and green on a bouncing baseline, balanced by a small corner geometric symbol, slanted handwritten notes and an exclaimed title about a concrete object, action or place (simplified characters when Chinese). Outputs PNG top-bottom or left-right comparisons, design-only images, or phone/tablet/desktop/watch wallpapers, from one photo or a folder. Use when the user invokes xxd-panel-376 or asks for Matisse cut-out silhouettes or primary hand-cut lettering from a photo."
---

# XXD Panel 376

Create finished PNG artwork from the current user-supplied photograph or image directory. Read `references/original-prompt/zh-CN.md` completely immediately before every generation. That Chinese source brief is the sole creative and aesthetic authority; never summarise, translate, blend, or replace it with this file, a README, a sample, or another Panel.

Read `references/soldier-runtime.md` completely immediately before building every generation request. It is the sole family runtime contract for parameters, preference reuse, directory batches, preflight, prompt assembly, bitmap execution, output isolation, and acceptance. This Skill must not write a second art direction or a second runtime.

## Panel-specific overlay

The transformed design keeps the original photograph true to life on one half, with no added words, and turns the other half into a Matisse-style cut-out pop letter painting on a warm cream ground. Distil the photograph's core subject into one large single-colour silhouette with hard-edge flat colour, hand-cut organic edges and dry-brushed gouache, keeping it free of inner shading and marking key details with only a few fine lines. Push the subject's hue from the photograph's main colour to full saturation while rotating the chunky hand-cut letters one by one through vivid red, yellow, blue and green primaries for high-key, strongly contrasted, buoyant colour. Stretch the subject along a diagonal sandwiched between two lines of chunky letters so form overlaps and threads through type as mutual figure and ground, balanced by one small geometric symbol in the opposite corner, with the whole group held inside the type area, more headroom than footroom, and clean empty margins. Write the title in any requested language (simplified characters when Chinese) from a concrete object, action or place in the photograph as one exclaimed inner voice on a bouncing baseline, paired with short handwritten phrases slanting along the contour as if from the same scissors and pen. Reject inner shading, tonal gradients, realistic rendering, muted or dark palettes, computer-clean fonts, reflective musings, decorative filler in empty space, non-interlocking layouts, text on the photograph, and traditional Chinese characters.

These overlay rules add to `references/soldier-runtime.md`. They never replace the source brief or the family runtime contract.

Write every selected final PNG directly inside one fresh task directory under `~/Desktop/xxd/xxd-panel-376/` (or the explicit `--out` root). Use collision-safe filenames; do not create source, mode, or size subdirectories and do not generate an automatic contact sheet.

## References

- `references/soldier-runtime.md` — family runtime contract used at generation time
- `references/original-prompt/zh-CN.md` — canonical source brief used at runtime
- `references/original-prompt/README.md` — translation index and authority note
- `references/runtime-preferences.md` — safe delivery-preference reuse
- `references/sample-workflow.md` — sample-artwork maintenance only; never a runtime prerequisite
- `references/xxd-panel-376-prompt.zh-CN.md` and `.en.md` — delivery adapter notes matching the family runtime blocks
