# Draw the geometry

Read this with [joins.md](joins.md) before writing any part.

**Contents:** [Choose the stroke](#choose-the-stroke) · [Relieve a crowded detail](#relieve-a-crowded-detail) · [Build the paths](#build-the-paths) · [Check the turns](#check-the-turns) · [Link native shapes](#link-native-shapes) · [Check weight growth](#check-weight-growth) · [Keep a family and its cuts together](#keep-a-family-and-its-cuts-together) · [Color and motion](#color-and-motion)

## Choose the stroke

**Choose the main stroke first.** Compare the same scale and weight at a common point size. Use a supported wall measurement from comparable features in drawing units and check the ink and openings by eye. A weak measurement, solid detail or counter is a poor stroke target. Stroke width does not follow from a fixed percentage of glyph height. Start from the [Small defaults and animal widths](../../guide/MANUAL.md#draw-a-centered-stroke). In a visual prompt describe the matching peer and feature; give absolute widths only in an established coordinate system, such as a supplied base SVG. Name a peer on a specific stroke only when that wall really governs the feature, and explain a departure from the guide independently. A close numerical match to an unrelated symbol has no design value. Check short ticks and tapered tips at text size. Keep a purposeful taper, but investigate a run that remains thin even at its thick end. Compare its ink width and height with the original and the peers at each weight.

**Keep ordinary strokes even.** Follow both sides through long bends and repeated parts. Check Ultralight separately. A stroke keeps one width. A width that changes along a rim, a band or a gap is a special case: draw it on purpose and record the reason with `[[allow]] kind = "width"` (or `"spacing"`). `stroke_exception` does not excuse it. Reserve taper for a visible purpose, such as a narrowing tip. A taper is deliberate when the thing itself narrows there (a chopstick, claw, horn, blade, flame or brush tip) or when the line is a crease or fold that fades into a surface (a drape fold, a wrinkle). It is a defect on a wall that outlines a form (an ear's rim, a finger, a band between two edges meant to run parallel) and wherever the width changes because two edges were drawn separately. The reason must name the thin end and what it depicts. "Matches the reference" or "fits the space" is no reason: redraw it even. For a substantial departure test a genuinely more uniform construction. Check the smallest opening in Black before deciding whether a secondary part should stay solid across the weights.

**Draw a deliberate taper with `taper`.** For a horn, claw, flame or brush tip, give the part one smooth centerline, `stroke = "default"` and `taper = { start = [2.4, 1.4, 1.05], end = [0.6, 0.45, 0.36] }`, in multiples of the stroke. It keeps both sides mirrored about the line, rounds the ends and needs no `[[allow]]`. The thin end must be 60% of the thick one or less. If that is too much contrast, the stroke should be even.

**Prefer a centerline for ordinary runs.** Use `stroke = "default"`. A closed centerline gives a parallel outline and a matching solid face. An open run has round caps. Use `paint = "reverse"` for the same detail cut out of a fill. Use [individual corner radii](../../guide/MANUAL.md#draw-a-centered-stroke) to round before expansion. Imported, expanded, masked and boolean paths have the same obligations.

**Keep exceptions local.** A recipe's `stroke_exception` or `optical` explains construction only. Check each part in `bands` and the assembled `sections`. Empty bands can be right for a solid accent or intact linked contour. An unmeasured stroke needs a named run. A minimum rim proves little about the main pen. A perfectly uniform 79-unit Regular run still needs investigation against 130–144 and its reference. If a supplied exterior must stay fixed, try `wall` to derive its counter and retain both-direction checks.

## Relieve a crowded detail

**When a detail crowds the drawing**, first consider reshaping that detail while keeping the planned size and stroke. For example, spread the sides of a dolphin's tail where it narrows into the flukes. Does the opening survive in Black at 17 pt? Does the tail still have the same sweep and taper? Preserve the features that identify the subject and leave protected geometry intact.

Choose or combine the changes that best preserve that character. Move details apart, simplify a secondary feature, use a thinner main stroke consistently across the affected weight (especially Black) when measured peers support it, or allow modest [growth](#check-weight-growth) along the crowded axis if the symbol still fits beside its peers. Extra growth is optional. Compare both cuts at 17 and 20 pt, check intermediate weights and explain the trade-off when resolving a finding.

**Test small rings in place.** When keeping a hole needs a much thinner wall, compare solid ink before enlarging the part. Close only that opening and matching siblings. Keep the stance, outside diameter, placement and fill fixed. Protect holes that convey function or identity.

## Build the paths

**Construct before you draw by hand.** Use an engine stroke for a band, `wall` or `inner = "concentric"` for its counter, and arcs of one shared ellipse for repeated rims and seams, moved along the axis. A raw path is for a silhouette the primitives cannot make. The [`finish` check](../../guide/MANUAL.md#check-the-finish) names the primitive where a raw path stands in for one.

**Compose one drawing.** Let the parts overlap, hold or continue each other, as the subject does. Two shapes placed side by side are rarely a symbol.

**Keep cutouts open at the edge.** Run a divider a little past the ink so the last antialiased pixel clears. SF Builder [trims the invisible ends](../../guide/MANUAL.md#avoid-doubled-opacity) where the opening stays intact through the weights. A balanced overhang can stay. If an end would move the compiled frame, the build names it. Close that end flat just past the painted edge, keeping the divider's full width there. Simply shortening a round cap can pinch the opening. Check [centered frames](judging.md#centered-frames) before delivery.

**Counter-scale a scaled part.** `scale` shrinks the pen too. Divide the part's `stroke`, `wall` or drawn rim by the scale, so that it lands on the weight's own width.

**Draw one representative.** Keep the chosen `--recipes` directory on build, review and check commands. For a new standalone drawing, author the contours in TOML. A renamed reference, emoji, bitmap or unrelated drawing is no substitute. Reuse a family and named components where possible. Record the peers and defining cue. Design the tightest Black cross-section early. Retain true openings in the fill. Declare expected parts and holes per cut. Before drawing siblings, put their shared part in one family or component file and declare `[family]`.

**Start with the underlying shape.** If a feature suggests a circle or another familiar shape, try building it from that shape first. Carry its curve through joins and overlaps, refining it by eye.

**Keep the paths editable.** Place anchors at extrema, corners and changes of direction. Try [`simplify --path`](../../guide/MANUAL.md#simplify-a-contour) on a dense original contour before adapting Regular. When all three masters exist, pass them together. Keep linked shapes intact. Every build also removes redundant points introduced by stroke expansion and easing. Inspect the inner and outer curves, joins, caps and gaps through the weights. Keep an extra point where it protects the shape.

**When the design shows eyes, use solid dots.** Keep eyeless peers eyeless unless the user asks otherwise. Use one solid `oval` with `paint = "reverse"` for a dark dot in the outline and a circular knockout in the fill. Omit `stroke` and `wall` on the eye and give it a `stroke_exception` when using a shared width. Reject hollow rings and highlights. When the outline pushes the eye away from the muzzle, use `fill.x` and `fill.y` on the same dot. If a Black ear fills in, open its base and adjust the outline tip independently.

## Check the turns

Inspect both sides of tight returns and the closure. A continuous curve can still have an unwanted dip. Look at the comb: `sfbuilder contours NAME --recipes DIR` writes `work/contours/NAME/NAME.comb.png`. Keep the fewest subdivisions that preserve the shape and pass these checks.

- **Rounded corners.** Round with a box, `radius` or `corner_radii`, which draw Apple's continuous corner, and leave the part at the default policy. An arc written by hand in `d` stays circular. Apple's corners join their straights with G1 and an eased onset: curvature at the tangent point is about 0.25–0.5 of the mid-corner peak. So G2 everywhere is not the rule, and an endpoint G2 check is no proof of a good curve. A corner whose curvature is zero at the join and full a few units later passes it and still reads as a circle with a step.
- **Organic runs.** Declare `smooth = "curvature"` on a run meant to flow, such as a closed organic stroke or an S-curve. Tangent breaks, curvature jumps and reversals, an abrupt start (curvature at a line join above 0.2 of the peak) and a circle-like step then fail on the visible ink, at every weight and after export. Inflections, ripples and flat spots stay review items, because a designed waist or flattened base can be right. A `continuous` box would fail as abrupt under this setting, and `radius` and `corner_radii` draw plain arcs under it.
- **Closed strokes.** Use `ease_curvature = true` for a gentler transition. It is judged like `curvature`. With deliberate corners on the same stroke add `smooth = "corners"`: the corners keep their breaks and the smooth joins are still judged.
- **Joined strokes.** Strokes that should read as one line start tangentially inside each other. A stroke ending in a T keeps its cap hidden inside the wall.
- **Undeclared.** A hand-written `path` or `spline` is judged for its curvature without a declaration: a curve that suddenly bends five times tighter (`jump`) and a large corner written by hand as a plain arc (`abrupt`) ask for review. A tangent break fails. A tight S-bend, a reversed lobe and a circle-like step on a rounded-rectangle corner ask for review. Flat spots, ripples and short straights are information. On a `corners` part a 15–30° break beside a curve asks for review and a smaller one is information.

Record a deliberate wiggle or kink with `[[allow]]` and a reason.

## Link native shapes

**Reuse catalog shapes.** Choose only public system symbols and SF Giant artwork. If a shape already exists as an SF Symbol or in the SF Giant catalog, link it by default with `shape = "symbol"` instead of drawing a new one. Redraw it only when the user asks. A heart inset uses `heart.fill`.

Inspect `refs custom:egg custom:egg.fill`, then use `symbol = "egg"` and `fill.symbol = "egg.fill"`. A bare name prefers SF Giant’s artwork when both catalogs have that cut. Use `custom:NAME` for SF Giant alone or `system:NAME` for a public system symbol alone. Repeat the prefix on the fill and in `--require-base` when you need that source. All three Small masters must be present.

A recipe cannot link its own installed outline, fill or inverse, even for a single layer. When overriding a public system symbol, use `system:NAME` to link the original.

- **Every native symbol named in the request is linked.** The review splits the name into its ideas at `and`, `on` and `with` and flags each native piece that no part links: `globe` and `book` in `globe.and.book`, `cloud.moon` in `cloud.moon.hail`, an arrow name. Record a deliberate redraw on its element with `native = "globe"` and `redrawn = "why"`.
- **Leave a linked shape intact.** Move, turn, flip or resize it, and cut it with separate masks or marks. A crack cuts through the linked heart; it does not redraw the heart. Change its geometry only when it is resized and its weights need adjusting, or for a minor tweak the composition cannot do without, and record why in `redrawn`. A changed shape loses its control, so its defects are yours.
- **Take one layer or contour.** Use `bee#0` or `custom:bee#0` for the first SVG path, and `bee.fill#0` for its fill counterpart. Use `#monoN` for all paths in monochrome layer N. The plus badge links `folder.badge.plus#1`, `#2` and `#3` for Apple's ring, disc and plus. Select one contour with `contour = K`.
- **Prefer the version Apple drew at that size.** A scaled-down standalone glyph thins its strokes, so use a badge's own plus or the plus inside `plus.square.fill`.

**Use the actual base.** For an eligible derivative, [link the local masters](../../guide/MANUAL.md#use-an-existing-sf-base) with `shape = "symbol"`. Load each cut independently. Preserve the original silhouette, holes, corners and interior lines. Use a separate layer for the modifier or mask. Compare against all three original contours with translation only unless a repeated or inserted component needs a documented uniform scale. For two overlapping objects, build the whole object behind the front one. Keep the rear silhouette complete. Omit a rear divider if it doubles the front rim, as in `folder.on.folder`. The outline meets the front rim. The fill clears it by the measured peer gap. Offset the rear far enough that the fill shows a solid slab of it above and beside the front, as in `rectangle.fill.on.rectangle.fill`, not a hairline.

**Enforce the chosen base.** Decide the required names before looking at any candidate. Keep live compositions live.

- For a cloud with a bird, use `refs cloud bird cloud.rain --board cloud.bird`, link `cloud` and `cloud.fill` and reuse the eligible bird cut separately. For an aged book, link `book.closed` and `book.closed.fill` and add wear with separate marks or masks.
- Include `--require-base cloud` or `--require-base book.closed` on every build, check and review of the respective derivative, and repeat the flag for each additional full-size base. It checks the resolved link, including per-weight overrides. Use `--require-base NAME:OTHER` for a different fill source. Keep the requirement even when it blocks a pass.
- Inspect the rendered overlap too, since a later mask can hide a valid link.

**When the base itself fails a raster check.** A failure inside the linked base's own hairlines is Apple's geometry. The matched-base exemption applies only while the composition keeps the base's ink bounds.

- When an added part changes those bounds, report the failure as inherited and leave it open. Keep the base and the symbol where they are. Change the added part only where that is a better design anyway.
- When two unmodified linked parts fail only together (one's hairline and the other's narrow gap merging at Ultralight 17 pt @2x), report an open technical failure with its witnesses and propose the smallest alternative: another native part, a placement or a cut. Leave a required base unaltered.
- A fill gap at the rule that closes there is no such failure. The review reports it as `gap_limited` information, as Apple's own gaps close at that size. Keep it at 60 at Ultralight.

## Check weight growth

Try reshaping a crowded feature, moving details apart or simplification before changing scale. Compare a consistently thinner main stroke with the same feature in native peers. Only consider modest growth on the tight axis within the growth cap and overall size limits. Keep the defining gesture.

**Plan growth from the circle and square.** A symbol should keep its size beside its neighbors at every weight. Apple's own growth scatters widely: `duffle.bag` is 21% wider than the circle in Ultralight and 57% wider in Black. A new drawing does better. Before drawing, note the Ultralight, Regular and Black visible width and height of the closest native peer (`refs` prints them), then plan three things.

- **The base.** Black grows as the plain circle and square do, 12.8% and 13.5% larger than Ultralight, about 190 units on each axis. Start there.
- **The floor.** No dimension grows less than the circle, except the long side of a wide or tall symbol, which may hold back as the width of Apple's `rectangle` does.
- **The cap.** Grow past the base only where a Black gap, opening or detail needs the room, on the axis that crosses the tight spot, up to 24% in width or 21% in height, the upper quartile of Apple's symbols. The cap is counted against a dimension no smaller than the circle (1525 units in Ultralight), because the stroke adds the same units to any dimension. A short or thin dimension may gain as many units as a circle-sized one at the cap: 366 in width and 320 in height.

A derivative of a native base keeps that base's bounds. A fixed frame can hide a shrinking silhouette where its corners round off. Get the growth from the drawing, not from stretched paths or moved margins.

**Read the check.** Every review measures each delivered cut's visible monochrome ink after masks, without side bearings, at the three masters and Apple's shipped weights, and compares it with the native study for its aspect group (tall, compact or wide at Regular). `growth.measured` lists the sizes and the Ultralight→Regular, Regular→Black and net ratios per axis.

| Finding | Meaning | Kind |
|---|---|---|
| `growth.shrinks` | A dimension shrinks as weight grows, at either step or between two shipped weights | Design deviation, fixed in the drawing |
| `growth.fixed` | A dimension stays fixed | Design deviation, fixed in the drawing |
| `growth.below_base` | A dimension grows less than the circle. The long side of a wide or tall symbol is only noted | Design deviation, fixed in the drawing |
| `growth.cap` | A dimension grows past the cap | Design deviation, fixed in the drawing |
| `growth.spare` | Black grows more than the square while its narrowest gap, opening or bay would still clear the default gap at the square's growth. Draw Black smaller, or name the detail that needs the room | Review item |
| `growth.room` | Black is out of room (parts closer than the default gap, an opening that lost its reference disk or a relaxed limit) while a dimension is still under the cap. Inspect the opening and consider the local changes above. Grow only along an axis that helps | Review item |
| `growth.exempt` | The cut is one native symbol linked whole and keeps Apple's growth | Information |

For a quick look at any exported cut: `sfbuilder growth path/NAME.svg path/NAME.fill.svg` (`--json` for a batch).

**Record an exception locally.** Fix unintended drift in the construction. Only three kinds of drawing keep a dimension outside the floor and the cap: fixed artwork such as a logo (`artwork`), a glyph set like type that keeps the text's height (`text`), and a part or frame that keeps Apple's measured size (`native`). Record `[[growth]]` in the plan with `axis` (`width` or `height`), `cut` (`outline`, `fill` or `both`), `kind` and a `reason`. Resolve crowding within the bounds. The exception covers that axis in that cut only; the other axis and cut are still checked, and an exception that matches nothing is unverified. Report the measured sizes, peer and reason with the delivery.

## Keep a family and its cuts together

**Compare family members together.** Check shared axes, frames, proportions, arrows and directions against the same peer. Compare both directions of a transition and both cuts whenever one changes, on light and dark backgrounds, especially at the heaviest weight.

**Carry a revision to both cuts.** A revision requested on one cut applies to the other unless the request says otherwise: a notch, an ear or a foot added to the fill belongs in the outline too. The cuts need not be exact inverses. As in Apple's hare, eyes move to stay centered and legs shift. Keep a near inverse where it looks right in both. Where it doesn't, let the shapes differ so that each cut looks its best, and record why when the review asks.

## Color and motion

**Color the layers.** Set `color` and `role` on every new drawing without being asked, following the [color rules](../../guide/MANUAL.md#choose-a-color-for-each-part): tint for interface glyphs and subjects without a particular color, a meaning color on a status mark, and one characteristic hue for a subject people associate with a color. Check `native/colors.png`: each colored part must read at text size in both appearances, hierarchical must show the identifying part strongest, palette must separate the parts you meant, and tint parts must take the accent color. `roles.png` shows the same modes at 96 pt.

**Plan the animation.** Set `motion` on every new drawing, and `rotate`, `pulse` or `variable` where they apply, without being asked. First run `sfbuilder refs NAME...` on three or four of the nearest Apple symbols and copy their split, order and roles unless your subject differs. Follow the [motion rules](../../guide/MANUAL.md#choose-motion-groups): a single object moves whole, an addition moves first, a sequence numbers its steps, a rotor spins about its hub and a clearance keeps its part's group. In `native/motion.png` only the rotor may move, about its hub, and variable layers must dim at 0.
