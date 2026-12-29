# Corners, joins and gaps

Read this with [drawing.md](drawing.md) before writing any part. Decide each meeting of shapes first, then draw it.

**Contents:** [Decide the inside corners](#decide-the-inside-corners) · [Keep the reference's corners](#keep-the-references-corners) · [Derive counters by offset](#derive-counters-by-offset) · [Nest corners concentrically](#nest-corners-concentrically) · [Read the negative space](#read-the-negative-space) · [Judge the junction](#judge-the-junction)

## Decide the inside corners

Follow each edge away from the turn. Choose a peer for the construction, even if another subject sets the overall size. Run `sfbuilder corners PEER` and inspect the openings in Ultralight, Regular and Black.

- **Two runs meet.** Extend their inner edges to the intersection. A divider meeting a wall, crossed braces, a shaft meeting its head and the cleft between lobes stay sharp. This holds for slanted lines and curves too. Compare `cube`, `globe`, `arrow.turn.down.right` and `heart`. A round cap or smooth outer shoulder says nothing about the inside join.
- **One band turns.** Carry the curve through a bend. Offset the exterior by the wall thickness. Where an acute tip runs out of room, let the sides intersect. Keep a frame's measured corner treatment. A punched opening such as a film perforation can have its own rounded contour.
- **Same angle, different construction.** In `square.split.2x2` the four inside corners along the frame are round and the twelve at the dividers are sharp. In `square.grid.2x2` all sixteen belong to separate frames and stay round.

Look beyond a short curve or a chain of straight facets to find the two main edges. An intersection should reach their meeting, including in Black. A relief cut scoops past that point into the bar. A hub such as the center of `app.grid` has a boundary of its own between the spokes. Check the neighboring weights before calling a row of circles perforations. If the circles began as cells with dividers, keep those points through the blends.

**Where two curves separate.** Trace both edges of each departing stroke from the visible contact. For a tail emerging below a loop, look for an immediate outward sweep if that is the intended gesture. Check the mirror and intermediate weights. A brief straight start, hook or abrupt turn can survive a technically smooth join. Very acute clefts can leave a chain of [diagonal samples](judging.md#diagonal-samples) even at high density. Check that the sides keep opening and that air reaches the margin. Preserve an approved silhouette and the unaffected cut while investigating a pixel warning. A lower sample count is no reason to choose a worse curve.

In the plan use `[[relation]] kind = "intersection"` for a stroke ending in a wall. Protect critical points with `[[corner]] kind = "sharp"`, `cut`, `at` and `source`, or use `reference` when reproducing an actual peer. Keep a reference local to the feature it describes. A `kind = "round"` entry records the intended shape and the optical reason in `source`. Keeping a rounded intersection still needs the [rendered comparison](judging.md#inside-corner-exceptions).

Build bars with strokes, or offset each side of an opening by half the adjacent bar and intersect the offsets. A polygonal knockout takes no `radius` at the crossings. Use `corner_radii` only on selected bends. On the recipe part, `sharp` permits the intended breaks in tangent. The plan's `[[corner]]` requires a specific result in the visible ink. `pointed = true` accounts for wedge geometry in the opening check. It does not declare a corner or sharpen a path.

**Points and rounded corners.** A point is fine where a gap creates it: the gap cuts the shape, and the point belongs to the gap. An exposed convex corner of a separate shape is rounded, with the same radius across a family.

For an approved gradual taper that a rolling disk cannot follow, use one `[[allow]]` with `kind = "opening"` per end. Give the `cut`, the endpoint in `near` at all three masters, the measured local `radius` and a `reason`. Only the unreachable portion touching that end within the radius qualifies. The opening must still have one continuous core. Inspect the original disk measurements and native renders. A declaration that misses its taper is unverified. Use `[[corner]] kind = "cusp"` for an ordinary sharp counter tip.

**Pass behind smoothly.** Draw the hidden contour whole first, then cut the foreground or the gap out of it, so both visible ends lie on one curve. A limb is one stroke, not two that meet at an angle. `finish.continuation` marks a contour that bends across a gap or where two curved strokes meet, and `contour.junction` a stroke that lands at less than 45°. `finish.continuation` is information: leave the bend only where the subject really has a corner there. A junction needs `[[allow]]`.

## Keep the reference's corners

A linked shape keeps Apple's corners automatically. When a part must be redrawn, run `sfbuilder corners NAME` on its closest native reference and reproduce every listed corner. It reads the composed ink, so masks and overlaps count and hidden nodes don't. Pass `--recipes DIR` to read your own drawing.

- **The measured pattern.** Concave meetings of two lobes or two parts are sharp. An offset counter comes to a point at a tight exterior tip, as in crescents and stars. Uncut convex points are rounded at about 0.2–0.55 pen, and crops are square. Exceptions exist: scissors tips are sharp convex points, a folder's tab bar has sharp bottom corners and a bookmark notch is micro-rounded.
- **Deliberate vertices.** List them with `sharp = [[x, y], …]`: only those may break, and any other break on the contour still fails. On a stroked part, list the corner of the expanded outline (a join's inside corner, (w/2)/sin(θ/2) from the centerline vertex), per master with `ultralight.sharp`, `regular.sharp` and `black.sharp`.
- **Keep a peer's junctions.** Add `[[corner]] reference = "moon"` to keep its junctions, notches, cusps and crops. It registers on the part that links it, and the fill compares with `moon.fill`.
- **A crescent inside a larger symbol.** Name its layer and place it at native size: `reference = "cloud.moon#0"` with `at = [x, y]` (the crescent's ink-box center in your drawing) and `cut = "outline"`, plus a `cut = "fill"` entry for `cloud.moon.fill#0`, since a `#N` reference does not switch to `.fill`.
- **A pointed drawing.** Mark it `pointed = true` so the counter audit allows its wedge.

## Derive counters by offset

Build a counter by offsetting its outline, not by scaling or redrawing it. Where the exterior radius at a tip is below the wall, the offset resolves to a point and the counter's corner is sharp: Apple's moon, star and book tips are sharp at every weight. `wall` (with or without `inner = "concentric"`) and a closed `stroke` build exactly that, at the three masters and between them. A scaled or redrawn counter rounds the tip or stops short of it, which leaves a solid blob behind the point (`finish.tip`).

The review checks every authored counter tip without a declaration. An acute tip (void under 75°) whose exterior radius is at most 0.7 of the wall must be sharp. A rounded one is a design deviation naming the exterior radius, the wall and the measured inner radius. Where the exterior leaves room (a blunt tip, a rectangle's corner), either treatment is information. Record a deliberate soft inner tip with `[[corner]] kind = "round"` and a reason.

## Nest corners concentrically

Draw rounded rectangles as a `box`, whose corners are Apple's single cubic. `radius` and `corner_radii` round a path or polygon the same way. Build the counter of a wall with `inner = "concentric"`, which keeps the outer corner's frame and anatomy. Apple's nested walls are never thinner through the corner and 1.5–8.5% thicker mid-corner.

Build a clearance with `clearance` or `expand`. A scaled copy (`scale`, `counter_scale`) makes the gap uneven between long and short sides. `soft = "g2"` gives a ramped corner but bulges about 13% when nested, so use it only on a lone frame. Declare `[[nested]]` for frames that must stay concentric.

## Read the negative space

Where two `[[element]]`s meet, the default is checked without a declaration: in the outline they connect, in the fill they keep the fill gap.

**The fill gap.** A gap that separates parts in a fill is 60 / 100–120 / 120–130 at Ultralight / Regular / Black. The `gaps` check measures every gap in the fill, inside one part too. A wider one is a design deviation until `[[allow]] kind = "gap"` records its reason.

- **A short mark or stripe** reversed out of a solid (grip lines, ruler ticks, a bee's stripes) starts at the pen in Ultralight and may be thinner at Regular and Black, down to 40 / 64 / 60. `wrench.adjustable.fill` has 40 / 66 / 61 and `ruler.fill` 42 / 69 / 98.
- **A divider** is pen-wide only where the outline draws the same line (the split family, `pill.fill`). A line the outline also draws may be as wide as that line. A divider cuts through to the outside.
- **Information only:** reversed glyphs (declare `glyph = true` on one it cannot recognize), regular patterns, layout spacing and gaps inside an unmodified linked Apple part.

**Overlaps in the outline.**

- **One shape repeated and set on itself** always connects (`square.on.square`, `doc.on.clipboard`, `car.2`: 73 of 93 natives), so any moat there is a design deviation at every weight, whatever its width.
- **A different object in front** may keep exactly the native clearance instead (`macbook.and.iphone`, `person.2`: 142 of 160 `X.and.Y` natives), reported as information.
- **A stack** keeps its moat (`square.stack`).
- **Design deviations:** a seam, a stroke aimed at the other element that stops short, a moat of another width, fills that touch and a clearance outside the envelope.

**Declare anything else.** A `[[relation]]` overrides the default in either direction: a stack that touches in the fill, connected squares that keep a gap in the outline. Keep a moat on purpose with `kind = "separate"`. A stroke ending on a part is an `intersection`, not an overlap. Keep a gap only where it means separation, connection or emission, and give it a `gap` range when the native default does not apply.

**Look at the composed boundary** for little shelves, slivers or added blobs and solve them at the source. A pinch is an inadequate gap between distinct edges. Preserve a useful sharp corner. Compare secondary shapes across weights. Keep their role stable while adjusting their mass and shape.

## Judge the junction

A rounded outer corner can meet a straight divider at a point. Follow `triangle.tophalf.filled`, `cylinder.split.1x2` or `cube` for structural intersections. Stop a stroke inside the wall. Look through all weights for disappearing sides, clipped points and softened clefts. Check `junction.rounded`, `junction.missing`, `junction.coverage` and `notch.rounded` at their reported locations. At text size compare the actual original at the same weight, size and backing scale before changing proportions.
