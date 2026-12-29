---
name: sf-builder
description: Draw or revise a custom SF Symbol directly with the current model and the local SF Builder engine. Default for SF Giant and client artwork unless Quiver or GPT Image is requested.
---

Use an Apple silicon Mac with macOS 27 or later and full Xcode. Use the compiled `bin/sfbuilder` at the root of this repository. Follow [setup](../../guide/MANUAL.md#run) in a separate writable client workspace.

## Start here

1. Read the [shared workflow](workflow.md) whole. It is short, and it names the file to open at each later step. Open each one in full when you reach it.
2. Check the destination and existing coverage as the workflow describes.
3. Run `refs --subject "SUBJECT, ACTION AND VIEW" --board ID` to [choose the construction](workflow.md#choose-the-construction), and record the [plan](planning.md) with its independent targets before drawing or prompting.
4. Read [drawing](drawing.md) and [joins](joins.md) before writing any part. Design both edges of a separation.
5. Follow [art direction](workflow.md#art-direction). On hard originals compare distinct silhouettes within budget, then prove Black early. [Preserve the concept](workflow.md#preserve-the-concept) through the masters.
6. Use the [visual review](judging.md) before adapting the first draft and before delivery, with the [independent judge](judging.md#independent-judge) when it is available and authorized. Judge the enlarged curves and text sizes separately.
7. Finish with [delivery](delivery.md), then [install](installing.md) at the chosen destination. Apply the shared verdict and disclosure rules.

Keep the requested model and effort throughout unless the user says otherwise. Use only general category guidance after explicit opt-in. Never bring saved drawings or comments into the brief.

## Draw it yourself

Draw the original geometry yourself in TOML from the brief, user references and measured peers, even for organic subjects. Use only local tools and supplied references. Never call Quiver, GPT Image or another image generator. For a comparison, save the first recipe and render before revising it. Keep this run independent of the other artists’ outputs.

- Default to both cuts in the first draft. Follow the shared single-cut exceptions and record the choice in plan `cuts`.
- Draw [one design in two cuts](workflow.md#one-design-in-two-cuts). Start from shared geometry. Give the fill its own contour with `fill.d` or a fill-only part where a solid mass needs it. Only the masters within one cut must interpolate.
- Apply a revision requested on one cut to the other too, unless the request says otherwise. Carry over the feature, not the exact contour: the cuts may differ where each looks better for it.
- Record the plan, including `[subject]`, `[[element]]` and every `[[relation]]`, before writing any part. [Decide the inside corners](joins.md#decide-the-inside-corners) now. Protect important intersections with `[[corner]]`.
- Link before you draw: `shape = "symbol"` for every native or package part, `#N` and `contour` for one layer. Link the arrow and every other native part named in the request. Leave a linked shape intact: a crack cuts through the linked heart, it does not redraw the heart.
- **Round bends. Keep intersections sharp.** Where lines cross, branch or meet a wall, extend their inside edges to the point where they meet. This holds for perpendicular, oblique and curved strokes, even when you draw the spaces between them as holes. Bevels and facets can cut the point off. A round relief can cut past it. Follow the cleft between lobes through Black, round exposed ends independently and give each opening its own radius. [Compare any exception](judging.md#inside-corner-exceptions) against a rendered trial that changes only the listed corners.
- **Preserve the sweep.** Trace both edges away from an exterior cleft, including the mirrored side. Inspect [diagonal samples](judging.md#diagonal-samples) at text size. A vertical stub, a flattened curve or a rounded joint is no way to reduce the pixel count.
- Let `radius`, `corner_radii` or a box round corners. They are continuous, and an arc written by hand is not. Use `inner = "concentric"` for a continuous wall and `clearance` or `expand` for gaps. A separate punched opening can have its own rounded shape.
- Use few anchors. [Simplify a dense Regular draft](../../guide/MANUAL.md#simplify-a-contour) before making its weight variants. The engine also reduces finished contours across all three masters together before interpolation. Check the remaining bends and openings at text size.
- Keep a single flowing run smooth. Declare its deliberate vertices with `sharp` and a deliberate bend or wave with `[[allow]]`. Set `smooth = "curvature"` on organic runs that must also flow in curvature (not on `continuous` boxes) and read the comb before the Black pass.
- A stroke keeps one width. For a shape that really narrows (horn, claw, flame, swirl, brush tip), [draw it with `taper`](drawing.md#choose-the-stroke) on one centerline. Never hand-draw the two sides of a taper.
- [Set letters](lettering.md) with `shape = "text"` and take [arrowheads](arrows.md) from the native families or `shape = "arrowhead"`.
- [Size the whole symbol](planning.md#size-the-whole-symbol) against three Apple neighbors at 17 and 20 pt. Plan each Small master's ink width and height. Either axis in either cut above global P95 needs a peer-based reason. Above P99, [test a genuinely more compact construction blind](judging.md#resolve-a-finding). Prefer it on a tie. An excess over the lodge width or the non-script height maximum blocks delivery unless the user explicitly authorizes that exact exception.
- For a pinch, consider a local redraw that keeps the gesture. Combine it as needed with simplification, a consistent lighter stroke supported by peers or modest growth along the tight axis.
- Plan visible width and height at each weight. Grow from Ultralight to Black as the plain circle and square do, and more only where the Black gaps and details need it, up to the cap. Read the [weight growth](drawing.md#check-weight-growth) of every exported cut.

Keep the first render available to judge revisions. Unless the user explicitly requested a draft first, complete the shared three-master build, native review, template validation and corrections in this run. Use the shared verdict and disclose optical exceptions with the SVGs and proofs. Show a new drawing on a first-pass [review sheet](../../guide/MANUAL.md#draw-a-review-sheet) and use an iteration sheet only for a revision the user asked for. Changes that only you or a judge asked for stay on a first-pass sheet.
