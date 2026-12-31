# SF Builder manual

## Run

Use an Apple silicon Mac with macOS 27 or later and full Xcode. In a writable drawing workspace
outside this repository, set the path to your copy of it.

```sh
export PATH="/path/to/sf-builder/bin:$PATH"
sfbuilder --version
sfbuilder search pear
sfbuilder refs leaf carrot
mkdir -p work/drafts/plans
```

Use `--recipes work/drafts` throughout. Save plans in `work/drafts/plans`
and recipes in `work/drafts`. Reviewed SVGs and proofs go under `work/build/work/drafts`.
Run `sfbuilder --help` for commands. The [workflow](../skills/sf-builder/workflow.md)
covers review, installation and the Swift extension.

## Caches and project files

SF Builder shares generated files across projects on this Mac under `~/Library/Caches/SFBuilder/<version>/<macOS-build>-v1/`. The `native/` folder holds system SVG templates. The `advisor/` folder holds the index and fitted measurements. Lettering, composition measurements and locally compiled helpers use the same cache. You can delete the cache and run `sfbuilder advisor prepare` to rebuild it. A source checkout uses a fingerprint of the exporter in place of a release number.

Run `sfbuilder library square` to print the current template directory. Set `SFGIANT_NATIVE_CACHE` to choose a different one. For one export, run `sfbuilder library square --out DIR`. To prepare the advisor from existing templates, run `sfbuilder advisor prepare --native DIR` and pass the same directory to `sfbuilder advisor status --verify --native DIR`.

Keep recipes and plans in the project. Keep the reviewed SVGs, proofs and verdict under `work/build/` and the installer's records and hashes under `work/reviews/`. The installer needs them together. SF Builder writes `*` in `work/.gitignore` so Git skips the working files, including drafts. If `work/` already holds unrelated files or ignore rules, SF Builder puts the rule inside its own output folders. It leaves the project's root ignore file alone.

Git keeps tracking files you already staged or committed. Keep any reports you need from `work/advisor/reports/`.

## Record independent targets

The artist does this from the brief. The requester need only describe a symbol. Start with a measured peer at Small, then write a plan **separate from the drawing**. For example, in `work/drafts/plans/orbit.toml` use the following for a framed ring with an outline-only inner detail.

```toml
brief = "Keep an open circular ring centered inside a soft square frame."
peer = "square"
peers = ["circle", "squareshape"]
outline = [2, 2] # two visible parts, two holes
fill = [1, 0]

[[feature]]
name = "face"
part = "frame"
cut = "fill"
kind = "solid"
source = "Follow square.fill with a single solid face."
```

Run `sfbuilder plan orbit --recipes work/drafts`. The plan records reference measurements, expected topology and whether the recipe or exports already existed. For an existing drawing, review the retrospective choices explicitly. Use `base = ["book.closed"]` for an intact base, `original = ["source/first.svg"]` for an input relative to the recipe directory and `symmetry.outline = "vertical"` when that axis is required. Set each cut independently. The recipe must honor promised axes. Leave an organic spiral asymmetric when that is the intent.

Keep private inputs and plans in scratch. A brief can start with the peer and expected topology alone. Add boxes once you know the coordinates. Use `plan NAME --recipes DIR --reason "…"` for revised evidence or a move to another recipe folder. The history retains the original proposal and the reason for each revision. It is kept per name in `work/reviews/NAME`, whatever the recipe directory, and the review lists `plan/history` when part of it came from another directory. For an unrelated drawing of a name that was never installed, move that folder aside, then run `plan` for a clean history. The relevant guide rows and reference geometry are bound to the plan. Unrelated guide prose is excluded. Existing recipes can still build and generate proofs without an approved plan.

Each `[[feature]]` names a relationship and its source. Use a dotted `name`, `cut` of `outline`, `fill` or `both`, and a concrete `source`. Choose one of the following.

- A **stroke** names its exported `part` and optionally a local `box`. For an ordinary band, coverage is automatic. For hand-drawn or imported contours, specify the part containing the visible center of the run. Use multiple regions for a compound path. Add `peer = "leaf"` when the supported native wall specifically governs that feature. A weak or fixed wall cannot meet such a request. `intent = [45,135,245]` records the pen you meant to use. It cannot change the project recommendation.
- A **solid** names a painted `part` without an applicable stroke. A broad mass needs no label. The engine still checks sustained runs on every visible part, including within one compound contour: a solid label never exempts a thin run (a run between two holes stays a weight deviation). Widen the run or answer it as a design deviation; a run heavier than the band only asks for review. A linked run inherits its original treatment only where both rails still belong to the link. Check what remains visible after masking.
- A subordinate stroke can name a larger painted part with `detail_of = "frame"` and its own measured `peer`. Inspect this role even when the measured peer agrees. The parent cannot itself claim a subordinate role. Keep the main recommendation visible alongside the local comparison.
- A **gap** needs a `box` isolating a specific seam, channel or other opening. Use `method = "closest"` for the shortest distance between two lips, including tips of a single connected outline. For a facing run the default samples normals. Without a defensible numeric target the gap needs visual review. There is no global maximum. Add `group = "upper.petals"` to related measurements for a consistency check.

Use a box of `[left, top, right, bottom]` in recipe coordinates (x right, y down) or three boxes for moving landmarks. Keep adjacent folds and joins out of the window. For a supported local range use three `[low, high]` pairs. A deliberate taper needs `taper = true`, a range and inspection. These illustrative snippets belong to a drawing with the corresponding parts and coordinates.

```toml
[[feature]]
name = "stem"
part = "body"
cut = "both"
kind = "stroke"
peer = "leaf"
box = [-90,160,90,520]
source = "Compare the straight stem with the native leaf wall."

[[feature]]
name = "back.seam"
cut = "fill"
kind = "gap"
box = [-220,-460,220,-180]
range = [[60,70],[100,120],[120,130]]
source = "A reversed seam separating the back panel from its lid, using DRAWING section 5."
```

### Plan blocks

The blocks below record the interpretation and the relationships a drawing depends on. Each is optional and validated by `plan`, which lists every invalid field at once; an invalid plan applies none of its blocks, so fix all of them before reviewing. `peer` names the main reference; `peers = [...]` adds further comparison peers to the reference rows and `native/peers.png`. A declared block makes its check a technical failure when the drawing breaks it, at every sampled weight. Where nothing is declared, the same screens run as information (`observed`, location kept, no answer required) unless a specific case below asks for review, and anything the engine cannot measure is `unverified`. Prose fields need a real sentence. Coordinates are recipe drawing units, x right and y down; a point or box can be one value or three, for U/R/B.

