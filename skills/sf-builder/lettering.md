# Lettering and insets

Read this when the drawing holds letters, digits or words, or when a glyph sits inside a container.

## Set lettering from the font

Every letter, digit or word in a new standalone drawing is a `shape = "text"` part ([lettering reference](../../guide/MANUAL.md#set-lettering)). Hand-drawn, traced, pasted or generated letterforms are not used. A single letter, digit or symbol inside an existing container stays a live inset (`.letter`, `.number`, `.character`).

- Use `font = "rounded"` (SF Pro Rounded) by default and `font = "mono"` (SF Mono) for binary, code and technical grids, with `grid` for equal columns. Study `a.circle`, `1.circle` and `textformat` first.
- Set `stem = "match"`. Apple's lettering stem follows the symbol's stroke, not the font weight of the same name: small letters run two or three named weights heavier than their master, and Black single glyphs are heavier than Rounded Black (the engine continues into the grade axis). So don't pick a weight by name. The static font files can't be blended, because their weights are not point-compatible. Rounded has no width or optical-size axis, so size and stem are the only controls.
- `size` is the cap height, `tracking` the drawing units after each advance, `align` is `"cap-center"` or `"baseline"`. Placement uses the font's advances, not ink boxes. Center a group optically.
- Mark a superscript or subscript with `superscript` or `subscript` (`true` or the base part's name). It is sized from its base and given a heavier stem than plain scaling, as Apple's `textformat.superscript` and `textformat.subscript` do. Place it with `right_of` and no `gap` to take the font's spacing. Check it at 17 pt.
- Check counters in Black at 17 pt.
- For a reversed label containing one counter, try size, stem and tracking first. If the bowl still pinches where it meets a stem, [fit its counter](../../guide/MANUAL.md#set-lettering) with `counter_fit`. Keep the original font shape, compare both sides of the join and confirm that the counter itself remains distinct.
- The build records the font file hash, axes and glyph ids. A fallback font, a missing glyph or an out-of-range axis fails loudly, and a missing font is unverified.
- Some glyphs cannot be built at an extreme weight: in Rounded, A, Q, s, t and 4 fail at a 272-unit Black stem, and SF Mono's lightest weight is too heavy for Ultralight lettering. Report the glyph and master. Then choose a lighter explicit `stem` for that master and disclose it as a design deviation, or change the design. Tracing or approximating the letter is not an option.

## Fit an inset

**Prefer a stable glyph when swapping cuts.** For every container, start with the outline. Subtract the rim, spine, folds and dividers before centering the inset. In a circular arrow, gauge or dashed ring, center on the ring itself and shrink the inset to clear the arrowhead instead of moving it away. Match the clearance of related SF compositions. By default, reuse the glyph, scale, optical center and internal spacing in the fill. Reverse the paint and leave the extra space empty. If either cut is tighter, adjust both together. Compare the registered pair by toggling at 17 and 20 pt in Ultralight, Regular and Black and aim for a stable apparent size and position. Small optical differences are fine when they improve balance or keep an opening clear, as in the letter on `character.book.closed`. Adjust only the weights that need it and explain the choice in the recipe. Edge attachments follow the rim. See [container measurements](../../guide/MANUAL.md#size-an-inset).

**Compensate for small insets.** Start with the filled glyph and judge its visible stroke after fitting both width and height. Thicken small symbols, letters, digits and punctuation while preserving counters. Compare M, 42, 999, a plus and a lens at 17 and 20 pt. Measure the inset in the actual exported cuts and adjust internal stems before enlarging its box. Use the native comparison and [badge measurements](../../guide/MANUAL.md#place-a-badge).
