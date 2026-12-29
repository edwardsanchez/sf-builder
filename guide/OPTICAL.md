# Check the drawing while the paths are editable

In SF Builder, [record independent targets](MANUAL.md#record-independent-targets) before drawing. Keep two questions separate. Is each wall consistent along its run? Is the run appropriate for this weight and role? A wall can stay within 1% of a chosen 79-unit pen and still sit far below a 130–144-unit Regular main wall. `sfbuilder wallcheck` tests a supplied target on selected contours. The [engine review](MANUAL.md#review-the-design) also checks the final composed ink, including masked and expanded paths. Use a separate opening relationship for each cut when it changes in fill. Inspect overly wide channels as well as near-touches.

**Choose one primary width per weight.** Carry it around the same form through the crown, shoulders, underside, corners and returns. Start with that width on other main outlines in the symbol too. A gradual thickening can be as distracting as a sharp kink. Treat a visible change as a design decision that needs a reason.

## Review at three distances

1. **At text size**, inspect Regular and Black first at 17–20 pt beside the nearest family. Alternate outline and fill without moving the baseline. An enclosed sliver that reads as a gray pixel or a closing seam needs more space. Look inside both parts of an overlap. A counter can technically remain open while its identifying tip disappears.
2. **At drawing size**, follow the wall with short perpendicular measurements. Compare both directions. Include the transition into the tightest bend, not just the long straight stretches. Inspect the empty channel between filled masses exactly as carefully. A global median can conceal a bad local return.
3. **At high magnification**, inspect the points, handles and turning rate. Check the transition on either side of every node, the closing join, and each straight-to-curve connection. Follow the curve between points, looking for flats, bumps and extra inflections. A continuous tangent alone can still look like a kink. A clean curvature test at the nodes cannot rule out a disturbance between them.

### Repair options

- If the inside pinches, **make room in the silhouette**. Broaden the lobe, increase the bend radius, move neighboring geometry aside or shorten a projection. A circular outside bend of radius R leaves an inner radius of roughly R minus the wall. As R approaches the width, the offset is about to collapse. A loop or cusp from an automatic offset is a construction error.
- Rebuild the inside and outside together. Use shared centers on circular portions. On an oval, subtracting the width from both radii does not give a perfectly parallel inset. Recheck intermediate angles, especially near 45°. For a flowing return, match tangent direction and the rate of turn at both ends.
- Consider simplifying a secondary detail, reducing the stroke across the **whole main outline** at that weight when measured peers support it, or growing modestly along the tight axis within the [cap](MANUAL.md#check-weight-growth). Check the result beside siblings. A weak lower edge paired with a heavy crown is a poor way to rescue a counter.
- Keep points at purposeful extrema and changes of direction. Remove gratuitous nodes. Reuse the same ordered topology and give corresponding handles compatible directions in all three masters. Inspect at least the midpoints between masters. Two smooth endpoints can interpolate into a kink.
- For a fill, draw the facing edges as a pair. Check the two straight shelves, both reverse bends and the center cut. A deliberate release where the surfaces stop facing each other is different from accidental widening mid-seam.
- For a nested frame, build the inner corner on the outer corner's frame rather than offsetting or subtracting the radius. Apple's wall through such a corner is never thinner than the straight wall and at most 8.5% thicker. A scaled copy used as a counter or clearance thins one side and widens the other.

**Exceptions are local.** A tapered leaf vein, subordinate text bar, intentionally stronger joint or optical correction at a sharp corner can justify another width. Identify its role, find the closest supporting peer and check at use size. Record the exception for that feature. Avoid loosening the whole symbol's tolerance to hide it.

## Declare symmetry

Use `bin/guide/symmetry.json` for the intended construction of each named symbol, including fill variants. The keys are filenames without the final `.svg`. Keep private project rules in a separate JSON file using `--rules PATH`. No additional classes or tags belong in the symbol itself. There are four choices.

| Value | Expected reflection |
|---|---|
| `vertical` | Left and right match across a vertical centerline. Use for each ice cream variant. |
| `horizontal` | Top and bottom match across a horizontal centerline. |
| `both` | Each reflection passes independently. Check all four corners of a square. A 180° rotation alone is insufficient. |
| `none` | The design deliberately has no required axis. The mirror check is skipped. |

Use the symmetry checks in native review.

## Run the checks

sfbuilder wallcheck reads the annotated v5 profile using the guide's [analysis environment](MANUAL.md#run). Use it after the Regular construction, after fitting Black and after each substantial path change. The editable document needs a v5 export with all three compatible sources for this tool. It reads the selected paths directly. Use ordinary editor measurements while developing a single source.

The following real examples assume the revised pair from the artwork in this repository. Paths, loops and segment numbers start at zero. `--segments` excludes the upper endpoint. A map contains local design geometry. Give it a new filename and keep it outside the published guide.

```bash
root="$(dirname "$(dirname "$(command -v sfbuilder)")")"
sfbuilder wallcheck "$root/bin/Sources/SFGiant/Symbols.xcassets/icecream.scoop.symbolset/icecream.scoop.svg" \
  --path 1 --widths 45 144 200 --opening 140 --steps 3

sfbuilder wallcheck "$root/bin/Sources/SFGiant/Symbols.xcassets/icecream.scoop.fill.symbolset/icecream.scoop.fill.svg" \
  --path 0 --gap-to 1 --segments 6 16 --widths 62 104 125
```

- **Walls.** Choose an exterior and a single enclosed counter. When the exterior stands alone, the default also recognizes a counter in the next path if it is a transparent knockout. The defaults are `--outer 0 --inner 1`. This compares complete loops in both directions. It applies to a scoop or ring. It cannot interpret an entire multi-object composition as one wall.
- **Gaps.** Choose the source exterior, its facing run and the other path. The default target loop is 0. On the fill above, the run follows the cone's top edge around the drip. The outside corners peel away and are excluded. If the topology changes, identify the run again. Inspect the new paths directly.
- **Read the map.** Teal indicates in-range samples, red too thin, blue too wide and amber excessive deviation from the local normal. Purple dots flag joins to check. Width takes priority over drift for a sample. The map shows the three actual sources. The CSV also includes requested intermediate probes. The CLI reports the affected loop and segment, Bézier parameter t, and x/y in y-up drawing units relative to the master origin.
- **Set project limits intentionally.** Default review triggers are ±5% width error and 5° normal drift. Use `--tolerance .005 --angle 2 --strict` for the deliberately uniform ice cream. These are study settings, not Apple import rules. Optical warnings are advisory unless `--strict` is set. Invalid inputs always fail.

### What the numbers mean

For each selected segment, evaluate its true tangent at both ends and at intervals bounded by three drawing units. The opposing loop is flattened with a 0.005-unit chord-error bound. Measure the shortest distance to that loop, and the angle between that connector and the expected ink-facing normal, or air-facing normal for gaps. A straight x/y subtraction through a diagonal would overstate width. Direction changes, corners, sharp tips, branches and a nearby unrelated edge can make the nearest point a poor correspondence. A large drift is a reason to inspect the map. The extrema are sampled estimates.

The CSV includes signed `curvature` and `curvature_rate` (change in curvature per unit of arc length). A pair of handles can line up, and even agree on curvature at the node, yet switch turns so abruptly that the eye sees a kink. Read the samples on both sides of the inflection. Compare rates on the same feature at the same scale. There is no universal limit. Give the turn a little more length along its tangent, then measure the wall and the matching fill gap again.

The separate join check flags tangent breaks over 2° and curvature changes above the study's G2 proxy, including line-to-curve joins. That proxy is a study setting, not Apple's construction: Apple's rounded-rectangle corners join their straights with G1, about a quarter to a half of the peak curvature at the tangent point ([DRAWING §7](DRAWING.md#7-native-measurements)), so every one of them fails an endpoint G2 test. Endpoint agreement also misses the opposite defect, a corner with zero curvature at the join that jumps to full curvature a few units later. In SF Builder use the [contour check and comb](MANUAL.md#corners-curves-and-nested-frames), which follow curvature along the whole visible edge. The optional `--opening` value is a **diameter**. Shrink and regrow the selected counter by half that amount. Measure lost reach by sampled Hausdorff distance. A loss above 15% of the diameter prompts review. Choose a probe appropriate to the intended detail. A sharp triangular point naturally loses some reach. Apply this check to a feature that should stay round and substantial. It cannot certify legibility by itself.

`--steps N` samples N linearly blended control drawings between each adjacent pair of masters, with blended target widths. This stress test can catch mismatches before native review. Evenly spaced blends miss Apple's named weights, which sit unevenly between the masters (Thin 0.23, Light 0.67, Medium 1.18, Semibold 1.32, Bold 1.5, Heavy 1.76 on a 0–2 scale, measured on 26B131); `--steps 3` gives 0.5 and 1.5 and so lands on Bold, but `--steps 8` lands only on Light. Confirm actual results with an asset catalog and native renders. Reserve the SF Symbols app's validator for a new template family, format or annotation changes, or troubleshooting. Successful import says nothing about local width consistency.

## What the references support

For a focused check within the 591 screened references, take a single monochrome path with one simple exterior and one enclosed counter. Consider only straight exterior runs at least 300 units long whose middle 60% stays within 5° of normal correspondence. Take the median width on each such run. For each reference with at least two runs, divide the range of those medians by their median. The reproducible test measures each weight independently.

| Master | Eligible references | Spread ≤5% | Spread ≤1% |
|---|---:|---:|---:|
| Ultralight | 35 | 30 | 15 |
| Regular | 32 | 25 | 18 |
| Black | 30 | 25 | 19 |

This narrow comparison supports starting with consistent walls. It cannot establish a universal percentage for curved subjects. Regular square has straight walls of 144 and 145. Regular oval measures about 144–145.4 around its complete wall. Regular octagon has long-run medians near 144, 160 and 167. A solid panel, apex or intentional optical correction can also produce a large extreme. Keep the corpus peak for finding the dominant width and this local check for judging where a stroke drifts.

## Worked correction · icecream.scoop

The earlier version passed import, joined its curves tangentially and had a plausible dominant width. It still varied visibly. In Black, the crown was 239, the shelf 215 and the drip tip 188. Four line-to-curve joins on the scoop failed curvature agreement. The error was treating each return as an independent shape without verifying the full wall.

| Small master | Earlier scoop range | Revised scoop range | Revised fill separation |
|---|---:|---:|---:|
| Ultralight | 42.19–47.49 | 44.98–45.07 | 61.97–62.00 |
| Regular | 110.37–147.19 | 143.93–144.20 | 103.86–104.00 |
| Black | 159.51–262.73 | 199.93–200.28 | 124.85–125.01 |

The redraw uses 45 / 144 / 200 on both the cone and scoop. Black is close to the crowded food peer popcorn. Enlarging the return and repositioning the sides left about 128 units between the rounded end of the drip and each inner cone wall, up from 94. At the drip's turning points the inner span grew from 110 to about 155. A 140-unit disk test on the Black scoop counter lost roughly 101 units of reach before and under 0.1 afterward. The fill reuses the exterior. Its upper cone edge follows the same drip across the negative gap.

**A second pass for small sizes.** The Black outline had a shallow turn of 34° where the cone met the projecting scoop. Extending each ledge slightly increased that turn to about 47° without moving the crown. On the drip, extending the tangents through the two inflections spread out the change of curvature. The cone now runs slightly farther down, with a rounder tip shared by the outline and fill. These dimensions are specific to this silhouette. Recheck the angle and the negative spaces together whenever the projection changes.

For this pair the masters and intermediate control tests passed the stricter settings above. Check native renders with antialiasing intact. At 17 pt Small and 2×, a 45-unit Ultralight line spans only about 0.75 pixel. Converting the raster to a hard 50% alpha mask can falsely break a continuous line, including on the reference circle. Check pixel coverage, the vector outline and the adjacent native symbol together.