| Block | Keys | Checked |
|---|---|---|
| `cuts` | `["outline"]`, `["fill"]` or `["outline", "fill"]` (default) | Both cuts are still built, measured and shown on the sheets. Findings, receipts and installable hashes cover only the delivered cuts. |
| `[subject]` | `is`, `doing` (prose or `"static"`), `essential`, `simplify`, `confusions` (lists of phrases), `strategy` (`single`, `overlap`, `inset`, `continuation`, `foreground_background`, `stacked`, `side_by_side`), `why` (required for `stacked` and `side_by_side`: the native peer that does the same), `name_note`, `live_reason`, `adapt` (optional phrases: where the fill will differ from the outline on purpose) | `plan` lists missing fields in a declared subject. Without a subject, review marks the interpretation `unverified`. A name SF Giant composes live (inset, badge, slash) needs `live_reason`. Meaning itself is always a visual observation. |
| `[[element]]` | `part`, `role` (`main`, `modifier`, `container`, `inset`, `continuation`, `emission`, `axis`, `ground`, `label`), `does` (what the part contributes), optional `count`, `cut` (`outline`, `fill`, default `both`), `native` (the native symbol the part stands for) with `redrawn` (why it is drawn, not linked) | A native symbol named in the name that no part links is a design deviation (`name.PIECE` `linked`): the name is split into ideas at `and`, `on` and `with`, each idea's longest leading native name and every arrow name inside it are pieces (`globe` and `book` in `globe.and.book`); a recorded `redrawn` makes it information. Parts exist and are visible in the cuts the element names. A declared count applies per cut: each cut shows that many separate instances, painted or knocked out (`paint = "reverse"` holes count in the fill), and the name's count token matches it. A part that only one cut draws takes `cut`. A name with `.axis` (or `xaxis`, `yaxis`, `xyaxis`) needs an `axis` element in each delivered cut; with no `[[element]]` at all it is `unverified`. Once `[subject]` is recorded, a drawing of two or more painted parts without roles is `unverified`; a composite name without roles is `unverified` in the composition check. |
| `[[relation]]` | `name`, `a`, `b`, `cut`, `kind` (`join`, `overlap`, `separate`, `cut_through`, `intersection`), `source`; optional `box`; for `separate` also `gap` (U/R/B `[min, max]`) and `uniform` | On the visible ink at 65 weights: contact and no seam or protruding cap for a join; the gap range and evenness for a separation; a residual bridge of at most 2 units for a cut-through. A miss of a declared `gap` fails; without `gap`, a separation outside the default is a design deviation: in a fill the fill gap (60 / 100–120 / 120–130, ±7%, `policy.FILL_GAP`), in an outline the native clearance between a front object and its rear (59–64 / 97–117 / 118–164, ±5%). A relation is judged only in the cut it names; where the other cut differs, a `cross_cut` row is information. Undeclared moats, slivers, islands, short dividers and connectivity changes are information, except a connection that changes only between two masters that agree, which asks for review. **Default between elements:** where two parts of different `[[element]]`s meet (neither nested wholly inside another part, neither an `emission` or `label`) and no relation names them, the masters are judged against the native default (`relation.default.A.B`, design deviation). Outline: one shape repeated and set on itself (congruent up to scale, a quarter turn or a mirror, of similar size, a slab of the rear showing) connects, and any gap between them deviates, whatever its width: natives fuse in 46 of 56 `X.on.Y` and 27 of 37 repeated `.2`/`.3` symbols. A different object in front connects or keeps exactly the native clearance (information: `X.and.Y` natives keep it in 142 of 160, `macbook.and.iphone`, `person.2`); any other gap, a seam, or a stroke aimed at the other element that stops short within its own length deviates. A stack showing only a strip of each sheet keeps its moat (`square.stack`, 14 of 14 stacks). Fill, where the shapes overlap by more than a 1.5-pen-wide area: the fill gap; contact or another width deviates (133 of 134 layered native fills keep one). Declare `[[relation]] kind = "separate"` for a pair that keeps a moat on purpose (`flag.2.crossed`). |
| `[[corner]]` | `cut`, optional `part`, `at` with `kind` (`sharp`, `cusp`, `crop`, `pointed`, `round`), optional `angle` or `radius` `[lo, hi]`, or `reference` (a native name, `#N` for one layer) with optional `at` and no `kind`, `source` | A declared corner must exist with that kind. A `cusp` gets the measured opening allowance instead of a counter exception. A `reference` keeps its sharp junctions, notches, cusps and crops in the candidate; a miss is a design deviation. Undeclared, every authored counter tip is measured against the exterior it offsets: an acute tip (ink angle 285–340°) whose exterior radius is at most 0.7 of the local wall must be sharp (inner radius at most 0.2 pen); a rounder one is a design deviation with the exterior radius, wall and inner radius (`corners.counter.N` `offset`). A `kind = "round"` entry at the tip records a deliberate soft one. Linked native parts are exempt. It registers on the part that links it, else at `at` (its ink-box center, native size), else on `part` or the whole ink. The fill compares with the reference's `.fill` (not for a `#N` layer). Sharp-corner count changes across weights are information. |
| `[[nested]]` | `parts = [inner, outer]`, `relation` (`concentric` or `optical`), optional `tolerance`, `skew`, `at`, `radius`; `optical` needs `reason` and `measured` | The wall or gap through each facing corner against the straight run, skew, and clearances built by scaling. |
| `[[overlap]]` | `parts = [a, b]` (omit for `none`), `cut`, `kind` (`single_shape`, `knockout`, `layered`, `none`), `reason` | Two coats of the same tint fail review. Use `layered` for a deliberate overlap of different colors or levels. Older plans with `accepted` still load and must pass the same checks. |
| `[[growth]]` | `axis` (`width` or `height`, one per entry), `cut` (`outline`, `fill` or `both`), `kind` (`artwork`, `text` or `native`), `reason` | Turns that axis's growth findings in that cut (a dimension that shrinks, stays fixed, grows less than the circle or past the cap, or a study outlier) into information carrying the reason (`growth.allowed`), for fixed artwork, a glyph set like type or a part at Apple's measured size. A crowded detail is no exception. The other axis and cut stay checked; an unused exception is `unverified`. A cut that is one native symbol linked whole is exempt by itself. |
| `[[allow]]` | `kind` (a contour finding, such as `inflection` or `onset`, `gap`, `cuts` or a [finish finding](#check-the-finish)), `near`, `radius` (default 40), `cut`, `layer`, `reason` | Suppresses only that contour finding within the radius in every master. With `layer` and no `near` it covers that whole part, such as the crests of a deliberate wave. `kind = "tangent"` also excuses the break in the audit. `kind = "gap"` turns a flagged fill gap near that point into information carrying the reason (`gap.allowed`), and `kind = "cuts"` does the same for a difference between the two cuts (`cuts.allowed`). `width`, `spacing`, `parallel`, `tip`, `continuation`, `construction` and `scale` do it for a finish finding (`finish.allow.KIND`). An unused one is `unverified`. |
| `[[text]]` | `part`, `string`, `font`, `role` | Ties a `shape = "text"` part to its intended string and face. |
| `[[arrow]]` | `family` (`arrow`, `trianglehead`, `arrowshape`), `head`, `shaft` (optional for `arrowshape`), `direction` (degrees clockwise from +x), `source`, optional `attached` (fillable parts), `clearance`, `context` (`free` or `contained`), `peer`, `variant` (`standard`, `compact`, `double`) | Name against family; an `arrowtriangle` used as a head fails; head on the shaft's end tangent; proportions against the family or the closest miniature (`compact` compares a trianglehead with Apple's compact head; a compact chevron has no measured envelope and is `unverified`); mirrored and rotated variants within 1 unit; clearance; a second identical cut. A double-headed arrow declares each head with `variant = "double"` (its shaft has no free tail); one part holding two heads is `unverified`. A shaft end hidden under another part has no terminal to judge. The default clearance of a free arrow is the native separation between parts (59 / 97 / 118, as `[[relation]]`); a contained arrow keeps the container clearance (133 / 97 / 72); a declared `[[relation]]` with the neighbour owns that gap. A contained arrow compares with its `peer`; without one its proportions are only a visual observation. A head part drawn as a path, or `shape = "arrowhead"` on a straight shaft, is a design deviation naming the native source of its family and direction (`arrow.down`, `arrowshape.down`); on a curved shaft (chord turn above 2°) it names the miniature heads or allows `arrowhead`. |
| `[family]` | `name`; `[[family.share]]` with `part`, `with` (sibling recipes in the same directory), `transform` (`none`, `translate`, `rotate90`, `mirror`), `tolerance` (default 2), `placement` (default `tolerance`), `what`, optional `optical`, `cut` | A part shared by construction (the same family part, component or link) passes as such; otherwise the part's contours are compared with each sibling after the transform at masters and intermediates. `mirror` flips the sibling's part left to right about its own center and aligns the centers, so the contour comparison is shape only; `rotate90` turns it either way about its center. Except under `translate`, the part must also keep its place in its symbol (an anchored ink edge on each axis, after the transform), and a mirrored sibling keeps the whole symbol's size; a miss is a deviation, or an observation with `optical`. Only delivered cuts are compared. A missing sibling or part is `unverified`. |

```toml
[[corner]]
cut = "both"
reference = "moon"
source = "Keep the crescent's sharp inner tips, as in moon."

[[corner]]
cut = "outline"
reference = "cloud.moon#0"   # the crescent layer alone
at = [420, -380]             # where its ink-box center sits in this drawing
source = "Keep the drawn crescent's tips, as in cloud.moon."

[[nested]]
parts = ["window", "frame"]
relation = "concentric"

[[overlap]]
parts = ["flake", "cloud"]
kind = "knockout"
reason = "A hidden clear mask before the cloud stops the flake doubling under it."

[family]
name = "charts.axis"
[[family.share]]
part = "axes"
with = ["chart.bar.axis", "chart.line.axis"]
transform = "translate"
what = "The same axes in every chart."
```

## Choose a few peers first

Before the first drawing, describe the subject, view and action. Try the following commands from the drawing workspace.

```sh
sfbuilder refs --subject "a person running up stairs" --board stairs
sfbuilder refs --subject "an open palm" --board palm --json
sfbuilder refs --subject "a hinged clasp" --relationship attachment --relationship opening
```

The [shared artist workflow](../skills/sf-builder/workflow.md#choose-the-construction) separates the pose or identity from the examples used for spacing, weight and construction. Check the chosen family and view. The guide uses words and combinations of cues. For an action figure it also looks up the pose in the public semantic catalog. Use `refs --topics` to list families and `--topic ID` to override the match. If there is no close family, name the peers yourself or choose up to two relationships.

The JSON result includes `guidance` and measured `rows`. Exact existing cuts appear in `guidance.existing`, separate from the automatic style list. An exact fill can exist without an outline. Inspect the original separately when preserving an existing character. Explicit peer names come first and `--limit` can narrow the results. When adjacent words point to two families, check `guidance.ambiguity`. Choose `--topic` or explicit focus rows before sending an image. The first lookup leaves the clean sheet out in that case.

- `peers.png` shows all selected rows at a common type size. Each suggestion names a specific feature to inspect. `guidance.local` lists details whose whole silhouette could mislead the drawing.
- With `--subject` or `--topic`, `--board` automatically makes a clean Regular sheet from up to three suitable rows. Inspect `guidance.focus`. If every example is local, there is no automatic focus image. Choose your own references in that case. `--focus` overrides the selection.
- Where available, `landmarks.png` and `landmarks.json` show local measurements relative to visible height. On a fill, compare inscribed diameters, peak diameters in the same band, clear gaps, center spacing and the lower silhouette. A single-cut figure can show a separate upper disc, its horizontal offset from the ink midpoint and its clearance from nearby ink. Check that the disc is the intended feature and that the scans cross comparable parts. These are drawing aids. Keep the marks out of prompts.
- Paired lookup includes newer fills the Mac can render and keeps the outline if an optional companion is unavailable. Name a particular fill to require it. Missing suggestions are listed in `guidance.unavailable`. Explicit peers, planned rows, focus choices and bases remain required.

Add the following to a new plan, with the actual choices for that design. Keep top-level keys before any table.

```toml
peer = "hand.raised"
peers = ["hand.point.up", "hand.raised.fingers.spread"]

[reference]
"hand.raised" = "Finger pitch and palm taper"
"hand.point.up" = "Curled knuckles and thumb joint"
"hand.raised.fingers.spread" = "Spread of the outer fingers"
```

A `[reference]` table must account for each whole peer with a distinct role. In `refs --for NAME --subject "BRIEF"`, recorded roles win even for an unknown subject. Use `custom:NAME` for a custom override. Unambiguous package-only names resolve to that prefix automatically. Without a role table, the lookup shows the original plan first and adds subject suggestions for inspection. `refs --for NAME` alone keeps the planned selection and the original pairing of older plans.

Choose three whole symbols that might appear beside the new one. Start with its category and look across categories for a similar silhouette, level of detail or layout. Use `peer` for the main comparison and `peers` for the others. A feature can name its own reference. A close match for one part may be a poor guide to the size of the whole.

Judge the outline and fill at 17 and 20 pt in `native/peers.png`. Then read **Overall size** in `measurements.md`. The [size study](SIZING.md) gives the global non-script P95, P99 and hard ceilings printed by `plan`. The check reads visible monochrome ink from the exported SVG, after masks and without margins. **Either axis in any one delivered Small master counts.** `size.large` separately checks for a repeated large footprint and dimension in the Regular aspect group. A single decision covers overlapping signals. Weight growth has its [own check](#check-weight-growth).

```sh
sfbuilder refs --family animals --limit 4
sfbuilder refs --match collision
sfbuilder refs dog cat hare --board wolf --focus dog hare
sfbuilder refs cat hedgehog squirrel --board mammal --focus hedgehog cat
sfbuilder refs car.side suv.side car.rear car.side.rear.and.collision.and.car.side.front --board car.crash
```

`refs` reads the guide's measured indexes and peer sets for system symbols. Numbers follow Ultralight, Regular, Black. The wall is a supported repeated ink width. A dash means weak evidence. Treat growth flags, solid details and asymmetric bearings in context.


The author selects the peers. Search synonyms, viewing angle, action and exact native coverage. For a wolf, use dog for stance, cat for ears and tail, hare for the eye and negative space. For a crash, compare the existing collision symbol with side and rear vehicles before choosing a new view. A custom peer is the better guide to subject and construction when it is the closest drawing or already follows this library's conventions. A system peer still sets the stroke weight and its growth across weights. Record the chosen names in `peers` (`custom:NAME` for a packaged custom one) and the important cue in `note`.

`--board ID` writes one `work/references/ID/peers.png` and `metrics.json`. The board uses installed AppKit symbols at one common scale and adds available fill siblings. Custom rows are compiled with `actool` and drawn by the same AppKit path, labeled `custom`. The system measurements come from the guide snapshot, which can differ from the installed OS. It works before a recipe exists. Use `--for NAME --board NAME` later to reuse its peer list. The ID labels the output folder. It does not perform semantic search. No source SVG is copied. The command never uploads a file.

Use `--focus dog hare` to choose the rows of `focus.png` for a visual prompt. Each name must be on the board. A custom name selects its packaged row. A system symbol newer than the guide snapshot is measured from its cached native master. It renders only those rows in order at Regular, with the outline on the left and an available fill on the right. The sheet uses the original 2× masks at a common scale, without labels or guides. It also writes `focus.outline.png` and `focus.fill.png`, the same rows with one cut per sheet, for an artist that draws one cut per request. Choose row names from the board and inspect the image before sharing. Rebuilding a board clears any focused sheets or annotations it no longer supplies.

For permitted Quiver edits, `refs cloud bird cloud.rain --board cloud.bird --focus cloud cloud.rain --base-svg cloud` also writes just the Regular path to `work/references/cloud.bird/cloud.svg`. It must be a peer on the board. A custom peer qualifies when its template is a single painted path with Small margins.

For derivatives add `--require-base book.closed` to build, check and review. The engine requires a complete, enabled ink link to `book.closed` and `book.closed.fill` in each respective master, allowing translation. A selector such as `--require-base 'wrench.and.screwdriver#mono2'` protects the same paint layer in each cut. Use `NAME:FILL` for a different pairing. Repeat for multiple bases. The check runs before cache reuse. Review the final result for occlusion by other layers.

When a family changes its source at a particular weight, list the three sources in Ultralight, Regular and Black order. A `[0]` suffix requires the first complete exterior group, including its counters, selected by `group = 0`. Supply both cuts explicitly. Use the same string in the plan's `base` list.

### Absolute size exceptions

Work toward a comfortable size beside the planned neighbors. Reconsider detail placement, repetition, overlap and proportions while preserving the gesture and essential counts. Simply reducing the design to the hard limit can leave it crowded or too prominent.

1. Above global P95, `size.peer` requires a planned public Apple `peer` and a specific observation naming both 17 and 20 pt. Explain which feature needs the room beside that peer.
2. Above global P99, `size.compact` requires a [blind trial](../skills/sf-builder/judging.md#resolve-a-finding). Run `sfbuilder compare NAME --recipes DIR --against work/compact --tag compact --size`. The trial must clear all global P99s and reduce each axis above P99 by at least 5% at each affected master. Keep the intended features and stroke quality. Give only the printed blind folder to a fresh reviewer for the 17 and 20 pt comparison with Apple peers. After the reviewer writes `report.json` there, run `sfbuilder judge packet NAME --recipes DIR --size-tag compact` to seal the vote and issue the informed packet. Choose compact on a tie. Keeping the larger design requires the attached judge report, the matching `chosen` letter, `peer`, tag, comparison hash and a specific account of the trade-off. From 95% of a hard limit up, explain the tighter construction you explored in `construction`.
3. `size.ceiling` fails above the width of `house.lodge` or the maximum non-script height for that master. A normal decision, judge acceptance or `[[growth]]` exception cannot clear it. Redesign unless the user has explicitly authorized that exact exception. The limits apply to every subject, including text, logos and linked parts.

**Only after explicit user authorization**, copy `evaluations.NAME.size_request` from the failed `review.json` to a separate JSON file under `work/`. Keep the symbol, both SVG hashes and every listed cut, weight, axis, value and ceiling unchanged. Set `approved_by_user` to true, cite the approving message in `source` and quote the user's specific instruction in `user_instruction`. Never infer permission from a request to make a symbol larger, a general approval of the design or an artist's note.

Run the single-symbol review again with `--size-authorization work/RUN/authorization.json` alongside the usual `--steps 8 --native --decisions work/RUN/decisions.json`. The original failure remains visible with result `authorized`. The other evidence, including the compact trial, is still required. Keep the authorization file with the local review. Installation rechecks it and the exports. The program checks scope and currency. The person recording the instruction is responsible for its provenance.

### Sketch with GPT Image

```sh
sfbuilder refs fish ladybug ant lizard --board octopus --focus fish ladybug
sfbuilder sketch work/octopus/sketch-1/sketch.png octopus
sfbuilder sketch work/octopus/sketch-1/sketch.png octopus --for octopus --recipes work/octopus
sfbuilder sketch work/octopus/pair.png paired --pair --for octopus --recipes work/octopus
```

The [GPT Image skill](../skills/sf-builder-gptimage/SKILL.md) requests a reference-guided sketch and translates its landmarks into contours.

`sketch IMAGE ID` writes `work/references/ID/sketch.png`. It puts dark ink on white or transparency onto a 100-unit grid. It scales the ink to `--height` drawing units, default 1800, and centers it on 0,0. Read landmarks for `points` or `d` from the grid. `--for NAME` overlays the recipe's Regular outline in its own coordinates. Use `--fill` for a single fill. For an equal-cell pair with outline left, fill right and a clear gutter, `--pair` writes both grids under `ID.outline` and `ID.fill`. Check the order first. If the images are misplaced, supply each separately.

With `--for`, open `reconstruction.png` beside the grid. It aligns the visible bounds at equal height and preserves aspect ratio. Red shows lost ink and blue shows added ink. Check the places where those changes alter the gesture or close an opening. `reconstruction.json` records the aspect ratio, component and opening counts and the ink centroid relative to the center of the fitted bounds in units of visible height. These raster observations can change with antialiasing. Use the grid for absolute coordinates and the native proofs for actual size and alignment. Keep the original in `work/` with a separate name. Nothing is traced or embedded.

For a fill or a single `figure.*` recipe, inspect `reconstruction.landmarks.png` too. It applies the reference measurements to the original and the rebuild. Check that both scans intersect the same parts at comparable depths before comparing their numbers. Different poses, overlaps and equipment can move the scan to an unrelated feature.

## Use an existing SF base

First look up the actual source name, the outline, the solid drawing and the closest eligible SF base. The original concept and the final name serve different purposes. For a source icon named `transparency`, use circle.on.circle.intersection.dashed. The SF reference `square.on.square.intersection.dashed` keeps the front rim continuous and shows the rear edge through it in three flat-ended dashes. Reserve `circle.on.circle` for two plain overlapping circles. A spiral binding and a hardback with a visible page block belong to different families.

Use `shape = "symbol"` to link the three Small masters of a standalone SF Giant drawing or a public system symbol. Inspect the egg with `sfbuilder refs custom:egg custom:egg.fill`, then link each cut by name. Packaged artwork needs no separate export.

```toml
metrics = "shell"

[part.shell]
shape = "symbol"
symbol = "egg"
fill.symbol = "egg.fill"
role = "primary"
```

A bare name selects SF Giant’s drawing when both catalogs have that cut. Use `custom:egg` to require the packaged drawing or `system:document` to require the public system drawing. Each prefix applies to just that name. A missing source, layer or weight fails the link. Use the same spelling in `--require-base`, for example `--require-base custom:egg` with `custom:egg.fill` as its fill.

A recipe cannot link its own installed outline, fill or inverse, even for a single layer. When overriding a public system symbol, use `system:NAME` to link the original.

Append `#N` for one zero-based SVG path (`egg#0`, `bee#0`, `custom:bee.fill#0`) or `#monoN` for a monochrome paint layer. A whole packaged drawing keeps its monochrome paint order and cutouts. A selected layer takes its paint from the recipe. For a layered or masked system symbol, select one path or paint layer. Each selection must exist at Ultralight, Regular and Black and produce compatible contours across the weights.

Use `metrics` on an unscaled base to inherit side bearings and vertical alignment. A named component can select one zero-based `contour` in the coordinate system of the whole drawing. Use a zero-based `group` to select an exterior together with its counters. Leave the primary at full size. Uniform scaling is appropriate for an inset pencil or miniature repeated cell. Reserve `counter_scale` for optical sizing of a centered opening.

Set `SFGIANT_SF_SYMBOLS` to a directory to read bare names and system links only from its exported templates. Explicit `custom:` links still select the packaged artwork. Setting it to `native` skips local exports and keeps the ordinary SF Giant lookup before macOS. The cache includes resolved commands and guides, so changing a source invalidates its dependents.



When a linked master needs an extra cubic subdivision to match another weight’s extrema, use `regular.split_exteriors = [[6, 0.141809903], [1, 0.141809903]]` as in the broken link. Supply one zero-based segment index and a parameter between 0 and 1 per selected exterior. For multiple splits or for a counter, use `split_contours`. Each entry gives the zero-based contour and segment in the selected groups before subdivision, then the parameter. In the crossed tools, `black.split_contours = [[1, 3, 0.85978], [1, 11, 0.14848]]` divides two curves inside the wrench jaw. Both forms preserve the original curves.

- For a stack, inspect `capsule.on.capsule`, `square.on.square` and `rectangle.on.rectangle.angled` in both states. Place two complete bases. Clear behind the visible front outline without leaving a strip of air. Only the filled foreground gets a separation. The folders use a disposable mask with `expand` and keep both tabs. Only the front folder has a crossbar, so the rear crossbar cannot double the front rim.
- For a crop, keep the book or document intact and hide only the occupied area. See the pencil and the shredder. The closed-book family keeps the spine and bottom page block. Fit each motif to the remaining cover area, especially in Black.
- Follow the local junction. The supplied triangle has rounded inner and outer vertex returns. At a cut, `triangle.tophalf.filled` has two abrupt 60° changes in tangent. The cylinder split and cube also use distinct intersections. The three-way split preserves the native rim and embeds straight strips in it. Leave such junctions sharp. Use rounds for actual shoulders and free terminals.
- Compare the native symbol and derivative at identical point size, weight, scale and backing factor. Measure ink in the original raster. Never stretch a drawing to fit its cell. In a stack or cropped base, compare each unoccluded component before assessing the overall bounding box.

## Size an inset

Use SF Giant’s existing containers in the client.

## Place a badge

Use the [badge API](https://sfgiant.app/docs/#badges).

## Side bearings

SF Symbols does not center the ink. Each side takes a standard bearing from the edge that touches it, and the same value at every weight. These values come from the Small masters of macOS 27.2.1 (26B131), in drawing units (20.48 per template unit). Values separated by slashes are for Ultralight, Regular and Black. The edge column is what the check classifies.

| Symbol | Left edge | Left | Right edge | Right |
| --- | --- | --- | --- | --- |
| `square`, `folder` | flat | 200 | flat | 200 |
| `circle`, `capsule` | round | 140 | round | 140 |
| `star`, `triangle`, `diamond` | pointed | 160 | pointed | 160 |
| `arrowtriangle.right` | flat | 200 | pointed | 160 |
| `play` | flat | 200 | pointed | 51/29/20 |
| `chevron.right` | pointed | 300/300/320 | pointed | 100/100/80 |
| `sun.max`, `gearshape`, `seal` | pointed or other | 140 | pointed or other | 140 |
| `arrow.right`, `house`, `person`, `heart`, `hexagon` | other | 200 | other or pointed | 200 |
| `paperplane` | other | 120 | pointed | 200 |
| `cloud` | other | 140 | other | 100 |
| `trash` | other | 120 | other | 120 |
| `pencil` | pointed | 180 | pointed | 180 |
| `folder.badge.plus`, `folder.badge.person.crop` | flat | 200 | badge | −152/−122/−83 |
| `person.badge.plus` | other | 200 | badge | −179/−183/−180 |
| `circle.badge.plus` | round | 140 | badge | −150/−156/−115 |
| `square.badge.plus` | badge | −153/−131/−85 | flat | 200 |

Every badged symbol keeps the advance of its unbadged base at every weight, along with the base's bearings. Only the badge reaches into the bearing on its side. Across 379 sampled symbols, 93% of sides keep one value, within 3 units, at every weight.

**Rule.** Give a flat side 200, a full round side 140 and a point 160. A curve or point touches the margin only for an instant, so it can sit closer, as an overshoot. A point on a broader figure, such as an arrowhead or a roof, usually keeps the default 200. Points around a circle, as on a sun, gear or seal, take the circle's 140. Use one value for all weights. For a badge, place the base as if unbadged and let the badge overhang. In the sample, a flat side matches 96% of the time, a round side 94%, a point 80% and any other edge 91%. Overall, 2,107 of 2,274 sides match. The play triangle, chevrons and cloud are deliberate optical exceptions.


## Draw a centered stroke

For a new outline, draw the center of each stroke. The engine expands half the pen width along each normal, following the centered round pen in SF Studio. It keeps the Bézier segments in correspondence across weights.

Start the Small masters at 45, 144 and 290 design units, unless the measured peers that define the subject's construction differ: then start Black at their measured wall (a hexagon lattice peer measures 240) and record it. Keep Ultralight at 45. A crowded Regular can go down to 130. Try Black at 290 in its planned bounds. Where an opening closes, consider widening the feature or moving details apart while preserving the gesture. Combine local changes as needed with simplification, a consistent lighter Black stroke (try 230–250 against measured peers) or modest growth along the tight axis within the [cap](#check-weight-growth). Keep the apparent size in line with the family. On detailed animals, aim for 230. A lower value can preserve a muzzle, ear or paw when measured animal peers support it: the Small Black outlines of `cat`, `dog` and `hare` measure about 186, 194 and 202 units. Record the reference widths, the chosen width and the detail it preserves, and carry that width through the main outline. Record the comparison and verify the exceptions at 17 and 20 pt. Use the same width for all main strokes at that weight. Measure the exported ink at each weight and read the [growth check](#check-weight-growth). A derivative of a native base keeps that base's bounds.

```toml
stroke_width = [45, 144, 290]
outline.topology = [2, 1]
fill.topology = [1, 1]
fill.opening = [40, 110, 180]

[part.frame]
shape = "path"
d = "M -720 -600 L 720 -600 L 720 600 L -720 600 Z"
corner_radii = { 0 = 230, 1 = 230, 2 = 160, 3 = 160 }
stroke = "default"

[part.mark]
shape = "path"
d = "M -240 0 L 240 0"
stroke = "default"
paint = "reverse"
```

- The reversed mark cuts a slot one pen width high. Each `fill.opening` value sets the test disk diameter for that weight. For example, the 40-unit disk must fit inside the 45-unit Ultralight slot.
- A closed stroke uses the same outer contour in both cuts by default. Give the fill its own with `fill.d` or a fill-only part; only the three masters of one cut must share a structure. Set `keep_counter = true` to retain the opening in the fill. Open strokes end in semicircles. Hard turns get round outside joins and trimmed inside intersections. For a smooth inside return, round the centerline first with a radius greater than half the widest stroke.
- `corner_radii` maps zero-based anchor numbers to radii in local units. Anchor 0 is the initial move, 1 is the end of the first segment, and so on. Each radius accepts a scalar or a U/R/B triplet. The engine trims adjacent lines or cubic curves at the tangent contacts. Leave smooth anchors and open endpoints out. When a corner consumes a run, lengthen the run or reduce its radius. Each corner is continuous, as Apple draws it, unless the part declares `smooth = "curvature"`. See [Corners, curves and nested frames](#corners-curves-and-nested-frames). On a walled part keep every radius above the wall (on a stroke, above half the pen). Between two straight runs a smaller one gets a small rounded inside corner. Beside a curve it collapses the offset.
- For a rounded rectangle use `shape = "box"` rather than `corner_radii`. `soft` exists on boxes only: a path or polygon rounds with `radius` or `corner_radii`, which are continuous too, and `inner = "concentric"` builds the counter of any walled part. See [Corners, curves and nested frames](#corners-curves-and-nested-frames).
- Use `ease_curvature = true` for a closed stroke where a change in curvature is visible between tangent segments. The engine spreads the repeated spline knots by the same amounts in all masters and rechecks the resulting rails. This adds two short cubic transitions per segment. For a contour with deliberate corners, also set `smooth = "corners"` explicitly. This keeps the vertices and their incoming and outgoing tangents intact while easing the smooth runs between them. The same joins must be sharp at all three masters. To adjust only the outline, use `outline.ease_curvature = true` and `outline.smooth = "corners"`. Check both the intermediate weights and the size of the exported SVG.
- With `stroke_width`, `stroke = "default"` keeps the final width after local scaling. Numeric `stroke` and `wall` still use local units and must match the shared width after scaling. Give an intentional departure, such as a solid eye, a webbed paw or a variable-width flourish, its own part with a short `stroke_exception` reason. Each appears in the check report. Linked artwork and structural dividers retain their own geometry.
- Inspect the width, normal drift and location in each `bands` entry. Smooth rims are measured across both rails. At a sharp join the round outside arc faces a single inside vertex, so the check uses twice the distance from each rail to the centerline. Review the composed junctions and small native rasters as well. To keep an existing outer edge fixed, use `wall` instead.

## Simplify a contour

Draw with as few anchors as the gesture needs. For a dense Regular draft, try this before expanding the stroke or drawing the other weights.

```sh
sfbuilder simplify --path 'M0 0 C32 0 64 16 88 40 C112 64 128 96 128 128'
# M0 0 C64 0 128 64 128 128
```

The command prints editable `d` data in drawing units. Supply one contour or three quoted contours in Ultralight, Regular, Black order. Use `--pin 1` to retain the first join, repeat for other landmarks, and use `--curvature` for a G2 run. Set indexed corner radii after choosing the anchors. Check the expanded pen again after editing a centerline. Small shifts there can move a tight offset much further.

Build and review always simplify the finished contours after stroke expansion, extrema placement and curvature easing. Each cut keeps one set of anchor indices across all three masters. The engine joins collinear lines, removes straight handles and recovers subdivided cubics. For a close fit it keeps endpoint tangents and bounds the displacement from the original run throughout both weight intervals to **1/16 drawing unit** or **0.1% of the shortest master chord**, whichever is smaller. A fit on a continuous rail has a stricter curvature check. Corners, extrema, stroke terminals, linked shapes, type and verified merges stay protected.

The engine measures the reduced paths, including both sides of a wall or clearance. Check the inner and outer bends, negative spaces and interpolated weights against the original. Leave the construction subdivisions as fine as the offset needs. The recipes and review requirements stay the same.

For an approved drawing made before automatic simplification, set `preserve_anchors = true` at the top of its recipe if the existing SVG must rebuild byte for byte. This protects the expanded control points in both cuts and all three masters. Leave it off for new artwork and remove it when redrawing. The same review checks apply.

## Edit a recipe

A minimal standalone recipe looks like this.

```toml
peers = ["square", "circle"]
symmetry = "both"
outline.topology = [2, 1]
fill.topology = [1, 1]

[part.frame]
shape = "box"
width = [1380, 1460, 1570]
height = [1380, 1460, 1570]
radius = [275, 335, 405]
soft = "continuous"
wall = [45, 144, 240]
inner = "concentric"

[part.center]
shape = "oval"
width = [340, 380, 410]
paint = "reverse"
fill.width = [345, 400, 460]
```

**Coordinates.** Work in drawing units, x right and y down. Place related parts on one plane. The engine centers the visible monochrome bounds on the H center, moves them up by `dy`, and assigns `left` and `right` bearings independently. Both default to 200. Round sides often start at 140. Negative overhangs are valid. A 144-unit wall exports as 7.03125 Small SVG units.

**Weight and state.** Numbers can be scalars or three-value U/R/B arrays. Override any drawing field in increasing precedence, shared, weight, state, then state and weight together. For example `outline.black = { scale = 0.91, x = 27, stroke = 123 }`. The two cuts may differ in components, negative spaces, placement and proportions. Within one cut, keep corresponding parts, commands, winding, extrema, starts and rendering roles compatible. Choose the busiest Black cross-section first. Check its counters while [choosing the main stroke](#draw-a-centered-stroke) and shaping the local contour.

**Reuse.** `family = "preserve"` reads `families/preserve.toml` and merges recipe fields by name. A part can take `component = "fruit"` from `components/fruit.toml`. The family establishes the initial back-to-front order. Overrides retain their slots, new parts append. One level of each keeps dependencies explicit. Disable a part in a cut with `outline.enabled = false` or `fill.enabled = false`.

| Part fields | Meaning |
| --- | --- |
| `shape = "symbol"` | Packaged or system symbol. See [linking and placement](#use-an-existing-sf-base). Append `#N` to link one SVG path, such as `folder.badge.plus#2` (the badge disc) or `#3` (its plus). Use `#monoN` to take all the paths sharing a monochrome paint layer in their common coordinates. For example, `wrench.and.screwdriver#mono2` keeps the wrench exterior, both openings and the round pin together. Use `contour = K` to select one contour. |
| `sharp` | `[[x, y], …]`: the part's deliberate vertices in its local coordinates before placement. Only breaks within 8 units of them may break tangent; every other break above 2° on the contour still fails. On a stroked part the break is on the expanded outline, not the centerline: a join's round outside never breaks, and its inside corner lies (w/2)/sin(θ/2) from the centerline vertex along the bisector (w the pen, θ the angle between the two segments). That point moves with the pen, so give it per master (`ultralight.sharp`, `regular.sharp`, `black.sharp`). Prefer it to a layer-wide `smooth = "corners"`. |
| `settle` | On a linked part, flatten a handle that bulges up to this many units (1 to 2, default 1) past its endpoint, when one master has a turn the others lack. The fork uses 1.5 for the shoulders of Apple's Black fork. Only control points move, so the bulge disappears without moving a node. |
| `arc_start`, `arc_end` | For a linked convex ring centered on the origin, trim the original inner and outer curves between two rays. Measure clockwise in degrees from the right. Use a positive sweep under 360°, such as 350 to 410 for an arc across zero. |
| `dashes`, `dash_gap` | Split that arc into equal angular sections with radial ends. With more than one dash, give a positive gap in degrees. Keep matching landmarks across all masters. The dashed intersection uses the same contour for the rear ring and the dashes. |
| `shape = "divider"` | `across` names a preceding frame. Place a horizontal bar at `y` with `height` embedded halfway into each wall. Clearing spans the entire solid face. |
| `shape = "box"` | Centered `width`, `height`, `radius`. `soft = "continuous"` draws Apple's rounded-rectangle corner: one cubic per corner, handle about 0.65 of the corner's extent, curvature at the tangent point about 0.4 of its mid-corner peak. Use it for new work. `soft = "g2"` ramps curvature from zero over two cubics; it bulges when nested, so keep it to a lone frame. `soft = false` is a circular fillet. The default `soft = true` draws the same corner as `"continuous"`, and eases the counter of a `wall` in its own frame. Only under `smooth = "curvature"` does it keep an older arc, whose curvature is zero at the join but nearly full a few units later, and fail the onset check. |
| `inner` | `inner = "concentric"` on a part with `wall` builds the counter from the outer corner's frame and anatomy, as Apple nests rounded rectangles, instead of an offset or radius subtraction. Not with `counter`. |
| `shape = "text"` | Lettering from a system font. See [Set lettering](#set-lettering). |
| `shape = "arrowhead"` | A native-proportioned head at the end of an authored shaft. See [Draw arrows](#draw-arrows). |
| `shape = "polygon"` | Regular `sides` about the origin at `circumradius`, with the first vertex pointing up. An optional `radius` rounds every corner, continuously. |
| `shape = "oval"` | Centered `width` and optional `height`. Rotation preserves corresponding extrema. |
| `shape = "path"` | `d` uses one explicit absolute M, L, C, S, Z contour. S reflects the preceding handle. A polyline can take `radius` to round its bends with continuous corners. |
| `shape = "spline"` | `points = [[x,y], ...]` gives interpolated knots. Closed splines wrap smoothly. An open spine has natural ends. Override a whole point list with e.g. `black.points`. |
| `stroke` | Expand a [centerline](#draw-a-centered-stroke) with a numeric width or `"default"`. A stroked spline is open unless `closed = true`. |
| `taper = { start, end }` | Draw an open, smooth centerline (`path` or `spline`) as a stroke that narrows on purpose. The two widths multiply `stroke`, or are drawing units without one. Each takes one value or a U/R/B triplet. The width changes evenly along the line. Ends are round, with continuous curvature. `butt = "start"`, `"end"` or `"both"` cuts an end square, only where other ink hides it. The thin end must be 60% of the thick one or less, and at least 24 units. The finish check notes it as declared, without an `[[allow]]`. |
| `wall` | Inset a closed silhouette for the outline. `keep_counter = true` retains the opening in fill. Optional `counter` supplies a hand-drawn closed path measured against the same target. |
| `divisions` | Fixed cubic subdivisions for normal offsets, default 1 on boxes and ovals, 2 otherwise. Increase for a complex bend. Use the same count across weights. |
| `flip` | Reflect a linked symbol once about its own `"vertical"` axis (left to right) or `"horizontal"` axis (top to bottom) before rotation and placement. This keeps the counters and the selected groups in register. |
| `half`, `mirror` | Reflect a half-path into one closed silhouette, or copy an entire placed part across the drawing origin. Use `"vertical"` or `"horizontal"`. |
| `sectors`, `copies` | `sectors = 3` joins three clockwise rotations of one open `d` into a single closed contour before filleting. `copies = 3` repeats a complete placed part, including any mirror, around the origin, as separate layers (`blade`, `blade.1`, …): copies that overlap double translucent paint, so use `sectors` or merge them with `[merge.NAME] parts = ["blade"]`. |
| `angle`, `scale`, `x`, `y` | Clockwise degrees, uniform scale, then translation. Scale includes wall and stroke widths. |
| `above`, `below`, `left_of`, `right_of` | Name one earlier part. A signed `gap` places facing bounds along that axis. Negative means overlap. Use the remaining coordinate for the other axis. A text part is placed as one block by the bounds of all its glyphs. |
| `paint` | `"ink"` draws, `"clear"` erases and `"reverse"` draws in outline and erases in fill. A knockout reveals the real background. Use `"replace"` to clear behind a visible part before painting it, e.g. a secondary island inside a primary motif. |
| `reveal`, `opacity` | `reveal = true` paints a clear part in the hierarchical, palette and multicolor modes and keeps it a hole in monochrome. `reveal = "multicolor"` paints it in multicolor alone. In multicolor a part left in tint stays a hole, and black or white marks stay holes in the other modes. Add `opacity` for a mark that only tints the background in multicolor and is solid in the hierarchical and palette modes: `testtube.2` cuts its marks from the liquid and paints them `white` at `0.5`. |
| `behind` | Name an earlier part to draw this part immediately behind it, including its copies and clearance masks. Use `outline.behind` or `fill.behind` when the order differs by cut. This also works with a part inherited from a family. |
| `hierarchy_order` | Draw lower integers first in hierarchical and palette modes. The default is `0`. Ties keep the usual paint order. In potion.fill, `-1` puts the liquid behind the glass stroke while preserving the purple edge in multicolor. |
| `clearance` | Zero occludes a rear stroke inside a front ring. Positive expands a clearing silhouette before painting the front. Use `fill.clearance` for a separated solid foreground. On a stroke the clearance is the whole centerline stroked at pen + 2 × clearance, so `clearance = 0` clears only to the centerline and a small closed stroke must keep both rails. Drawn parts only: around a linked part, use `expand` on its clear mask (a smooth exterior only) or draw a `paint = "clear"` part. |
| `role`, `color` | `role` is `primary` (default), `secondary` or `tertiary` and drives hierarchical opacity and palette order. `color` is the multicolor token, default `tintColor`: `white`, `black`, `labelColor`, `secondaryLabelColor`, `tertiaryLabelColor` or `system{Blue,Brown,Cyan,Gray,Green,Indigo,Mint,Orange,Pink,Purple,Red,Teal,Yellow}Color`. This is every named token in the macOS templates. A typo fails with the likely token, such as `green` → `systemGreenColor`. For a hue without a system token, `color = "#DFBC90"` exports a fixed `custom` fill. Check it in both appearances because it stays the same in Dark Mode. Override either per cut, as in `fill.role = "tertiary"`. `reveal = true` paints a reversed motif in hierarchy and palette. With an explicit contrasting color it also paints in multicolor. A tint-on-tint motif stays transparent there. Use `reveal = "multicolor"` with a contrasting color to paint a reversed detail only in multicolor, keeping the opening in monochrome, hierarchy and palette. Revealed `white` and `black` marks always behave this way. See [Color the layers](#color-the-layers). |
| `motion` | Motion group, default 0. By-layer effects move group 0 first. Groups must run 0, 1, 2 … without a gap. See [Animate the layers](#animate-the-layers). |
| `rotate`, `pulse` | `rotate = true` spins the part with Rotate By Layer. `pulse = true` makes Pulse highlight it alone. A part's `clearance` mask rotates with it. |
| `variable` | Variable color step from 1, the order the part lights. The exporter writes Apple's thresholds. Steps must run 1 … n with at least two. |

Two layout fields go with rotation, both top-level keys before the first `[part]` table. `anchor = [x, y]` is the pivot in drawing units. It defaults to the centroid of the rotating ink. Override it per weight, as in `black.anchor = [0, -310]`. `clockwise = true` or `false` sets the preferred direction.

**Merge.** A top-level `[merge.NAME]` table with `parts = ["core", "arm"]` (and an optional `note`) turns every layer of those parts into one layer named NAME at the first part's position. One part that draws several layers (copies, or a link that splits into a ring and a handle) may be merged alone. The boundary is split at the exact crossings of the authored curves and only the outer pieces are kept, so the result is still made of the recipe's own Béziers. The parts must agree on role, color and motion, and must cross the same way in every master and at the sampled intermediate weights. Otherwise the build fails and says how to make the crossings agree, or to keep the parts separate with `paint = "replace"` on the upper one (a shaft whose end moves across the head's segments between masters is the common case). The merged layer is named NAME: a `badge` that names a merged part fails the build until it names the merge (or the merge starts with the badge's name, as `lens.glass` for `lens`), plan `[[element]]` entries keep their part names, and a `[[feature]]` names the merged layer. Each part keeps its own `smooth` and `sharp`: merging never excuses a break in a part, and the corners where the parts cross need no declaration. Use it to stop [doubled opacity](#avoid-doubled-opacity) inside one visual shape.

## Corners, curves and nested frames

Measurements are from the Small masters on macOS 27.2.1 (26B131); see the [drawing guide](DRAWING.md#7-native-measurements) for counts and exceptions.

- **Read corners from the ink.** `sfbuilder corners NAME` classifies every visible corner of the composed ink: `notch` (two lobes of one outline), `junction` (two outlines meeting), `cusp` (a sharp counter tip), `counter` (a rounded counter corner), `point` (a convex extremity, with its radius in pens) and `crop` (a square cut end). Masks and overlaps count, hidden nodes don't. Copy the reference's classes into a redrawn part, mark its intended vertices with `sharp`, and record the corners the design depends on with `[[corner]]`.
- **Round bends. Keep intersections sharp.** [Choose the construction](../skills/sf-builder/joins.md#decide-the-inside-corners) before drawing. Continue the two inside edges of a T, Y or crossing to their intersection. An outer cap may be round at the same joint. `square.split.2x2` has twelve sharp divider contacts and four rounded frame corners. All sixteen inside corners of `square.grid.2x2` follow separate frames.
- **Measure the missing point.** `sfbuilder corners NAME --recipes DIR` lists setbacks and softened clefts. The junction check follows the straight flanks through a fillet, a bevel with rounded ends or a chain of facets. It shifts each flank into the ink by half a local bar width and looks for three or more arms meeting at the same center. A relief cut wraps around the point and crosses both extended edges. Measure the bar away from that cut. A hub between spokes (`app.grid`) keeps its own contour. Any two masters can establish a joint when the measured wall grows by at least 40% and does not shrink between matched masters.
- **Distinguish a grid from perforations.** When rounding consumes the flanks of a split frame, the frame axes and adjacent cell bounds recover their intersections. If the openings stay circular throughout the sampled weights, `junction.perforations` asks for a visual decision. A plate of punched circles need not be redrawn with square holes. If the opening has straight sides at another weight, check the same divider contacts through Black.
- **Review the result.** A setback larger than both 5% of the wall and 2 drawing units raises `junction.rounded`, even when the path turns sharply at the ends of a bevel. The review checks each master and blend. A point that cannot be located on a confirmed joint produces `junction.missing`. Lost evidence blocks approval. When a nearby vertex suggests movement, the reviewer must locate the joint. A distant point cannot answer for it. `junction.coverage` calls out an unmeasurable planned construction. A count of holes alone prompts inspection, since keys and perforations can be round. A missing promised intersection is unverified.
- **Inspect the cleft.** A chord across two lobes and the slopes of the shoulders locate a valley like the top of `heart`. A smooth valley in that position raises `notch.rounded`. A cleft established in two masters that loses its tip elsewhere raises `notch.missing` at the projected tip. Check whether a notch or a flowing waist is intended. Shallow or irregular contacts can escape inference. Use a registered peer or a local `[[corner]]` to protect a required point. The part’s `sharp` list permits tangent breaks. `pointed = true` compensates for a rolling disk’s reach.
- **Keep a deliberate exception.** See [inside corner exceptions](../skills/sf-builder/judging.md#inside-corner-exceptions). The review requires a tagged, hashed sharp alternative and the exact affected sites, including an intersection declared round. It remeasures both exports, checks the same parts and openings through the weight range and confines changes to the listed corners. It rebuilds the comparison sheets at drawing and text sizes. The independent judge receives the same four-role checklist for every delivered cut. The validator reconciles the answers with the construction after the judge submits the report.
- **Rounded rectangles.** Apple joins each straight to its corner with G1 and an eased onset: one cubic per 90° corner, handles about 0.62–0.67 of the extent, curvature at the tangent point 0.25–0.5 of the mid-corner peak. An endpoint G2 test fails every Apple rounded rectangle, and passes a corner that is a circle with a step. With `soft = "continuous"` the box's `radius` is the corner's extent, not a circle's radius.
- **Corners the engine rounds.** `radius`, `corner_radii` and a default box draw that corner too. It keeps the tangent points of a plain arc of that radius, so nothing but the corner moves. Past a right angle it eases less, and beyond 140° or with no straight run beside it (the end of a pill) it stays round. Both edges of a stroke or wall are eased, which leaves up to 3.5% more ink on the diagonal of a corner. `soft = false` keeps a box circular, and a part with `smooth = "curvature"` is left as it was. Corners written by hand in `d` are never touched. `SFB_EASE_CORNERS=0` draws the old arcs, to compare a drawing with its earlier version.
- **Nested corners.** Apple nests frames on one corner frame: the inner corner's extent is smaller by about the wall, with a floor in Black, and the wall through the corner is never thinner than the straight wall and 1.5–8.5% thicker at its middle. `inner = "concentric"` builds that counter. A gap or clearance is an offset (`clearance`, `expand`), never a scaled copy. `[[nested]]` measures it.
- **Counter tips.** Derive a counter by offsetting its outline, never by scaling or redrawing it. Where a tip's exterior radius is below the wall the offset resolves to a point, as Apple's moon (exterior 14 / 44 / 79 against walls 45 / 144 / 290), star and book tips do; `wall`, `inner = "concentric"` and a closed `stroke` resolve it (the consumed run becomes a 1-unit flat, so masters stay compatible). Where the exterior leaves room, Apple's frames keep a floored radius (rectangle Black r 44 at an exterior of 0.88 wall).
- **Smooth runs.** Along one flowing contour, keep smooth joins between the deliberate corners. `smooth = "curvature"` (or `ease_curvature = true`) declares G2 continuity on an organic run. The contour check samples exact curvature along every visible curve, not only at joins, and reports `tangent`, `jump` and `reversal` at joins, `s_bend` (the edge turns at least 24° one way and straight back within 150 units, beside a curvature step), `abrupt` (curvature at a line join above 0.2 of the bend's peak), `onset` (a circle-like step), `inflection`, `ripple`, `flat`, `short_straight`, `kink`, `ink_corner` and `junction` (strokes meeting at an angle), and `cap_poke` (a hidden round cap showing). On a declared layer `tangent`, `jump`, `reversal`, `abrupt` and a strong `onset` (above 0.5) fail; a milder onset, `inflection`, `ripple` and `flat` are review items, since continuity is declared but fairness is the eye's call. On undeclared layers a visible tangent break above 2° is information through 2.2° and fails beyond that; an `s_bend`, a reversed lobe (`inflection`) and a circle-like step on a rounded-rectangle corner ask for review; ripples, flat spots and short straights are information (`observed`). A hand-written `path` or `spline` also asks for review at a `jump` where a curve runs into a stretch five times tighter that turns less than a corner (45°), and at an `abrupt` corner drawn as a plain arc from a radius of 90 / 120 / 187. Apple eases corners that large, as `radius`, `corner_radii` and a box do. A turn in a stroke's centerline declares only its own corner, so a break over 2.2° and up to 30° beside a curve on that stroke still fails at the three masters (between them a round join drifts 2–4° off its rails). On a `smooth = "corners"` part a break above 30°, or between two lines, is a corner; 15–30° beside a curve is a review `kink`, and 2–15° is information. Declare a vertex with `sharp`, and a deliberate bend or wave with `[[allow]]`. An `ink_corner` asks for review only where a stroke ends in the other part (a shoulder), and is information where two outlines merely cross. A `cap_poke` asks for review when at least 1 unit of cap outline and thickness shows past a host that runs past the end. Apple's continuous corners start at about 0.4 of their peak, so a `soft = "continuous"` box under `curvature` fails `abrupt`: keep such boxes at the default policy. With `ease_curvature` on a `smooth = "corners"` layer, the deliberate corners keep their breaks (small 2–15° breaks are review `kink`s) and the smooth joins are judged as declared. Linked native parts report only what the recipe added. Jumps are measured against the local bend's peak, so export rounding does not read as a step.

## Set lettering

A part with `shape = "text"` takes its outlines from an installed variable system font, never from pasted path data. Record the same part in the plan's `[[text]]`.

```toml
[part.label]
shape = "text"
text = "1.9"
font = "rounded"          # "mono", "default", "compact-rounded" or a font file
size = [700, 720, 712]    # cap height, scalar or U/R/B
stem = "match"            # the symbol's stroke, or explicit U/R/B numbers
tracking = 20             # drawing units after each advance
align = "cap-center"      # or "baseline"
superscript = true        # or subscript; or the name of the base text part
grid = 2                  # columns of an equal-advance grid (mono)
```

- **Reversed lettering.** When a single enclosed opening pinches the join of a letter with its stem, set `counter_fit` on the clear text part. Each of the three entries gives a uniform scale and horizontal shift in drawing units, as in `[[0.875, -16], [0.733, -20], [0.685, -26]]`. The font supplies both contours. The outer contour and spacing stay fixed. Check the opening and the weight of the join at 17 and 20 pt. The font record includes the adjustment.
- **Face.** Rounded (`SFNSRounded.ttf`) by default. Mono (`SFNSMono.ttf`) for binary, code and technical grids. `default` (SF Pro) only when the peer uses it: several of its glyphs are single self-overlapping contours and fail.
- **Weight.** Per master the weight axis, then the grade axis beyond the heaviest weight, is chosen by bisection so the vertical stem at that size equals the target. `stem = "match"` uses the symbol's stroke (47 / 142 / 272 reproduces Apple's `1.circle`). Apple's lettering stems follow the symbol's stroke, not the font's named weights, so small letters run two or three named weights heavier than their master and Black single glyphs are heavier than Rounded Black. Size and stem are the only controls: nothing is scaled unevenly, and Rounded has no width or optical-size axis. The static font files are not point-compatible across weights; the engine reads the variable fonts.
- **Placement.** Advances plus `tracking`, never ink boxes. Each glyph becomes one layer per exterior with its counters as holes. `x` and `y` move the whole text, and `above`, `below`, `left_of` or `right_of` with `gap` place it as one block beside an earlier part. Beside its own base, a sub- or superscript placed with `right_of` or `left_of` and no `gap` takes the font's spacing: the side bearings plus `tracking`.
- **Superscript and subscript.** `superscript` or `subscript` (the same setting) sizes the mark from its base and gives it a heavier stem than plain scaling: 1.67× / 1.60× / 1.52× the scaled stem target at U/R/B, which reproduces the small 1 that Apple draws identically in `textformat.subscript` and `textformat.superscript` (41 / 131 / 250). That factor comes from one symbol; check the result at 17 pt. Place a subscript below the baseline with `y`. Its stem is the lettering check's, so the composition check does not also judge it as a thin secondary stroke. A mark and its base are one line of type: the font spaces them, so the parts' gap (55 / 85 / 105) and a `separate` relation's native envelope and growth do not apply (Apple's subscript keeps 180 / 141 / 92). They must stay one pixel apart at 17 pt @2x, and a declared `gap` range still holds.
- **Checks.** A part declared in `[[text]]` but drawn as a path fails. Provenance (font file hash, axes, glyph ids) rebuilds the outline within 0.5 units, or the review fails. A fallback font, glyph 0 or an axis out of range fails the build; a missing font is `unverified`. The stem must be within 10% of the target, counters must stay open at Black and 17 pt, Mono keeps equal advances, and text inside a container keeps the text clearance. A part whose `stroke_exception` describes pasted font outlines is flagged.
- **Limits.** Measured with Rounded at a 272-unit Black stem, `A`, `Q`, `s`, `t` and `4` cannot be built: cutting their overlapping loops would move ink, so the build fails. SF Mono's lightest weight gives a stem near 0.094 of the size, too heavy for Ultralight lettering. Report such a glyph. Choose an explicit lighter `stem` for that master and disclose it, or change the design. Never trace or approximate a letter.

## Draw arrows

Three native families must stay apart in drawing and in name. Measurements are U/R/B on macOS 27.2.1 (26B131).

| Family | Head | Measured | Cuts |
|---|---|---|---|
| `arrow` (`arrow.down`) | Open chevron, round caps, 90° apex | Shaft 44 / 162 / 328, head span 1133 / 1200 / 1339 | One |
| `arrow.trianglehead` (`gobackward`) | Solid triangle, rounded tip and back corners, apex 74–80° | Shaft as `arrow`, span/stroke 15.6 / 5.4 / 3.1, length/span 0.67–0.70 | One |
| `arrowshape` (`arrowshape.right`) | Broad enclosed silhouette | Tail 0.40 / 0.43 / 0.50 of the head span, head 0.48 / 0.51 / 0.57 of the length, wall 44 / 134 / 250 | Outline and fill |

`arrowtriangle` (apex about 52°, length about equal to span) is a separate symbol, never an arrowhead. Link before drawing: miniature or curved heads are single contours of native symbols, linked with `symbol = "NAME#N"` and `contour = K`: `gobackward` contour 0 (span 392 / 488 / 560), `arrow.trianglehead.down.viewfinder#1` contour 0 (474 / 532 / 676), `rotate.right#1` contour 0 (343 / 413 / 524) and `arrow.triangle.turn.up.right.diamond#1` contour 1.

For a curved shaft, squiggle or turn, `shape = "arrowhead"` builds a head from the family table: `family` is `chevron`, `triangle`, `curved` or `mini`, `stroke` is the shaft's, `direction` is one angle for all masters (clockwise from +x) and `size` scales the span (0.2–3). Its origin is the chevron's centerline apex, or the middle of a triangle's back edge, where the shaft ends (up to a third of the head length inside it). On a curved shaft Apple turns the head off the end tangent by about the chord turn; `sfbuilder arrows NAME --recipes DIR` prints each stroked part's end tangent. A chevron's arms are 1.02 / 0.97 / 0.92 of the shaft, so with `stroke_width` the head takes a `stroke_exception`.

**Which family.** Measured on the catalog's straight arrows (head type read from the native masters): 109 of 119 standalone arrows use the chevron, the other 10 being small `arrow.trianglehead.*.viewfinder` arrows; badges keep the chevron (17 of 18); among combined names spelled `arrow`, 68 symbols draw chevrons and 26 draw triangleheads, which sit in tight or shared space (`iphone.and.arrow.left.and.arrow.right.inward`, `person.and.arrow.left.and.arrow.right`, `arcade.stick.and.arrow.up`, `water.waves.and.arrow.up`) with smaller heads (median span 530 against 659 at Regular) on shorter arrows (727 against 869). Circular and rotating arrows are triangleheads (137 names against 60 legacy plain spellings). An arrow entering a container keeps the chevron (`square.and.arrow.down`). Use the trianglehead where the arrow is small, curved or squeezed beside another object, the chevron where it stands alone or has room.

A linear `arrow` or `trianglehead` is one cut unless it is attached to a fillable shape (`[[arrow]] attached`). An arrow inside a badge or container is not free-standing: name its native `peer` or set `context = "contained"`.

## Avoid doubled opacity

Two coats of a 30% tint reach 51% opacity at their intersection. In Light Mode the join looks darker, and in Dark Mode it looks brighter. The effect can show even at full view opacity because macOS supplies a translucent primary color. Applying opacity to the finished view preserves any join already in the drawing.

SF Builder assigns overlapping, compatible paths to one paint layer per rendering mode. It keeps the original curves, counters and path indices at every weight. The same paths can share one monochrome fill while keeping separate colors or hierarchy levels. A mask, an opposite winding or a different motion can prevent a shared fill. In that case the front group in the final paint order can clear matching ink behind it. If a different color or level could be erased, including between masters, resolve the conflict in the recipe.

SF Builder records automatic clears in a comment at the end of the SVG style sheet. Keep the comment with the exported artwork. Retagging restores the original paths, preserves explicit masks and `paint = "replace"`, and recomputes automatic clears for the new roles and motion groups. Trimming masks uses the same original layer assignments.

On macOS build 26B131, the native renderer sometimes combined separate layers of one color automatically. A clear-behind anywhere in the symbol disabled that behavior. The live template viewer draws the declared paint layers individually. Check the exported memberships even when the native preview looks clean.

For explicit control, choose the construction that fits the drawing.

1. One contour per detached glyph (the `cloud.snow` flakes). Use `sectors` or `[merge.NAME]`. Use `copies` for repeated parts that keep their own editable paths.
2. A hidden clear-behind mask just before the front part (`square.on.square`, `person.2`, `cloud.moon.rain`). Use a `paint = "clear"` part with the front's silhouette, ordered before it and in its motion group.
3. A visible clear-behind on the overlapping parts of one level (`snowflake`). Use `paint = "replace"` on parts that share a motion group.

The asset compiler counts invisible masks in the image bounds, so a long tail can move a centered symbol. SF Builder trims these masks across the three masters, matching the bends and checking the opening through the blends. Layers visible in any rendering mode keep their contours. A mask that misses the paint entirely can drop out of the export. The layers still composite separately.

A cut that ends flush with the silhouette can leave a gray line or a dot. Run it a little past the ink. Where the trim meets paint, the exporter keeps up to one template unit (20.48 drawing units) along an edge or half that at a single point, such as the kite tip. A flat edge gets the same clearance when a later stroke sets the frame up to one template unit beyond it, as the shredder’s strips do below the hidden page. If a shorter end survives intact at one weight, keeping the complete Regular end can prevent a curve from bending across the opening. That exception stops at one pixel at 20 pt and 2× (51.2 drawing units). Trimming never lengthens a path.

If trimming would change the opening, SF Builder keeps the original mask when the frame stays centered. Review reports extra reach as [`frame.overhang`](../skills/sf-builder/judging.md#centered-frames). If retaining the mask would pull the frame off center, the build names the layer, weight and end to fix. Close that end flat just past the painted edge, keeping the opening at full width. Simply shortening a round-ended stroke can pinch it closed.

The vector check reads back the exported paint groups at the masters, intermediate weights and shipped positions. The native check renders the compiled asset with primary in both appearances and translucent tints including 30%. In multicolor mode it compares black and white foreground tints at the same opacity. Fixed colors stay the same, so a black detail cannot be mistaken for doubled tint. Inspect `native/alpha.png` at 64 pt and 3×. A same-level overlap or a patch of doubled pixels blocks delivery, even without a plan declaration. Inspect edge-only marks separately for antialiasing. A written exception cannot clear doubled paint.

## Color the layers


- **How much is colored.** 6,633 symbols (69%) are tint only. 1,724 add only neutral details: `white`, `black` or a label color, mostly a white mark on a tinted fill such as `0.circle.fill`. 1,292 (13%) use a real hue. Of those, 1,253 use one hue, 25 use two and 14 use three or more (`rainbow`, `paintpalette`, `lightspectrum.horizontal`). 591 colored symbols keep a tint layer beside the hue.
- **Tokens by layer.** `tintColor` 17,066, `white` 2,516, red 776, blue 271, green 240, orange 215, yellow 119, `tertiaryLabelColor` 92, fixed-hex `custom` 91, `labelColor` 64, cyan 58, `secondaryLabelColor` 44, indigo 33, gray 31, `black` 13, pink 12, purple 8, brown 7, teal 3, mint 1.
- **Meaning colors.** Among colored symbols containing the word, `plus` is green in 110 of 121, `minus` red in 76 of 76, `xmark` red in 63 of 63, `questionmark` orange in 57 of 57, `checkmark` blue in 119 of 129, and `exclamationmark` red (112) or yellow on a warning triangle (59). `trash`, `bell`, `calendar` and `heart` are red. The object carrying the badge stays tint.
- **Subject colors.** Green: `leaf` (7 of 7), `tree` canopy, `lizard`, `battery` charge. Brown: `tree` trunk, `briefcase`. Red: `heart`, `cross`, `gift`, `ladybug.fill` with black spots. Yellow: `sun.*.fill`, `star`, `sparkle`, `bolt`. Cyan: rain under `cloud.*.fill`, `house`, `icloud`. Indigo: `folder`, `hourglass`, `bed.double`, `moon.circle.fill`. Gray: `paperclip`, `gear`, `lock`, `fork.knife`. Orange: `flag`, `mic`, `airplane`, `clock` hand. Purple, pink, teal and mint together appear on fewer than 20 symbols.
- **What stays tint.** Shapes 0 of 55, fitness 2 of 393, indices 12 of 1,074, arrows 29 of 655, editing 4 of 167. Apple also leaves most animals and food tint: `cat`, `dog`, `bird`, `fish`, `hare`, `tortoise`, `ant`, `pawprint`, `carrot`, `cup.and.saucer`, `wineglass`, `popcorn`, and `flame`, `drop`, `snowflake`, `moon`, `mountain.2`, `globe`. Enclosed variants such as `sun.max.circle` stay tint even when the bare glyph is colored.
- **Hierarchy.** Layers: primary 11,599, secondary 7,485, tertiary 1,944. Per symbol: primary with secondary 5,250, primary only 2,413, primary with tertiary 1,752, all three 75. In partly colored symbols the tint layer is secondary 924 times and primary 17 times, so the colored mark leads, as in `folder.badge.plus`. Of the 31 symbols with two or more hues, 16 keep every hue at one level (`tree`, `rainbow`) and 15 split them across levels (`cloud.sun.rain.fill`: cloud primary, sun secondary, rain tertiary). WWDC21 "What's new in SF Symbols" states the rule: a separate shape is secondary, and a shape enclosed inside another is tertiary.
- **Outline and fill.** Of 2,690 pairs, 421 are colored in at least one cut. 352 use the same hues in both. 39 add color only in the fill, mostly weather such as `cloud.rain.fill`, and 29 only in the outline. White appears in 1,505 fills and 193 outlines. 2,421 of the 2,524 white layers are knockouts in monochrome, painted white in multicolor: the mark inside `plus.circle.fill`. A natural subject keeps its cuts as true holes: `leaf.fill`'s vein and `tree.fill`'s branches show the background. A neutral container holds colored contents in `cross.vial.fill`: `tertiaryLabelColor` at tertiary behind a green revealed cross at primary.
- **Appearance.** System tokens adapt to Dark Mode and accessibility (HIG, SF Symbols). `black` appears on 3 non-localized symbols, always beside a second color: spots on the red `ladybug.fill`, and the clapper of `movieclapper` with white stripes. In AppKit, `preferringMulticolor()` draws tint layers black. SwiftUI resolves them to the accent color, so the review renders color through SwiftUI.

Sources: the generated templates, `symbol_categories.plist` in CoreGlyphs, Apple's HIG page on SF Symbols, and the WWDC21 sessions "What's new in SF Symbols", "Create custom symbols" and "SF Symbols in SwiftUI".

### Choose a color for each part

Set `color` and `role` on every new drawing without being asked. Decide per part with this rule.

1. Keep `tintColor` for interface glyphs, controls, arrows, text, shapes, devices, logos and generic containers. Do the same for a subject with no particular color, such as a dog, cat, person, car or building.
2. Give a status mark its meaning color and leave the marked object tint. Add is green, remove, delete and error are red, a question is orange, a warning triangle is yellow and a checkmark badge is blue.
3. Color a subject people associate with a color, even when Apple's nearest peer is tint. A lobster and an octopus are red, a clover is green, a rubber duck is yellow. When several colors are plausible, pick one characteristic, tasteful hue, such as a blue butterfly. Where Apple colors the native equivalent, follow it: `calendar` is red, `phone` green, `at` blue.

Use one hue, or two when the subject has two materials, as in `tree`. Neutral parts and white details don't count. Reserve three or more hues for a rainbow or palette. Split layers by color, then rank them. The identifying part is primary. Supporting parts are secondary: a stem and leaves, a pot, or the tint base under a colored badge. A part enclosed inside a solid shape is tertiary. Keep every part primary when no part identifies the subject alone, as in `tree`. Use the same colors in both cuts. In the fill, a cut through a natural subject stays a true hole, as in `leaf.fill`. A mark revealed on a solid enclosure uses `reveal = true` with `color = "white"`, as in `plus.circle.fill`. It stays a knockout in hierarchy. Colored contents in a neutral holder use `reveal = true` on a `tertiaryLabelColor` holder, as in `cross.vial.fill`. A colored mark reversed out of a tint face must differ from the accent. A green handset reads on a tinted book. A blue @ vanishes with the default accent, so keep it a knockout in the fill. Use only system tokens. Use `black` only on top of a color, like the spots of `ladybug.fill`, since it vanishes in Dark Mode. Never paint a body white. An island inside a colored motif may need `paint = "replace"` to avoid blending two hierarchy levels.

| Subject | Token |
| --- | --- |
| Leaves, stems, grass, a plant, a clover, a frog; add, charging | `systemGreenColor` |
| Wood, trunk, soil, a clay pot, a fence, a waffle cone, a hedgehog | `systemBrownColor` |
| Heart, rose, lobster, octopus, cherry, chili, strawberry; calendar, delete, error | `systemRedColor` |
| Pink blossom, a piggy bank, frosting | `systemPinkColor` |
| Sun, star, sparkle, bolt, lemon, a bee, a rubber duck; warning triangle | `systemYellowColor` |
| Flame, carrot, orange, pumpkin; question | `systemOrangeColor` |
| Rain, ice, water, a gem | `systemCyanColor` |
| Sea, blueberry, a butterfly; checkmark badge | `systemBlueColor` |
| Night, sleep, folder, hourglass | `systemIndigoColor` |
| Grape, eggplant, lavender | `systemPurpleColor` |
| Metal such as a clip, gear, lock or cutlery | `systemGrayColor` |
| Neutral holder such as a jar, vial or clipboard | `tertiaryLabelColor` |

- A rose has a red bloom at primary and a green stem and leaves at secondary. Its fill cuts the petal curl as a true hole. Keep the curl short. A hook inside a small Black outline closes at 17 pt.
- A lobster has one red layer at primary that includes its claws and legs. Its eyes and shell segments are holes.
- A potted plant has green leaves at primary and a brown pot at secondary. Draw the soil line as a cut.
- A bee has a yellow body with black stripes revealed on it, a `labelColor` head and neutral wings.
- A refresh arrow, a magnifying glass or a dog stays tint. The first two are controls and a dog has no particular color.

Check the result in `native/colors.png` from `review NAME --steps 8 --native`. It shows monochrome, hierarchical, palette and multicolor at 20 pt in light and dark.

## Animate the layers

SF Symbols animates a custom symbol from per-layer annotations in the template's CSS. These findings come from Apple's documentation, the macOS 27.2.1 system templates, actool in Xcode 27.2 and AppKit frames recorded on the compiled symbols.

| Annotation | Effect | Template |
| --- | --- | --- |
| `-sfsymbols-motion-group:N` | By-layer effects move groups in order. Group 0 moves first and layers in one group move together. Frames of Bounce By Layer confirm this. | v5 |
| `-sfsymbols-always-pulses:true` | Pulse By Layer highlights only these layers. Without any, Pulse affects the whole symbol. | v5 |
| `-sfsymbols-variable-threshold:T` | The layer is active once the value reaches `T`, the first step above 0. Otherwise it is dimmed. Apple's spacing is 0, then `(round(100·(i−1)/n) + 1) / 100`: 0, 0.34, 0.68 for three steps. | v5 |
| `-sfsymbols-always-rotates:true` | Rotate By Layer spins only these layers about the rotation anchor. Without any, the whole symbol rotates. | v5 CSS, anchor v6 |
| `<g id="Anchors">` with `{Weight}-S-rotate-anchor` circles | Pivot per Small master in template points. The system interpolates other weights and scales. | v6 |
| `.defaults {-sfsymbols-rotates-clockwise:…}` | Preferred spin direction. Other keys set Wiggle and variable mode defaults. | v6 |
| `data-clipstroke-keyframes`, `-sfsymbols-variable-draw` | Draw On, Draw Off and Variable Draw guide points. | v7 |

- **Version.** Template v7 files state "Requires Xcode 26 or greater". WWDC24 ties the v6 features to SF Symbols 6 and Xcode 16. actool keeps `always-rotates` from a v5 file but drops its `Anchors` group, so a v5 rotor spins about the default pivot. The exporter stays on v5 and writes v6 only when a part rotates, an `anchor` is set or `clockwise` is set. The package's iOS 17 and macOS 14 targets compile v6 and v7 without warnings. The SDK makes Bounce available from iOS 17 and macOS 14, Rotate, Wiggle and Breathe from iOS 18 and macOS 15, and Draw On from iOS 26 and macOS 26. An earlier system can't request an effect it lacks, so the extra annotation is inert there.
- **Default pivot.** Without anchors a symbol spins about the center of its guides: midway between the margins and midway between baseline and capline. A windmill tagged without anchors swung its sails about a point below the hub.
- **Order.** Motion order is separate from paint order. Apple gives the base group 1 and the addition group 0: `plus.circle`, `folder.badge.plus`, `bell.slash`, `square.on.square`, `cloud.bolt`. Animals, vehicles and tools stay in one group: `hare`, `ladybug`, `car.side`, `hammer`. Sequences number each step: `wifi`, `speaker.wave.3`, `cellularbars`.
- **Separate parts.** Apple splits a part from its object when it acts on its own. Arrows ringing a mark rotate at secondary in group 1 while the mark pulses at primary in group 0: `dollarsign.arrow.circlepath`, `lock.rotation`, `clock.arrow.2.circlepath`. Arrows inside a container rotate and pulse at primary in group 0: `arrow.clockwise.circle`, `arrow.triangle.2.circlepath.icloud`. A mark in a bubble pulses first at primary: `exclamationmark.bubble`, `questionmark.bubble`, `quote.bubble`; `text.bubble` moves each line, then the bubble. Swap arrows move before the objects they connect: `rectangle.2.swap`. Emitted water sits at secondary in group 1 with variable steps outward: `shower`, `sprinkler.and.droplets`, `humidifier.and.droplets`. A knob gets its own primary layer but shares its track's group: `switch.2`, `lightswitch.on`, `slider.horizontal.3`. Lone arrows and plain objects are one layer: `arrow.triangle.2.circlepath`, `bubble`, `cloud`, `drop`, `spigot`, `sink`.
- **Clearances.** A clear-behind mask in another group than the part it separates moves out of phase. Rotate By Layer then cuts moving gaps through the base. The SF Symbols app's default numbering, one group per layer in reverse order, causes exactly this, as in the earlier `windmill.fill`. The recipe check fails such a clear part. It treats a clear part as a clearance when one group painted over it covers it within 240 drawing units. A wider hollow or crop belongs to the shape it cuts.
- **Rotors.** The check needs the anchor inside the rotor's bounds. The default anchor is the centroid of the rotating ink, which is exact for evenly spaced blades. A ring with a gap or arrowhead needs an explicit `anchor`.
- **Layer tags.** `-sfsymbols-layer-tags` holds the source symbol's name in system templates, and a name or a 64-bit hex hash in exported templates. Magic Replace appears to match layers by it. This is inferred, not verified. The exporter writes none and existing tags are kept.
- **Draw.** Without guide points, Draw On and Draw Off fade a custom symbol instead of drawing it. The keyframe format is undocumented. The exporter doesn't write it. Annotate a drawing path in SF Symbols 7.

The native pass records `.rotate.byLayer` and variable values 0 and 1 for every cut that declares them, and writes `native/motion.png`. Rotation passes when the animated frames change only inside the disc the rotating layers sweep about the anchor, mapped through the still ink bounds. `outside_px` counts the pixels that move elsewhere. Variable color passes when value 0 draws less ink than value 1.

### Choose motion groups


1. Move a single object as a whole: an animal, vehicle, tool, fruit or building. Keep every part at `motion = 0`, even when color splits it into layers.
2. Move the addition first. An inset, badge, slash or front object takes group 0 and its base group 1. Add `pulse = true` to an inset or badge so Pulse highlights it alone.
3. Give each step of a sequence its own group and a `variable` step from 1, in the order it lights: waves, signal arcs, bars, dots and rays. `wifi` lights the dot first. `speaker.wave.3` moves the speaker first, then the waves outward.
4. Spin a rotor with `rotate = true`: windmill sails, fan blades, a propeller, a gear, a wheel or refresh arrows. Draw it as separate parts centered on its hub and keep the rest in another group. Set `anchor` for a ring with a gap or arrowhead, a clock hand or any lopsided rotor. A symbol that spins whole about an off-center point needs only `anchor`. Add `clockwise` when the motion has a direction. Apple leaves the hands of `clock` still. Spin them only when turning time is the point.
5. Keep a clearance with the part it separates. A `clearance` follows its part. Give a separate `paint = "clear"` cut the same `motion` and `rotate` as the part painted over it. A hollow or knockout that belongs to the base keeps the base's group.
6. Split a part out only when it acts on its own, as in the measured peers under Separate parts above. Without a peer, keep the symbol whole.

A split must leave the monochrome fill unchanged. Parts that overlap with opposite winding, like a knob that cuts into its track, stay together.

- A windmill has a tower at `motion = 1`. The sails and hub take `rotate = true` with their clearances, anchored on the hub.
- A desk fan spins its blades only. The cage and stand stay at group 1.
- A speaker with three waves has the speaker at group 0 and the waves at groups 1–3 with `variable` 1–3 from the inside out.
- A folder with a person inside has the folder at group 1 and the person at group 0 with `pulse = true`.
- A fountain keeps its basin at group 0. The jets and the two rows of drops take group 1 and `variable` 1–3.


## Check fill gaps

A gap that separates parts in a fill is 60 / 100–120 / 120–130 at Ultralight / Regular / Black (`policy.FILL_GAP`, ±7%), the rule of Apple's SF Symbols designers; native separations measure about 62 / 98–117 / 120–130. Most of the growth is Ultralight to Regular, so between masters the range is interpolated through Regular. A wider gap needs a recorded reason. A short mark or stripe reversed out of a solid starts at the pen in Ultralight and may be thinner at Regular and Black, down to 40 / 64 / 60 (`policy.MARK_GAP`; `wrench.adjustable.fill` 40 / 66 / 61, `screwdriver.fill` 42 / 68 / 135, `ruler.fill` 42 / 69 / 98). A divider keeps the pen only where the outline draws the same line (the split family 44–46 / 144 / 270, `pill.fill`). Outlines of overlapping same shapes connect (see `[[relation]]`).

The `gaps` check measures every channel of air of roughly constant width in the delivered fill at the three masters, inside one part as well as between parts, on the ridge of the air's distance field. It classes each one from geometry: a **separation** (open at both ends or around an island), a **mark** (ends inside the ink, an enclosed slot, or a recipe's erase part cut across one painted part), a **divider** (the outline draws the same line; judged from the floor up to that line, 10% over at Ultralight and Regular and 14% at Black as Apple's own run, or the gap where the line is thinner), a **glyph** (a figure reversed out of the fill: a linked symbol, text, a part declared `glyph = true`, or a figure standing clear in air the outline leaves open; information when heavier), a **pattern** (three or more equal parallel channels at a regular pitch), **spacing** (air the outline keeps between the same two walls, identical ink, or air that narrows at every heavier master), a **counter** (a window or a wide notch in the silhouette) or **tapering**. A gap inside an intact linked Apple part at Apple's size is information naming its source (`gap.inherited`); a finding's id is its class and place, and its message names the masters that are out. A separation or mark wider than the range, or narrower than its floor, is a design deviation (`gap.separation`, `gap.mark`) naming the widths, the targets, the parts and whether a number on an erase part sets it; a mark between its floor and the gap is information; a channel whose masters disagree is a review item (`gap.unclassified`). Air between two overlapping `[[element]]`s is left to the relations default and air between parts a `[[relation]]` names to that relation. Record an exception with `[[allow]] kind = "gap"`, `near` and a reason. On 300 untouched native fills 62% of separations and 93% of dividers are quiet and 23% of symbols raise a deviation: Apple's stacked plates open to about 150 at Black and some detail lines are thinner than the gap; under this rule those need a reason too.

## Check the finish

The `finish` check reads the composed ink and the parts at the three masters. A finding names the cut, the weights, the part and the place. Some ask for review and some are information. The limits come from random SF Symbols, measured the same way.

| Finding | Asks about | Natives |
|---|---|---|
| `finish.width` | A rim at least 3 widths long, or a band drawn as one closed path, whose thickness varies by 1.5 or more | 0.6–1.2% |
| `finish.spacing` | A channel between two parts, at least 5 widths long, that opens to 2.5 times its necks. From twice it is information | up to 0.3% |
| `finish.tip` | 2 pens of ink or more behind a point, or an opening that closes half a pen before its sides meet with extra ink behind it | 0.4–0.7% |
| `finish.continuation` | Information only: a contour that bends inward by 20° or more across a gap, or two curved strokes that meet at 45–60° | 0.6–1.5%, gaps only |
| `finish.construction` | Repeated arcs that miss one ellipse, or a seam that bows two ways in one cut only. A raw path for an even band or a counter is information | 0.1–0.3%, arcs only |
| `finish.scale` | A scaled part whose pen was scaled with it | not measurable |
| `finish.parallel` | Information only: two sets of long edges up to 20° apart in a drawing of three directions at most | 0.4–0.6% |

The last column is the share of native symbols that draw the finding, over three samples of 1,500, without those that show letters or digits. Type swells its strokes, and with it `finish.width` reaches 2.3–3.3%. A `text` part is not asked about. All that ask, with the curvature of hand-written paths, come to 3.9–4.8%.

A band that ends in a point, such as a tail, a leaf or a horn, tapers and is left alone. A rim that widens where a second stroke leaves it, or where it grows smoothly into a solid, is reported as information. One that widens up to a corner where it meets a body asks. Strokes that meet at less than 45° are `contour.junction`.

Fix the drawing, or record a deliberate case in the plan:

```toml
[[allow]]
kind = "width"
layer = "brush"          # or near = [x, y] and radius
reason = "The brush stroke swells on purpose, as a calligraphic mark does."
```

A `stroke_exception` accepts a hand-written band or counter of even width, and nothing else here. An allow that matches no finding is `unverified`. Linked Apple parts are not asked about. `measurements.md` lists the places. The marked proof circles those that ask, and the independent judge answers them after the first reading.

## Check that the cuts match

A pair is not a mask and its inverse. Apple moves the hare's eye and legs between its cuts, and each cut should look its best. What Apple's pairs seldom do is lose a feature. The `cutmatch` check aligns the cuts at Ultralight, Regular and Black, then compares both the silhouette and interior lines.

- **A feature only one cut has** (`cuts.missing`): a notch or a point with nothing like it in the other cut. It may move, soften or change size and still count as the same. Missing at two masters or more it is a design deviation, at one a review item, since a heavy line can close a notch on its own.
- **The largest distance between the silhouettes** (`cuts.distance`) is a review item above 80 / 120 / 150, about the 97.5th percentile of 2,168 native pairs, and information below that. A recurring shift in the same part at two weights may still merit a second look. Keep an optical change that helps the solid preserve its gesture.
- **A broken outline** (`cuts.open`) can hide in a technically closed SVG path. The check finds a substantial opening to the exterior under a filled face at two or more masters. Check whether an overlap or other deliberate interruption explains the missing rim. This observation alone never requires the two cuts to match.

For silhouette checks, fill gaps, a `[[relation]]` declared for one cut and an unmodified Apple symbol linked in both are not flagged. Record a deliberate silhouette difference with `[[allow]] kind = "cuts"`, `near` and a reason. A plan that delivers one cut skips the entire comparison.

### Interior lines

When a line inside the outline becomes a gap in the fill, compare where it runs and which way it leans. For example, a post can be vertical below an eave and slope inward above it. The roof and the wall are separate stretches. `cuts.interior` marks both cuts in blue and lists the weight, location and difference in `measurements.md`. `review.json` records both points in their own recipe coordinates. They need no design exception. The independent judge can be asked to explain a particular region after recording the first reading. A deliberate change, such as merging the base of a chess piece into its body, can look right.

The check samples facing edges of the visible ink after masks. It compares straight stretches at least 96 units long that overlap along at least half the outline line. It reports an angle difference from 8° when the centerlines diverge by at least 20 units over that stretch. A gap can sit beside the original stroke or move up to 5% of the symbol’s longer dimension. Beyond that, it reports the offset, or a missing gap if no nearby match exists, only where solid fill covers a sustained line. Check curves, short marks, tapers and details that change form by eye. This runs in `check` and `review` without preparing the advisor.

## Check weight growth

`growth` is a review check and a command. It measures each delivered cut's visible monochrome ink after masks, without side bearings, at Ultralight, Regular, Black and Apple's shipped in-between weights, and compares the ratios with the guide's screened native study (`bin/guide/data/selection.csv`, one vote per retained public name) for the cut's aspect group at Regular: tall below 0.8, wide from 1.25, compact between. In the original 591-symbol study the median Black master is 17.3% wider and 16.8% taller than Ultralight (middle half 12.8–24.0% and 12.8–21.4%). Apple's growth scatters widely, so symbols of one size in Ultralight differ a great deal in Black. The check holds a new drawing to the plain `circle` and `square`, read from `bin/guide/data/masters.csv`: the circle's net growth (1.128) is the floor, the square's (1.135) is what a drawing with room keeps to, and the cap is the study's upper quartile, 1.24 in width and 1.21 in height.

The floor is a plain ratio. The cap and the square's growth are counted against a dimension no smaller than the circle (1525 units in Ultralight). The stroke adds the same units to a dimension of any size, so in the study a dimension under 900 units grows by about 200 units and one of 1500 to 1800 by about 240, which is 24–38% of the first and 14–15% of the second. A short or thin dimension may therefore gain as many units as a circle-sized one at the cap: 366 in width and 320 in height.

| Finding | Status | When |
|---|---|---|
| `growth.shrinks` | deviation | A width or height falls below 0.99 of its size at a lighter weight, at either step (Ultralight→Regular, Regular→Black) or between two shipped weights. |
| `growth.fixed` | deviation | Black and Ultralight differ by less than 0.1% on that axis. |
| `growth.below_base` | deviation | A width or height grows less from Ultralight to Black than the floor. The long side of a wide or tall cut may hold back, as the width of Apple's `rectangle` does (1.046): it is recorded as `below_floor` on `growth.measured`. |
| `growth.cap` | deviation | A width or height grows past the cap. Redraw Black within the cap. |
| `growth.spare` | review item | A width or height grows 0.03 more than the square while the audited Black master is not out of room and would keep its narrowest space at the square's growth. The spaces are the gaps between parts, the counters and the bays of the opening inventory. Scaled to the square's growth with its strokes unchanged, the narrowest would measure about `(width + 290) × scale − 290`; the growth is spare when that still clears the default 105 gap, or when the master has no space at all. It names the space and the projected width. |
| `growth.room` | review item | The audited Black master is out of room (parts under the default 105 gap, an opening that lost more than 15 of its 100 unit disk, or a relaxed `min_gap` or `opening`) while an axis is still under the cap. It lists the signs and the axes with room. [Consider local changes](#draw-a-centered-stroke) even when growth is available. |
| `growth.pinched` | information | The same signs appear with no axis available for growth. Check the feature at text size and consider reshaping it locally. The underlying opening or spacing check keeps its own verdict. |
| `growth.outlier` | review item | A ratio grows less than the study's fence (1.5 interquartile ranges) allows. |
| `growth.large` | information | A step ratio grows more than the fence. |
| `growth.measured` | information | The sizes, the step and net ratios and the group's quartiles. |
| `growth.exempt` | information | Every part links one native symbol whole, unscaled and in a fixed place, so the cut keeps Apple's growth. |

An exception is local and names one of three kinds: `[[growth]]` with `axis` (`width` or `height`), `cut` (`outline`, `fill` or `both`), `kind` and a `reason`. `artwork` is a logo or other fixed artwork, `text` a glyph set like type that keeps the text's height, and `native` a part or frame that keeps Apple's measured size. It turns that axis's findings in that cut into information that carries the reason (`growth.allowed`); the other axis and cut are still checked, and an unused exception is unverified. An excused axis is also left out of `growth.room` and `growth.spare`. On 360 held-out native cuts six (1.7%) carry a deviation, each a real fall of one dimension between two masters: two currency signs, `ellipsis.curlybraces`, `filemenu.and.cursorarrow` and both cuts of `key.2.on.ring`. The floor and the cap are deliberately stricter than Apple's own practice: of the 591 baseline symbols 127 grow less than the floor and 162 grow past the cap, so 320 (54%) lie within both.

```sh
sfbuilder growth work/build/work/drafts/svg/NAME.svg work/build/work/drafts/svg/NAME.fill.svg [--json]
```

## Review exceptions

**A successful build or check does not approve artwork.** `review` exits 0 for `passed` or `passed_with_deviations`, 1 for failure and 2 for `review_incomplete`. Only the two complete verdicts set `passed: true`. The per-pair `technical` field describes technical coverage independently of `visual`. Check-only runs retain their diagnostic exit convention and write `checks/NAME.design.json`. The engine cannot certify that someone actually looked at an image.

A **technical failure** (`failed`) must be fixed. No decision overrides it. A **design deviation** (`deviation`) needs the evidence in the template. For stroke and spacing choices give a reason with a peer or measurement. A **visual observation** (`requires_review`) needs a note from a real look at the named place. Missing coverage (`unverified`) keeps the review incomplete. Information rows (`observed`) keep their location and need no answer. Read them when a region looks wrong.

Exceptions are recorded locally, next to what they excuse, never by loosening a threshold: `stroke_exception` and `optical` on a recipe part, `sharp` vertices, and in the plan `[[allow]]` for a contour finding, a fill gap, a finish finding or a difference between the cuts, `[[corner]]`, `[[nested]] relation = "optical"` with its measured ratio, `[[relation]] gap` ranges and `[family.share] optical`. Each needs a sentence of reason and is visible in `review.json`.

1. Run `sfbuilder review NAME --recipes DIR --native --steps 8`. The first review normally exits 2. Inspect both cuts and the reference family, following [visual review](../skills/sf-builder/judging.md). In `marked/NAME.png` orange marks design departures, blue marks inspection or missing coverage. Read `measurements.md` for the main comparisons, `review.json` for every finding and its evidence, and `checks/*.json` for the individual probes. The original status stays in `status` and the resolution goes in `result`.
2. Repair technical defects. Resolve missing measurements with a better window, another feature-specific method or a corrected plan. Apply the [small-size stop rule](../skills/sf-builder/judging.md#diagonal-samples) before changing a drawing to address a raster finding.
3. Copy `decisions.template.json` into scratch. Enter `keep`, `revise` or `reject`. Describe the 17 and 20 pt results separately. An observation has a list of exact `ids` and a `note`. Split a group when needed, using the first ID as the key. A group cannot absorb an unrelated feature, failed requirement or missing measurement. For a measured stroke or spacing choice, write the reason in `decision` and a public Apple symbol name or measurement in `comparison`. For example, use “The lighter wall leaves the center legible at 17 pt” and “185 units leaves 330 inside the ring”. Other exceptions retain the fields in the template. For a batch combine the per-page name entries in one file.
4. Repeat the exact command with `--decisions work/RUN/decisions.json`. This checks the decision and any attached trial or judge evidence again. It can reuse measurements and native images when the exports, recipe, plan, references, settings, validator, rendering environment and proofs still match. A changed or missing proof requires fresh validation. A plain native review always runs the probes. Installation still remeasures the reviewed exports. Keep the plan history and resolved reports. Validator versions track the code the review runs. Comments and docstrings alone leave the basis intact.
5. For delivery, give the visual decision to an [independent judge](../skills/sf-builder/judging.md#independent-judge) when available and authorized: `sfbuilder judge blind NAME --recipes DIR` writes an anonymous folder per cut under `work/blind/` for a reviewer who knows nothing about the symbol, and `record ID` keeps each answer before more is shown. Then `packet NAME --recipes DIR` builds a short brief for this subject and pose. Each cut needs a structural reading. A useful adaptation can change an outline in the fill. Give its visible benefit. Run `sfbuilder judge check NAME --recipes DIR`. On exit 2 follow the printed job. The same judge answers measured questions, including material evidence that could otherwise be missed during a local repair. Findings name one weight, the affected weights as a list, or `all`. A fresh reviewer independently checks a consequential keep when requested. The lead resolves disagreements. Repeat `check` until it prints the verified hash. After verification, `decisions.json` attaches the final report as `"judge": {"round": N, "report": "<sha256>"}` with `answers` or `residual` for each finding. A judge's `revise`, `reject` or `unverifiable` verdict, or an unanswered blocking finding, keeps the review incomplete. Without a judge, or without a blind first look, the summary says so.

Start with `text.png` in the review folder. A named run uses the pair name, and a multi-name selection uses a stable set ID. Larger batches paginate six pairs at a time. The CLI prints the actual folder. Inspect Regular and Black, both cuts, at 17–24 pt first. Check `masters.png` for contour character. The portable proofs approximate Small layout. Native checks add `native/text.png`, `masters.png`, `weights.png`, `roles.png`, `colors.png`, `peers.png` and `report.json` under the native folder, plus `motion.png` for animated cuts. `colors.png` renders each cut through SwiftUI in all four modes, light and dark, Regular and Black at 20 pt 3×, with tint resolved to the accent color as in an app. `alpha.json` and `alpha.png` are the opacity witness: each cut rendered offscreen at 64 pt 3× with a translucent foreground (monochrome, palette and multicolor at reduced alpha, `.secondary` and `.tertiary` in light and dark, hierarchical) on a transparent background, with pixels painted twice marked red; it records the macOS and Xcode builds. `sizes.png` shows every cut at 11, 13, 17, 20, 22 and 28 pt, at 2× and 3×, light and dark, in Apple's nine weights. For a composite, the review reports its secondary scale, wall and layout against the native envelope as observations; compare it with comparable native composites named as plan peers in `peers.png`. When the composition check asks for it (a side-by-side or stacked layout, or a measurement outside the native envelope), `review` writes `composition.png`: the delivered cuts beside the plan's peers and comparable native composites on one baseline at 17, 20, 28 and 96 pt (AppKit with `--native`, vector outlines otherwise). A page of several pairs writes `composition.NAME.png`. It is listed among the proofs.

A nonzero exit means review is incomplete. Fix invalid input or incompatible topology at the reported part first. For optical findings, `exceptions.png` marks the first affected location per feature, including blends. Use `review.json` to see which sheets belong to this run. The per-asset `checks/*.json` records every sample drawing, band extrema, side, segment, Bézier parameter, design coordinates, normal drift, join errors, topology, coverage and narrowest gap. Rebuild the one pair after editing. Rerun its family if a shared component changed.

- `topology = [parts, holes]` counts visible monochrome regions and counters. Set it independently per cut to catch missing features even at Regular. Otherwise Regular sets the comparison. Declare `symmetry` as `vertical`, `horizontal`, `both` or `none` against visible bounds.
- Both sides of walls, expanded strokes, cuts and clearances are sampled through lines and bends at most four units apart. Review starts beyond 5% width error or 5° normal drift. An offset cusp needs a broader bend. At exposed joins, a tangent break above 2° starts a finding unless the vertex is declared `sharp`. A numerical miss within 10% of the limit is a note, so 2.1° is reported and 2.3° fails. The same band applies to local stroke and clearance measurements. On a limit expressed as an error, the band applies to that error. A 5% drift becomes a note through 5.5%. Fully covered corners need no correction. A boundary visible in color or at another hierarchical level still counts. Structural checks, missing cores and absolute size limits remain strict. `smooth = "curvature"` also fails the continuity [contour findings](#corners-curves-and-nested-frames) on that part's visible edge. `smooth = "corners"` lifts that failure from a whole layer but still asks about a 15–30° break beside a curve; prefer `sharp`.
- Linear blends at `--steps 8` land exactly only on Light. Apple's named weights sit at 0.2258 (Thin), 0.6667 (Light), 1.18 (Medium), 1.3183 (Semibold), 1.5 (Bold) and 1.7642 (Heavy) on the Ultralight (0) → Regular (1) → Black (2) scale, measured on 26B131; the audit also inspects these shipped positions.
- `opening` is a disk diameter, default 100. A vanished or split core, or lost reach above 15% of the diameter, flags a pinched counter. Set it to the meaningful feature size. For an intentional sharp intersection, `pointed = true` accounts for the geometric reach a disk must lose at a wedge, only up to the two tangent contacts. A vanished or split core still fails. `min_gap` defaults to 55/85/105 between separate visible masses. In a fill, a gap the outline also draws as a line at that width is held to that line (or the pen where the measured line is thinner than the cut) less 7%, not to `min_gap`: a reversed 45 divider passes at Ultralight, a 45 cut the outline does not draw fails. Between masters such a gap is held to the blend of the masters' floors there. In a fill an enclosed slot that is such a gap (a separation, mark or divider at or above its floor) is held to the gap rule, not to the `opening` disk; `gap_counters` in the check JSON lists them. `min_ink` optionally sets the minimum remaining wall between an enclosed hole and its exterior or another hole. Read `rim` in the check JSON for its width and position, even on hand-drawn knockouts. `junction_limit` defaults to 1.65 times the incoming width for overlapping walls and strokes. Large solid fields are excluded. Change the local construction before changing a limit.
- The native pass stages disposable symbol sets, compiles for iOS 17 and macOS 14 minimums, checks all nine weights, three scales and four modes at 96 pt, then tests 17/20 pt monochrome at 2× and 3×. Connected components use 8-neighbor ink and 4-neighbor background. Only Ultralight 2× can use the secondary 25% or 75% count alone (`threshold_sensitive`). Keep the original renders and all counts.
- At 17 and 20 pt a 50% count can also change with the grid. For `sampling_limited` the engine can register the actual sample against its 6× render. The measured pixels must agree with integrated coverage, with connected ink and visible support for every part and counter. For both ink and air, require at least 25% contrast in a cell and more than half a pixel across that cell and its stronger neighbor on each axis. Every point in an opening must lie within one sample pixel of supported air in that same opening. This allows one weak cell at an end or two between supported stretches. A taper may also end in a partially covered cell below 25% air when the preceding cells fall from over half to at least a quarter air and the 6× render confirms the end there. From Regular through Black, a counter reduced to isolated dots at 50% ink or split into substantial islands even at 75% ink still fails. A sustained closure, filled counter or broken stroke at any weight still fails. A disputed 6× tip needs independent evidence at 24×. No number of passing renders cancels a real loss. Inspect Black and the affected weights at 17 pt beside peers and record a note per group.
- **Diagonal counter tips.** The raster check examines the original masks. At a sharp corner under 90° in any enclosed opening, such as the fork of a crutch or a cell of a lattice, one antialiased pixel may touch its own opening diagonally. It must lie within one pixel of its acute point. The adjacent pixel must connect it to that core below 75% alpha, within 20 percentage points of the tip pixel’s coverage. Each intended opening needs its own core and every piece of ink must keep its own place. Proven tip pixels are set aside before the other rules judge the sample, so a tip cannot cancel the Ultralight 2× recovery or `sampling_limited`. An Ultralight 2× raster that loses a thin line does not count against its 3× sample.
- **Matching an enclosed tip to a finer render.** When the single-mask test cannot explain a diagonal pixel, a single-piece glyph can also use the independent 24× text or 8× display render. Both flanks of a measured sharp point must diverge into the same opening. Only one partially covered pixel per isolated region can qualify, and both neighbors across the diagonal must be partially covered. After registering the entire glyph, a four-connected path in that same opening must cover at least a quarter of each of the two pixel footprints. An isolated pixel in the fine render cannot supply the path. The original counts and witnesses stay in the report under `corner_samples` for visual inspection. Linked artwork and separate gap failures do not use this check.
- **A stroke meeting a linked wall** can create an acute corner that the wall alone lacks. At 17 or 20 pt, if the linked parts pass alone, one such tip can go to `corner_samples` for inspection even when its alpha interval exceeds 10%. The interval must match the threshold sweep exactly. Of the 25%, 50% and 75% masks at 2×, 3× and 6×, only the 50% mask at either 2× or 3× may differ. Both text renders must agree with the 6× coverage. A separate gap failure or an overshooting stroke still blocks delivery.
- **Exterior clefts.** The exterior check follows both sides of a sharp vertex in the composed ink until they open by a full pixel diagonal. This distance bounds the chain of diagonal steps. A very acute point can need more steps than a broad one. The opening must widen continuously. Medium and Large allow for the optical shift of an apex relative to the Small master. The local path test stays the same. A stretch one diagonal long that opens at less than a quarter of the preceding average rate is treated as a narrow throat. A slot can still have a real sharp tip where the sides spread apart before reaching the slot. Check the remaining channel separately.
- **The path to the margin.** Each extra region in a 2×, 3× or 6× sample must occupy one or two pixels and lead out along the cleft, possibly through another verified region at that point. Every step needs a side-connected air path through the same pixel footprints in an independent render at four times the finest density. At 17 and 20 pt retain 2×, 3× and 6× plus that 24× reference. At 96 pt retain 2× plus the 8× reference. Only on the reference grid may a cluster span up to four pixels per axis, the width of one finest-sample pixel. A cluster larger than two pixels needs an additional vector check. A single transient end pixel in this reference must join exterior air within its 10% alpha band at the same taper.
- **Tilted tips.** A clean, narrow wedge angled away from 45° can leave a larger region or put ink on the next outward diagonal. A plausible vector alone is insufficient. Keep the original curve if coverage confirms a grid effect. Report any unresolved weight, scale, size and masks. Rotating a stroke to the pixel grid, adding a stub or rounding the cleft changes the design and can hide the cause.
- **Check the vector coverage.** For a larger reference cluster, a fully clear tip pixel or a single fully opaque neighbor, the projected drawing must show a connected strip of air across the patch. It must cover at least a quarter of every disputed pixel and the next outward pixel. Coverage must agree with the raster at every site, including both neighbors. A saturated value must agree within two alpha levels out of 255 with the drawing and within four levels with the integrated reference where available. Two fully opaque neighbors still fail.
- **Nested openings.** Every opening needs a distinct core in its remaining air. If a counter surrounds a dot or a ring, exclude the entire inset when locating that core. The hole inside a nested ring has its own core. A cleft on an inset inside a closed ring leads to enclosed air and cannot use the exterior proof.
- **Edge coverage.** Register the images once by ink centroid and spread. Integrated coverage must fit within 10% of the total ink and one third of full alpha at every pixel. If only antialiased pixels exceed the peak limit, the checker can average four symmetric placements of the integration box a half pixel from its center across the whole image. For each failed pixel this estimate must reduce squared error on the surrounding ring two pixels away, excluding all failures and their immediate neighbors. Both original limits still apply. The report retains the original peak. The masks, alignment and paths stay fixed.
- **Thin strokes.** For Ultralight 2× text only, if the 50% mask loses a thin stroke, every surviving hole still needs an explanation. The 25% mask must resolve the whole design with each extra at a verified cleft. Ink connectivity and the separate cores must hold through 13 consecutive thresholds. Both higher text densities and the fine witness must independently preserve the openings. The 2× recovery requires the original box integration and its tighter limits. This does not waive an interior counter failure.
- **Review the actual curve.** [Inspect the diagonal samples](../skills/sf-builder/judging.md#diagonal-samples) in `measurements.md` and give `corner_samples` a visual observation. A local kink, a pinhole, a closed gap and an unexplained break still need investigation. Preserve the gesture instead of optimizing the number of verified samples.
- A one-pixel extra counter away from those intersections is a separate case. It must last at most 10% of the alpha range and the surrounding masks must recover the expected topology. At 2× or 3× the measured interval must match the sweep exactly, with all three masks at both other densities correct. A single transient hole in the secondary 6× 25% mask requires all three masks at 3× and the stable interval at 2×. Missing parts, persistent holes and large-size failures have no such exception. A complete byte match to an intact linked control at all three densities with correct 6× counts can independently establish a reference limitation at text size. These checks require visual inspection.
- For an exact, layout-matched base the native harness also compiles the unadorned master set. If the same Ultralight discrepancy occurs with identical ink bounds at 50% and the same count differences at another threshold, both versions must still resolve at the same point size at 6×. These cases are listed separately in `reference_limited` with raw counts. They are a limitation of that small raster. New discrepancies fail. `bounds_20pt_3x` reports paired Small ink extents for Regular and Black.
- Every intact linked part gets a control: Apple's own part rendered alone on the composition's exact canvas, at the size and place the recipe gives it (`native.isolated_parts`). Intact means Apple's curves moved, turned, flipped, mirrored or uniformly resized, whole or split into layers and contours, merged or not. A part changed by `expand`, `counter_scale` or an arc, turned differently per weight, or fitted at only some weights has no control. Each copy has its own.
- For a complete native inverse such as `face.smiling.inverse`, the disc alone cannot test the openings. The harness rebuilds the disc and its clear layer together from the native template using the same curve subdivision as other linked parts. This control requires the original paint order, all contours, their placement and the native margins in all three masters. A changed or missing feature leaves only the ordinary isolated parts eligible.
- What the control shows at the same place is Apple's: reported, never failed. A small-size failure is `reference_limited`, a review item with both witnesses, when the parts' own errors add up to the composition's at 50% and at one other threshold, each error is on the same pixels and everything renders correctly at 6×. Otherwise the composition needs its own evidence, such as the diagonal counter tip above. An unexplained discrepancy stays a technical failure. Its `cause` is `composition` (the parts render correctly alone, so their meeting, a mask, a gap or authored ink adds the defect), `resized` (the part fails at the size the recipe chose) or `partly inherited` (a part fails alone, but the composition changes the error or has it elsewhere).
- A resized part keeps Apple's shape, not Apple's sizes. Its contour joins, its corners and a single stray pixel can be Apple's. A width, gap, counter, broken stroke or closed opening on it is the recipe's.
- A stroke, gap or counter finding is Apple's only where the composed ink around it is one linked part alone at Apple's size. It is then reported with `native_source`. Anything a mask, a gap or another part changes there is the composition's.
- A stray hole is located, not only counted, such as the single background pixel Apple's `moon` cuts off at its sharp counter tip. When every hole a control shows alone is on the same pixels in the composition, those holes are closed and the sample recounted (`native.stray_holes`, 96 pt included). Right at 50% (and at 6× below 96 pt) it is `reference_limited`, with the pixels in `inherited_holes`. An Ultralight 2× count the 25% or 75% mask then keeps is `threshold_sensitive`.
- A fill gap at the rule closes at text size, as Apple's own do: on 69 native fills with a 58–66 separation and 90 with a 41–49 line the outline also draws, the gap itself closes in 81% and 69% at Ultralight or Thin, 17 or 20 pt. So the gaps come first: every measured gap (`gaps.channels`) at or above its floor at that weight (the fill gap less 7%, 55.8 at Ultralight, or for a line the outline also draws its line or the pen less 7%) that closes in a 17/20 pt sample is opened only where its centerline retains enough air to meet the contrast test above (a tapered gap for as far as it stays at its floor) in the raster's own alpha at 2×, 3× and 6×, and what is left is judged by the usual rules as if it had never closed. Right at 50% and 6× leaves only the gap, `gap_limited`, information. Otherwise the remainder is filed as it would be alone (`threshold_sensitive`, `reference_limited` for a linked native part's own error, `sampling_limited`), with a `gap_limited` observation for the gap; a remainder that fails on its own stays failed. A gap just below its floor can qualify as a sampling observation only when the original, unaltered pixels still show the opening. A substantial shortfall or a visible closure stays a failure. An outline cut is judged the same way where it is solid ink with the fill's cut through it (a glyph drawn solid in both cuts), never for the air between two outlined strokes. Never widen a gap past the rule to pass a raster sample.

Linear control blends are a stress test. Sampling cannot prove every possible intermediate or judge recognizability. The exporter targets the project's annotated v5 Small profile, and v6 when a part rotates. It does not implement LayerTree, Draw guide points, arbitrary SVG import, or delivery into an app. Validate a new template family or annotation change in SF Symbols before distribution.

## Review the design

For an independent measurement of existing v5 templates, run `sfbuilder measure OUTLINE.svg FILL.svg --box -65 180 65 465`. This example samples a central stem. Change the box to enclose the intended run. This read-only command uses x right and y down relative to the center of each master's visible ink. It returns the original file hashes and measurements only. Adapt ordinary source SVGs into recipe contours first. Never execute imported content.

For a planned drawing, `work/reviews/NAME/` keeps plan history, first exports, settings, topology, dimensions and completed decisions outside the disposable build folder. A changed build retires the current approval. The installer rechecks the saved decision, current source, paired SVGs, measurements and proof hashes before writing any cut. Rebuild and repeat review after cleaning live evidence. Keep the local review archive with the working files. Deleting the archive loses local history.

Invalid geometry, broken symmetry, missing features and broken structural promises in a [plan block](#plan-blocks) remain technical failures. A declared numerical limit such as a `[[relation]]` gap range, `min_gap`, `min_ink` or `junction_limit` uses the same 10% note band as the corresponding default. For example, a gap of 38 against a declared minimum of 40 is information. A closed opening still fails. The report groups repeated samples of the same defect and retains their locations. Correct a fault or explicitly revise a mistaken design assumption. Declaring `sharp` vertices preserves deliberate corners. A near mirror without a promised axis is a visual question. The same new checks also run on the read-back exports, so a defect that appears only after export is found. A check module that raises becomes an `unverified` finding naming the module and the weights it could not measure, never a silent pass; the other weights keep their measurements. Report such an error as unverified with its message. Do not reshape the drawing to avoid it.

The plan's top-level peer sets context for fit. Only an explicit feature peer sets a wall target. The table shows the Small guide, the actual test range and the peer side by side. Regular and Black allow 5% around the guide. Ultralight starts at 45 and uses the measured 43–48 interval. The calibration tests check the underlying ranges against the screened native population. The policy lists the values and their purpose.

A feature-specific peer uses its own 5% band for both drawing and trial. For a near miss, measure 10% from the original guide bound or peer measurement. The allowances never add together. A Black wall of 207 against the 230 guide minimum is information. At 200 it needs a reason. When the peer itself lies outside the guide band, the guide comparison remains a separate finding. A matching, supported peer in the central 90% of measured walls can supply the comparison for an optical exception. Explain a material departure using a comparable Apple symbol or a measurement. An automatically matched run offers a visual reference only.

The engine measures short projections and dashes separately from the dominant wall. It reports a local disk at the center of short spans. When paired normals miss a short mark, an inscribed disk can bound its thickness. The engine checks each exposed piece against the final ink, so a measured stem cannot hide a separate dash in the same layer. At an overlap it checks the part that projects beyond the other shape in either paint order. For tapered runs, inspect the entire profile. The weight check compares the 95th percentile with the recommendation so a run thin even at its thick end stays visible.

An isolated flare where two parts meet can be correct. A sustained change needs more evidence. On a wall, the check follows facing edges on distinct loops and trims the ends before measuring variation. On a named stroke it verifies that the variation occurs along one continuous run. Inspect the trimmed 5th–95th percentile span. Departures over 15% of the median in Ultralight or 20% in the other weights receive closer review. When genuinely undecided, use an [optional blind comparison](../skills/sf-builder/judging.md#resolve-a-finding) and compare the same feature in both drawings. A submitted trial still needs its tag, hash and a verified measurement. A declared taper needs its own bounds.

The judge receives the subject, view, up to two construction questions, and five whole-drawing questions. Include extra requester constraints in `--note`. Evaluate the enlarged craft and 17 and 20 pt legibility independently. After the visual reading, `judge check` can release `inspection/targets.json` and `inspection/locations.png`. Keep `inspection/visual.json` unchanged. Follow [the handoff rules](../skills/sf-builder/judging.md#independent-judge) for each pending step. A revision request remains binding.

- `form.proportions` compares sections of visible silhouettes and named parts with relevant available peers. On the Regular comparison the symbols share one ink height. Each blue dot locates the widest disk in that stretch of the row, including the space inside an outline. Depth and diameter are percentages of visible height. Horizontal positions are percentages of width. Confirm which part each scan crosses. There is no prescribed proportion.
- `detail.treatment` compares the space within small detached shapes. Check the opening left by two local wall widths in Black. An identifying hole can justify a thinner wall. `detail.locations` points out smaller openings of compound shapes at 17 pt. These are visual questions only.
- `detail.solid` compares matching attached or detached rings with just their holes closed. The first four groups get shuffled pairs. The judge receives locations for the rest. If an arc is partly hidden or cannot be matched across weights, compare it by hand. A retained tiny opening with an unusually light wall can trigger a fresh look.
- `form.rim` locates a broad oval opening and nearby wall turns in a vessel. Trace both sides and distinguish a smooth transition from a projecting lip. Angles locate the joins without deciding the result.
- `contour.progression` compares signed turns along corresponding visible curves, joins and mask returns across masters and intermediate weights. Inspect a new shoulder, pinch, reversal or flat spot before changing a curve.

The opening inventory records unobstructed distances between components, inscribed disks and facing lips of exterior bays. Chords locate bays when the facing edges are ambiguous. An unknown relationship has no maximum. Inspect the inventory in `visual.openings`. Shrinkage over 15% or growth more than 15% beyond the guide's relative progression calls for inspection. Compare near-equal siblings and differences between cuts. Supply a named range to enforce a particular intention.

For animated artwork, inspect the linked motion proof in `measurements.md`. Rotate is sampled at runtime, so the captured angle varies. The engine keeps a stable proof for the same exports and successful motion checks. It still reruns the effect, retaining the latest frames in `native/motion.png` and all pixel counts in `native/report.json`. A changed anchor, stationary rotor, motion outside the sweep or new failure invalidates approval.

`review` also writes a common-scale close-up for every pair in `details/NAME.png` and a page-level `optics.json`. Inspect the unmarked art first. `bands` measures construction consistency. `sections` measures the visible result after masks and overlaps, regardless of how it was drawn. It shoots normals along oriented boundaries, stops at the first crossing and rejects poor angular correspondence. It reports a supported repeated span, the local median, both extrema and the 5th–95th percentiles. Sampling uses roughly five units between stations, up to about 10,000 stations and a 480-unit reach. Automatic discovery uses the guide's 400-unit horizon and tests for competing estimates. A weak peak, an intersection or a converging tip can be ambiguous. A named closest-lip measurement is independent of that reach. A peak alone cannot identify a feature's meaning. Inspect shape, recognizable details, spacing, weight growth and alignment together.

For a blind comparison, preserve an earlier recipe directory. Run `sfbuilder compare NAME --recipes work/new --against work/previous` or omit NAME for the current batch. Under `work/build/work/new/compare/NAME/` compare `text.png` and `curves.png` before reading `key.json`. The key identifies the current option and both pairs' SVG hashes. The command renders both sets locally in memory without changing either recipe or publishing anything.

## Draw a review sheet

`sheet` draws one PNG per symbol for a person to look at. It certifies nothing: the verdict still comes from `review`. Output goes under `work/`.

**First pass**, for a new drawing. The outline row above the fill row at Ultralight, Regular and Black, then both cuts from 11 to 28 pt as macOS renders them. A faint blue outline of `square.fill`, at the same point size and weight and on the same baseline, sits behind each large symbol to show its relative size. Orange lines mark SF Pro's cap height and baseline across each row. A reference column is optional.

```sh
sfbuilder sheet work/sheets/pear.png pear work/drafts --reference work/refs/pear.svg
```

**Iteration**, for a revision the user asked for, or as a private check of your own edit. The same sheet, then before, after and an overlay at one fixed scale for every symbol and weight, with a ruler and the fill gap drawn to size. Each changed place is numbered and enlarged.

```sh
sfbuilder sheet work/sheets/pear.png pear work/drafts --before work/previous --revision "Shortened the stem."
```

- Name a drawing by its SVGs, a folder of recipes or exports, or a git revision. With none, the sheet uses the SF Giant artwork bundled with SF Builder.
- Removed ink is red and added ink is green. Both versions are lined up on the artwork that stayed the same, and the sheet states the shift. `--anchor frame` keeps the template positions.
- The sheet enlarges up to eight places and says how many it left out; `--enlarge N` sets the limit. Mirrored changes share one close-up. Differences thinner than 2 units are ignored as export rounding. An unchanged cut says so in one line.
- `--revision` fills the "What changed" panel and `--note` adds design notes. `--batch LIST.json OUTDIR` draws several sheets. `--stamp` adds references to a finished sheet and `--annotate` sets its text. The layout is embedded in the PNG as `sheet-layout`.
