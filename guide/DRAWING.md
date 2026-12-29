# Drawing in the Small grid

Use this guide to set a first pass. Read [the family notes](FAMILIES.md) before choosing dimensions. **Project rules** come from the Glyphs notes. **Measurements** come from these exports. **Judgment** describes a design choice for the next drawing. None of the numeric appearance targets is an Apple import condition. Native measurements of corners, nested frames, joins, doubled paint, lettering, arrows and shipped weights are in [§7](#7-native-measurements); composition measurements are in [the family notes](FAMILIES.md#composition-measurements).

## 1. Choose the neighbors before the box

1. Search the current catalog, including names for the action, object, container, viewing angle and synonyms. Check existing states, regional variants and badges. A missing literal filename is weak evidence of a missing concept.
2. If a suitable base exists, check its customization status in SF Symbols. For an eligible variation, start from that base's three masters. Preserve the parts people already recognize, including stance, wheel centers, roof pitch, negative space and advance. A new action can justify reducing or shifting the base to accommodate a companion. Check the closest existing compound first. See [Apple's guidance on customization](https://developer.apple.com/design/human-interface-guidelines/sf-symbols).
3. For a new silhouette choose three to five peers. Give each a job. One sets visual scale and posture, one settles construction and corner language, one sets the detail budget, one demonstrates the fill or overlap. Prefer a related family over a global average. An unrelated reference may explain what a subject is. Keep measurements, path construction, weights and color decisions grounded in the SF peers.
4. Write down what must survive at text size. Pick one silhouette cue and one or two interior cues. Lose decoration first. If the two variants would communicate the same state or collapse into the same mark, check whether a single cut is customary.

**Choose the simplest head-on view.** Start with an exact front, side or top view. Pick the one that shows the defining features with the fewest overlaps. Try the spider from above so all eight legs separate, the snail and teapot in profile, and the paper bag straight on. For the bag, keep the folded top level and show the bottom folds on the front face. Drop the angled side panel even if the reference shows it. Keep the same viewpoint in outline and fill and across weights.

Use depth when it carries meaning. A cube needs more than one face to read as a cube. For an object like a drone, check the native drawing and ask what information would disappear if it were flattened. If a flat silhouette at text size already identifies the object, leave out the foreshortening, receding edges and decorative tilt. Treat this as artistic judgment, not an import rule.

**Decide whether symmetry is part of the idea.** For left/right symmetry, draw one side and reflect it across a vertical axis. For top/bottom, use a horizontal axis. For both, start from a quadrant. Reflect the handles as well as the nodes and restore winding. Check that a join on the axis has no flat, point or bump unless intended. Record the choice for each variant, including deliberately asymmetric work. See [Declare symmetry](OPTICAL.md#declare-symmetry).

## 2. Place the drawing

Keep **1600** as the project's Glyphs working font size. The **20.48** factor maps one local Small SVG unit to drawing units. The parent artboard is a layout for many variants. Its 3300 × 2200 size is unrelated to a glyph box. At the 100-point export scale, 100 local units correspond to 2048 drawing units. This does not impose a 1600-wide square or imply a change to the font's UPM.

For the translation-only matrices in these files, let `tx, ty` be the master translation. Let `L, R` be the two guide x positions on the artboard and `B, C` the baseline and capline y positions. With Glyphs x measured from the left guide and y measured upward from the baseline, use

```text
X = (tx + local_x − L) × 20.48         local_x = X / 20.48 + L − tx
Y = (B − ty − local_y) × 20.48         local_y = B − ty − Y / 20.48
advance = (R − L) × 20.48
left bearing = min(X)                 right bearing = advance − max(X)
H center = (B − C) × 20.48 / 2
```

In this snapshot, Small has B = 696 and C = 625.541. The H height is about 1443 and its center is **721.5** above the baseline. Here ty equals B. At the usual left-guide origin tx = L, divide x by 20.48 and y by −20.48 on export. Retain the original group translation. If the editor already flips y, do it only once. A 144-unit width must read **7.03125** locally. A second scale or flip will break the comparison.

Align initially to the H center. At Regular, 63.8% of the 591 screened references center their visible bounding box within two units of it. Compare mass above and below the center, then inspect at 17–24 points. Keep a heavy baseline, a protruding roof and a floating dot from pulling the whole symbol out of the line. The observed center offsets include house +72.5, cart −56, heart −26, tortoise −119 and star about +57. The ink centroid is a diagnostic. Centering it mechanically would shift birthday.cake by hundreds of units.

### Size priors for genuinely new outlines

Use these medians only when closer subjects give no answer. They describe where Apple's symbols land. A new drawing grows from Ultralight to Black as the plain circle and square do (12.8% and 13.5%), never less, and more only where its Black gaps need it, up to 24% in width and 21% in height. Ratios describe each axis of **visible bounds** relative to Regular. Scale the proposed box on each axis to plan space, then draw the U and B masters inside their own planned boxes. Do not anisotropically stretch the finished paths.

| Regular width / height | R width × height | U/R width × height | B/R width × height |
|---|---|---|---|
| Tall, below 0.80 | 1220 × 1747 | .907 × .940 | 1.127 × 1.082 |
| Compact, 0.80 through <1.25 | 1650 × 1647 | .936 × .938 | 1.086 × 1.077 |
| Wide, at least 1.25 | 2023 × 1388 | .928 × .924 | 1.075 × 1.094 |

The medians of width and height are independent. Preserve the subject's proportions. A bottle can be 917 × 1880, a side-view vehicle 2819 × 1302. The regular circle spans 1615 × 1614 and the square 1457 × 1458. Both are plausible neighbors. Circle and square project different area toward the corners. Reference those differences when choosing overshoot.

### When repeated gaps drive the size

**Plan the busiest cross-section in outline and fill before fixing the box.** Through two light strips, a horizontal cut can meet a wall, a gap, a dot, another gap, another wall, the space between strips and the same sequence again. Each wall widens in Black. Each opening still has to read. The extra space adds up fastest along the axis that crosses those features.

| Small reference | Ultralight | Regular | Black | Width and height growth from U to B |
|---|---:|---:|---:|---:|
| `duffle.bag.fill` | 1849 × 1291 | 2249 × 1627 | 2694 × 1973 | +46% / +53% |
| `light.strip.2` | 1105 × 1724 | 1421 × 2009 | 1920 × 2278 | +74% / +32% |

These are visible bounds in drawing units. The bag's straps and openings share the same width progression in the outline. Both light-strip cuts share the same boxes. Keep these examples out of the general size averages. They show how far Apple let a crowded symbol grow, which leaves it far larger than its neighbors in Black. Keep a new drawing within the growth cap.

Draw the tightest Black section first. Add the widths of the solid runs and the minimum readable gaps across it. If a simple inset leaves a sliver, consider widening the feature or moving nearby details. Adjust the outline and fill together. Check both extremes at text size.

### Side bearings

Measure the **visible** extreme against each margin guide, including optical overhang. Ignore an invisible clear layer's excess. Do the left and right separately. Use the same starting values in all masters and inspect each after drawing.

| Visible edge | Start | Local width | Evidence and exceptions |
|---|---:|---:|---|
| Long upright, box, mixed object | 200 | 9.765625 | square, rectangle, waterbottle and many animals. 96% of flat sides in the screened sample are within 2. |
| Broad circular edge | 140 | 6.835938 | circle, capsule and leaf. Round-looking edges on other objects often keep 200. |
| Clearly pointed geometric edge | 160 | 7.812500 | triangle, diamond, star. arrowtriangle.right uses 200 on the flat left and 160 at the tip. |
| Diagonal or projecting tool | 180 | 8.789063 | line.diagonal, carrot and magnifyingglass. |
| Asymmetric symbol | Match the peer | — | cart 160 / 200, cloud 140 / 100, play 200 / 26, chevron.right 300 / 100. |

Only 14.2% of detected short or pointed side contacts measure near 160. A short contact might be a paw, an insect leg or a handle. Inspect its role before choosing the bearing. With a badge, compare the base in a vertical stack and preserve its apparent alignment. At Regular 434 of 510 names with a standalone badge token overhang at least one margin. folder.badge.gearshape uses 200 / −133. cloud.sun uses +71 / −71 even without a badge token. Never clamp negative values automatically.

## 3. Fit the three weights

[Record the target for each important feature](MANUAL.md#record-independent-targets) independently of the candidate. Choose the feature's own peer, an intact base or the project guidance. Keep an input sketch's proportions without treating its stroke as a measurement of an SF weight. Compare the adapted ink with the original at the same scale and check any changes in outer size before accepting an optical exception.

Read triplets in **Ultralight / Regular / Black** order. These are drawing units. The project starts at 45 / 144 / 290. The table distinguishes the starting point from the adjustments.

| Situation | U | R | B |
|---|---:|---:|---:|
| Roomy main wall | 45 | 144 | 290 |
| Same values in the local SVG | 2.197266 | 7.031250 | 14.160156 |
| Crowded main wall, after trying the defaults | 45 | 130–144 | 230–250 |
| Local equivalents | 2.197266 | 6.347656–7.031250 | 11.230469–12.207031 |
| Measured native animal outlines, cat / dog / hare | 44.5 / 44.9 / 44.3 | 129.5 / 138.8 / 129.9 | 185.6 / 193.5 / 201.8 |

1. **Choose one main wall width per weight and carry it through the shape.** Set the main Regular wall first. Measure perpendicular to the edge. Horizontal or vertical cuts through diagonals report too much. Compare the narrowest meaningful counter and the longest uninterrupted edge. Nominal weight, secondary line, spot diameter and separator are four different decisions.
2. Block in Black at 290 in its planned bounds. Consider moving landmarks apart, opening tight turns, shortening internal lines or adjusting tip radii without losing the gesture. Combine these as needed with a lighter main outline throughout Black (try 230–250 against measured peers), simpler corresponding details in all three masters or modest growth along the crowded axis within the [cap](MANUAL.md#check-weight-growth). Keep the apparent size close to peers and document the constraint. For a crowded animal, aim for 230. When comparable native animals use thinner strokes, measure them in the same master and try their widths on the new drawing. Record the chosen width, the references and the detail it preserves. Compare the silhouettes and openings at 17 and 20 pt. Check the final ink width and height at each weight against the circle and square: no dimension grows less than they do, and none grows more without a gap that needs it. A derivative of a native base keeps that base's bounds.
3. Fit Ultralight. Keep the subject full-sized enough to read. Solid dots and details can stay substantial. A thin line is no reason to turn every feature into a wire ring.
4. Revisit Regular between both extremes. Compare adjacent weights for stalling, sudden changes of area and collapsing holes. An unusually wide span can be intentional on a standalone gestural mark. plus measures roughly 47 / 162 / 350. figure.walk has substantial solid limbs even in Ultralight.
5. Match the local family. Among screened shapes with closed counters and a well-supported wall estimate, the Black medians by node count are 290 for up to 24, 268 for 25–49, and 247 for 50+. Regular holds close to 144. Node count is a proxy for crowding. The number of usable gaps and their location decide the adjustment.

**Worked control.** square has outer widths of 1376 / 1457 / 1562 and inner widths of 1285 / 1169 / 982. At Regular, (1457 − 1169) / 2 = 144 vertically running walls. Top and bottom are 145 by the same calculation on heights. From Regular to Black the outside grows only 105 while the opening loses 187. The stroke is growing both ways. circle has a Regular side difference near 153 and a measured normal peak near 150.5. Keep the small optical differences.

**Measure in context.** Trace the main wall through the crown, shoulders, underside and any small returns. Run sfbuilder wallcheck after changing the silhouette and again after the Black pass. A dominant-width statistic can describe the long sides perfectly while missing a thin lower edge. A deliberate taper, a subordinate mark or an optical correction with a clear peer is a reason to vary width. Document the reason and the interval it affects. Keep the rest of the wall consistent.

## 4. Curves, joins and nodes

- Keep the project's bottom-left start rule. On a flat bottom use its left tangent point. On a curved bottom use the lowest on-curve extremum, breaking ties left. Make the same semantic start in every master even when a neighboring extremum shifts a little. A closed circle can start at six o'clock. Apply the convention to each subpath, including counters.
- Use **counterclockwise exteriors and clockwise counters in y-up coordinates**. A y flip reverses the algebraic sign. Test in one coordinate system. Nested islands regain positive winding. A separately annotated eraser is an independent shape whose role depends on the layer. Do not reverse every opaque or invisible path as a group.
- Put on-curve points at extrema, transitions and intended corners. Use long simple Béziers and aligned handles at smooth joins. For G1, synchronize tangent direction. For G2, match signed curvature on both sides. Two collinear handles alone can leave a visible bump. Inspect a curvature comb and the negative shape at joins. Where a curve flows from a line, ease the onset: Apple's rounded-rectangle corners start at about a quarter to a half of their peak curvature and rise to it mid-corner ([§7](#7-native-measurements)). A corner that reaches full curvature a few units after the join reads as a circle with a step even when the join itself is G2. Keep deliberate silhouette corners, overlaps and terminal cuts crisp.
- Match the peer's corner construction. In square the first outer corner spans roughly 205 × 205 / 255 × 252 / 312 × 312. The corresponding inner spans are 161 × 161 / 113 × 114 / 68 × 68. At Regular the first outer cubic's handles are about 171 and 168, roughly two-thirds of the runs. A default quarter-circle handle near 55% gives a visibly different shoulder. squareshape uses only 68 × 69 for the first Regular outer corner. app uses multiple cubics per corner. Match the chosen family before adjusting radius.
- **Round bends. Keep intersections sharp.** Follow the inside edges to their meeting, including oblique braces and curved dividers. In `square.split.2x2` the four inside corners of the outer frame turn smoothly and all twelve divider contacts come to points. The sixteen inside corners in `square.grid.2x2` belong to separate frames. Preserve this distinction if you build the symbol by cutting out the spaces.
- Copy each corner's continuity from the reference instead of rounding by default. `sfbuilder corners NAME` (from your drawing workspace) lists every tangent break in the three masters; `sfbuilder corners NAME` reads the composed ink instead, so corners made by masks and overlaps count and hidden nodes don't. In heart.fill the notch between the lobes is a sharp 122° turn while the tip is smooth. star.fill is sharp at its five inner corners and soft at its points. A redrawn heart with a rounded notch reads as a different heart. Prefer linking the native symbol as an inset.
- For a round end, plus provides a useful Regular control. The first quarter of its terminal spans 81 × 81 with handles around 44. A square cut is a different statement, as in a cropped vehicle. Check every cap for unwanted flat spots.
- The join audit includes intentional corners. It supports a smoothness target and records exceptions. Neither exact G2 nor the start convention is an Apple parser requirement.

Inspect both sides of each curve. A perfect outer tangent can still hide a kink in the inner turn. Check the node itself, the curvature just before and after it, and the space between nodes. Delete redundant points, give the remaining handles room to turn, and align equivalent tangents across weights. Check the line-to-curve transitions as carefully as the curve-to-curve transitions. If widening a stroke nearly exhausts the outer bend radius, move that bend outward and redraw both sides together. See [the ice cream correction](OPTICAL.md).

**Trace both sides of a bend into the straight run.** In the custom Eiffel Tower the two sides of the arch had different profiles near the feet. A shared tangent can still hide an abrupt change in curvature. Start with one arch and measure the second edge along its normals. Each edge meets its own baseline at a different angle. Fit the rounded returns there, matching tangent and signed curvature where each return meets the arch. Check both feet under magnification, then look for a flat spot or dark shoulder at text size.

## 5. Contacts and clear space

Choose the relationship before measuring the gap. Every exported paint contour closes. The *picture* can have open ends or separate components.

| Relationship | U / R / B in drawing units | How to construct it |
|---|---|---|
| Two joined outlines | 0 at the intended contact | Foreground wall meets the rear outline. Stop the hidden part at the foreground's outside edge. No transparent moat. |
| Gap separating parts in a fill (slash, badge, stacked plates, in-body splits) | 60 / 100–120 / 120–130 | Expand the foreground's exterior to clear what is behind, then draw the foreground. Keep the cut even through bends. |
| Short mark or stripe reversed out of a solid | pen / 64–120 / 60–130 | Thinner than the gap at Regular and Black is allowed, down to 40 / 64 / 60. |
| Divider the outline also draws | the outline's line, at most the pen | Only the split family and lines the outline draws keep the pen. |

**The fill gap.** A gap that separates parts in a fill is 60 / 100–120 / 120–130 at Ultralight / Regular / Black; a wider one needs a recorded reason. A short mark or stripe reversed out of a solid (grip lines, ruler ticks, a bee's stripes) starts at the pen in Ultralight and may be thinner at Regular and Black, down to 40 / 64 / 60 (`wrench.adjustable.fill` 40 / 66 / 61, `ruler.fill` 42 / 69 / 98). A divider is pen-wide only where the outline draws the same line (the split family, `pill.fill`); a line the outline draws keeps that line's width in the fill, never wider. A reversed glyph or letter, a regular hatch and air the outline keeps too are not gaps. Outlines of overlapping same shapes connect. Common SVG equivalents are 2.930 / 4.883–5.859 / 5.859–6.348. Apple's stacked plates open to about 150 at Black (`square.fill.on.square.fill`, `document.fill`, `dice.fill`) and `crown.fill` to 201: follow such a peer only with the reason recorded (`[[allow]] kind = "gap"` near it, or a `[[relation]]` `gap` range between two parts). A badge mask measured at its four extremes does not prescribe the distance between individual gear teeth.

**A gap can mean connection.** Most outlines that meet should join, but a deliberate, even gap can carry the meaning: tiles linked by short connectors, a chain of separate links, emitted waves or drops, a stack whose plates stay apart. Keep such a gap at least the fill gap through every weight, keep it even along its run, and declare it as a separation with its range so a later edit does not close it. A gap that exists only because two parts were placed near each other is a moat; join them.

For intentional negative space use the same discipline as for ink. Check the seam through every bend as well as on straight ledges. Read the shape at 17–20 pt. A white hairline that exists only when enlarged is a lost feature. A fill gap at the rule is not: 60 at Ultralight is about one pixel at 17 pt @2x and closes there, as Apple's own separations and reversed lines do, and the review reports it as information. Never widen a gap past the rule to pass a raster sample. Check the depth of the opening and any narrow access between two larger spaces.

**Inspect the outer silhouette at text size.** At a junction between objects, keep enough change in direction to distinguish them. When the side of a vessel and a projecting rim nearly share a tangent, they can read as one continuous edge. Try a small increase in the overhang while preserving the smooth shoulder above. Carry the same change into the fill. For a blunt-looking rounded tip, inspect where the straight sides start to turn. Ease those sides farther down together, keeping the end centered and the inner curve open.

**Check the weight of the junction itself.** A large inside radius can eliminate a pinched corner yet leave a heavy wedge of ink. Squint at the join in monochrome and compare it with the incoming strokes. Try moving the contact and changing the approach angle before changing stroke weight. Keep a rounded end to the opening. For a before-and-after check, compare the largest disk that fits in the ink around the same joint at each weight. Use this to locate a dark patch and judge the final balance by eye.

**Inspect the overlap in monochrome.** In square.on.square and cloud.sun the clearing silhouette doubles as the outer contour of the visible front outline. Its inner counter reveals the background, never the hidden rear strokes. In the filled pairs the clearing silhouette grows beyond the front. A cut that belongs only to the solid state makes two outlined parts look disassembled. A slash, independent dot, open gesture, foreground modifier or deliberate crop can still interrupt the picture.

## 6. Fill, details and final review

Start with the outline. Remove just the counters representing surface area. Keep holes carrying meaning, reverse important dark details to knockouts, and separate adjacent masses with purposeful gaps. Preserve a handle opening, white eye, structural seam or rim when it explains the object. Inspect the negative spaces as drawings of their own. Test the filled state at the same size as its partner. A slight reduction can restore balance.

**Ask what each line was doing.** A line that showed form can become a cut from the edge or a notch in the silhouette. A wall shared by two masses becomes a gap. A dark accent reverses in place. Contours may move to make the solid read; pose, attachment and order in depth may not. See [one design in two cuts](../skills/sf-builder/workflow.md#one-design-in-two-cuts).

**Spend gaps where they matter.** Each gap at the rule removes the same width from a small part as from a large one. On a small part between two gaps, check what is left at Regular and Black. If it reads as a floating sliver, join it to a neighbor or drop a cut.

**Look through the object.** Mark the openings that show the background before filling enclosed faces. On the custom Eiffel Tower the two side panels can become solid, while the A-shaped space between them explains the splay of the legs. Keep it open down to the lower deck and check that the deck still connects both legs at small sizes. Compare outline and fill side by side with the names hidden.

Only 63 of 340 screened direct pairs reach 98% area overlap when all holes are closed mechanically. For cart that operation is nearly exact. For house the roof separates and the door reverses. For waterbottle the cap, shoulder, body and foot separate and the droplet reverses. See [the case studies](FAMILIES.md).

Small inserted subjects usually use their solid construction. At Regular 110 of 116 screened small motifs favor the standalone fill by more than five overlap points. When changing from hollow to solid frame, try enlarging the motif by about 0.2% / 3.8% / 8.1% relative to the inset in the **same weight**. The actual heart width in heart.circle goes 825 / 835 / 756. In heart.circle.fill it goes 826 / 867 / 816. Even the larger Black motif can be smaller than Regular. Check the gap to the rim before applying any rule to an unfamiliar motif.

Finish using the SVG and annotation checklist. Check the native asset at actual text size on both appearances beside the selected peers, in ordinary and selected states. Review silhouette, counters, apparent ink, baseline, side spacing, color roles and intermediate weights separately. Keep the judgment call that solved each exception with the future symbol's review record.

## 7. Native measurements

Measured on the Small masters of macOS 27.2.1 (26B131) in the local reference library, in drawing units, U / R / B. They are observations of that build, with their counter-examples, not universal cutoffs. Compare the closest peer before applying any of them.

**Corners.** On a 41-symbol tuning set (hearts, stars, clouds, moons, arrows, arrowshapes, books, envelopes, splits, dashed shapes, cubes), counted on the composed ink with masks included:

| Class | Count per master | Corner |
|---|---|---|
| Concave notch where two lobes of one outline meet (heart, star, cloud, arrowshape, book spine) | 22 / 22 / 22 | All sharp |
| Concave junction where two painted parts meet (arrow head and shaft, splits, cube, envelope) | 76 / 76 / 76 | All sharp |
| Counter corner offsetting a convex exterior whose radius is below the pen (moon and star tips, book pages) | moon 2, star 5, book 8 | Sharp; the turn grows in Black. Exterior/wall: moon 0.31–0.34, star 0.49–0.59 (0.78–0.84 at U), book 0.53–0.58, cloud.moon 0.50–0.74 |
| Counter corner offsetting a radius above the pen (rectangle, square, triangle) | all | Round; the radius shrinks with weight. Just below the pen a frame keeps a floored radius: rectangle Black 0.88 wall, r 0.15 pen; triangle Black 0.95, r 0.13–0.16 pen |
| Uncut convex extremity (tips, caps, points) | all, in 33 uncut symbols | Round, about 0.2–0.55 pen; triangleheads tighter |
| Deliberate crop or cut end (dashes, slits, mask clearances) | e.g. 32 per dashed shape | Square |

Counter-examples: the scribble's self-fold is rounded except in Black, the closed book's curl and the open envelope's flap are rounded, some cube and shipping-box frame corners are rounded in Black. On a held-out set of 25 the pattern held for 22; the exceptions were scissors (sharp convex blade tips), folder (sharp bottom corners of the tab bar) and bookmark (a notch rounded to about 9 units).

**Shared dividers.** Across 17 rectangular and square split and grid templates, each Small master has 80 sharp inside intersections and 220 rounded inside corners belonging to frames. Rounding the contacts by 50 units in any single master flagged all 80 in that master. Across the three Small masters of 9,629 public names, the check identified 4,782 intersections in 1,002 designs. Nine corners in seven designs exceeded both 5% of the wall and 2 drawing units, including two each in `table.furniture` and `window.casement`. Compare such optical exceptions with the actual opening.

**Limits of inference.** Screening the same outlines without a plan or linked parts left 23 designs with unresolved junctions. Another 103 needed a visual check for a displaced point. The checker asked about incomplete evidence in 210 designs, smooth clefts in 91 and disappearing clefts in 99. These groups overlap. A smooth waist may be intentional. Use a registered reference for curved crossings such as the 56 in `globe`, and declare any point that the design depends on.

**Relief cuts and holes.** A circular bite at a joint wraps around the point where the rails would intersect. Measure the bar on either side of that cut. The hub in `app.grid` and the rim in `helm` turn the other way around that point. A plate of circular perforations can have the same spacing as a split frame. Follow the openings across weights to see whether they ever have divider edges.

**Exterior clefts.** When a stroke emerges from behind another curve, follow its two edges from the actual intersection. A tail can sweep outward immediately while the intervening air ends in a sharp point. A flat start or vertical stub may remove a diagonal pixel at the cost of a kink. Compare the full sweep in both directions and through the weights. Preserve the original point if the air still reaches the exterior in the denser native witness and the stroke reads continuously at text size. A narrow parallel slot needs a separate clearance check.

**Rounded-rectangle anatomy.** In rectangle, square, photo, doc, creditcard, tv, display and banknote each 90° corner is one cubic with handles 0.62–0.67 of its extent (a circle uses 0.552). The line-to-corner join is G1: curvature at the tangent point is 0.25–0.50 of the mid-corner peak (0.10–0.25 on inner Black corners) and reaches 80% of it 26–40% of the way round. `app` uses two cubics per corner with the same values. Smooth joins elsewhere break tangent by at most 1.6°; organic shapes (heart, drop, cloud) reach 2–7°.

**Nested corners.** In rectangle, photo, display and tv the inner corner shares the outer corner's frame (its vertex moves exactly the wall times √2 along the bisector). Its extent is smaller by 0.84–1.00 of the gap, with a floor in Black. The wall through the corner is never thinner than the straight wall (minimum 0.989–1.011×) and is 1.5–8.5% thicker at its middle. A clearance made by scaling a portrait card, tested for comparison, ran 21–32% wider on one pair of sides than the other. Across a broader native sample, frames reach 1.14× (95th percentile) and 0.89× (1st), so the review asks about an undeclared frame corner only beyond those ratios or a skew above 0.22 of the gap, and calls it a design deviation beyond 1.25×, 0.85× or 0.35. A declared `[[nested]]` fails outside 0.95–1.10×.

**Joins and clearances.** Every native outline that overlaps another object in the sample joins it with no moat: square.on.square, rectangle.on.rectangle, doc.on.doc, cloud.moon, doc.on.clipboard, photo.on.rectangle and a portrait rectangle pair (7 of 7). Stacks such as square.stack separate. The matching fills clear the rear evenly (median over minimum 1.00–1.03) by the fill gap, 60 / 100–120 / 120–130; stacked plates open to about 150 at Black, which needs a reason. A reversed detail line starts at the pen in Ultralight and grows less (about 43 / 102 / 147 natively; above 130 at Black it needs a reason, as any gap does); a short mark may be thinner at Regular and Black (down to 40 / 64 / 60). Only a divider the outline also draws keeps the pen (the split family 44–46 / 144 / 270). A split leaves at most a 1–2 unit bridge. A stroke ending in a wall stops 31–65% of the way into it, never at its outer edge.

**Doubled paint.** A translucent foreground reveals separately painted intersections. The exporter shares a fill across compatible paths in each mode and can clear the same paint behind the front layer. A mask elsewhere can disable the native renderer's automatic grouping, and the viewer paints each declared layer individually. Verify the actual export. A remaining double coat fails review. See [Avoid doubled opacity](MANUAL.md#avoid-doubled-opacity) for explicit joins, masks and replacements.

**Lettering.** The stem of Apple's lettering follows the symbol's stroke: `1.circle` and `1.square` 47 / 142 / 272, `h.circle` 47 / 142 / 282, the same as their arrow and ring strokes at U and R. In SF Pro Rounded that is about weight 171 / 656, and Black lies beyond the font's Black (weight 1000 plus grade). Compact two-digit figures are capped by their counters, at 154 in Black. Large letters (`textformat`) sit near the font weight of the same name, so letters about 0.6 as tall run two or three named weights heavier. The small 1 of `textformat.superscript` and `textformat.subscript` is the same glyph in both: 0.52 / 0.58 / 0.60 of the base's height, stem 41 / 131 / 250. Against the drawn A's stem that is 1.76× / 1.40× / 1.05× a plain scale; against the lettering stroke the engine scales (47 / 142 / 272) it is 1.67× / 1.60× / 1.52×, the engine's factor. The A and 1 sit 180 / 141 / 92 apart, the font's spacing tightening with weight. That evidence comes from one symbol family. The static Rounded files are not point-compatible across weights; the variable font's instances are. The tightest native lettering counter is the A of `a.circle` in Black, about 70 units.

**Arrows.** `arrow.*`: shaft 44 / 162 / 328, open head with a 90° apex, span 1133 / 1200 / 1339. Straight triangleheads: the same shaft, span/stroke 15.6 / 5.4 / 3.1, head length/span 0.70 / 0.67 / 0.67, apex 74° / 78° / 80°. Curved triangleheads (`gobackward`, `arrow.trianglehead.clockwise`): band 46 / 153 / 291, head base 7.6 / 2.8 / 2.2 × the stroke, turned off the arc's end tangent by about the chord turn. Miniature heads (`rotate.right`, `arrow.triangle.turn.up.right.diamond`) are about 0.8 of the standard head. `arrowshape.*`: tail 0.40 / 0.43 / 0.50 of the head span, head 0.48 / 0.51 / 0.57 of the length, wall 44 / 134 / 250, outline and fill sharing the silhouette. `arrowtriangle.*`: apex about 52°, length about equal to span; it is not a head. Head type by context (straight arrows read from the masters): standalone 109 chevron of 119; badges 17 of 18; combined names spelled `arrow` 68 chevron and 26 trianglehead, the triangleheads smaller (median span 530 against 659 at Regular) on shorter arrows (727 against 869); circular and rotating names 137 trianglehead against 60 plain.

**Composition.** See [composition measurements](FAMILIES.md#composition-measurements).

**Shipped weights.** On the Ultralight (0) → Regular (1) → Black (2) scale the named weights sit at Thin 0.2258, Light 0.6667, Medium 1.18, Semibold 1.3183, Bold 1.5 and Heavy 1.7642, measured with a bar whose width is linear between the masters. Evenly spaced test blends miss most of them; check those positions directly.
