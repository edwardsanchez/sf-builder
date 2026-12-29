# Plan the symbol

Work through this before drawing or prompting. The result is a recorded plan with independent targets.

**Contents:** [Set up](#set-up) · [Write the brief](#write-the-brief) · [Size the whole symbol](#size-the-whole-symbol) · [Record the targets](#record-the-targets) · [Choose the cuts](#choose-the-cuts) · [Prepare references](#prepare-references) · [Redraw existing artwork](#redraw-existing-artwork) · [Compare independent runs](#compare-independent-runs)

## Set up

Run from your drawing workspace using `sfbuilder`. See the [recipe reference](../../guide/MANUAL.md#edit-a-recipe) for syntax. Use the requested recipe set. For experiments, point `--recipes` at a scratch directory under `work/`. Install only reviewed SVGs in the selected client app.

Check existing names with `sfbuilder search banana` using the actual concept. Prefer an existing match.

## Write the brief

**Build the brief automatically.** [Choose the construction](workflow.md#choose-the-construction) for this particular drawing. A short request like “a bee, top view” is enough. Do this inside the selected skill before drawing or prompting. No separate model call or approval round is needed for routine design choices.

1. Keep the user's requested subject, view, cuts and exclusions. Ask only when conflicting instructions or a genuinely different interpretation would change the result. With a clear reading, state the design direction in a sentence and proceed.
   - **Use any supplied image to understand the subject.** This applies equally to a photo, a sketch and a finished icon. Preserve the meaning, identifying features and anything the user explicitly wants to keep. Choose the silhouette, proportions, arrangement, perspective, level of detail and construction independently, as if Apple were introducing the subject to SF Symbols. Copy or trace a drawing only when the user explicitly asks for that fidelity.
   - For “a baby seal”, a photograph can explain the muzzle and flippers. You can choose a clearer pose. For “a baby seal in this pose”, keep the pose. Preserve counts that carry meaning and any count the user requests, even when you simplify incidental details.
2. **Interpret before choosing references.** Write it in the plan's `[subject]` and `[[element]]` tables ([Record the targets](#record-the-targets)).
   - What the object is and what it is doing, or `"static"`. The defining gesture goes in `doing`.
   - Its essential features with their counts. For a complex symbol start with the one or two that make it instantly recognizable, and mark in `[[feature]]` or `essential` what must survive at text size.
   - Details you can leave out (`simplify`, or `[]` if none) and what the symbol might be mistaken for (`confusions`), such as a candlestick chart for a high-low chart.
   - Each element's `role` (main, modifier, container, inset, continuation, emission, axis, ground or label) and what it contributes (`does`).
   - The composition strategy, with one sentence why.
   - In `adapt`, the junctions, overlaps or details the fill may need to treat differently.

   A simple symbol needs only the required fields. Treat the requested name as provisional: if the interpretation contradicts a token (a count, `.axis`, the arrow family, the object), propose a name in `name_note` and flag it to the user. SF Giant composes a glyph in a container, a badge and a slash live, so those are not drawn. Record `live_reason` only for a deliberate static override.
3. **Choose the composition with native peers.** SF Symbols usually makes one gesture of two ideas. Apple's composites draw the secondary idea at a median of about 0.55–0.62 of its standalone size, overlap or inset it in most cases, and keep its stroke at the main wall instead of scaling it down.
   - Wide, side-by-side and many-part natives exist, such as `bold.underline`, `applepencil.and.scribble`, `arcade.stick.and.arrow.up` and `mirror.side.left.and.arrow.turn.down.right`. So `side_by_side` and `stacked` need the native peer that does the same in `why`.
   - When the result is unusually wide, tall, sparse or disconnected, compare it with similar native symbols at the same size and weight. Name the main one as the plan's `peer` and the others in `peers = [...]`, so `native/peers.png` shows them beside the candidate.
   - The review's composition findings give the numbers and `composition.png` shows them on one baseline. That is a review signal, not a bounding-box rule. See the [measurements](../../guide/FAMILIES.md#composition-measurements).
4. **Choose peers by pose, construction, detail and treatment of fill.** Inspect the [family guide](../../guide/FAMILIES.md), existing work and user images. Include any exact base, and choose the [size references](#size-the-whole-symbol) before drawing.
   - Starting points: `dog cat hare` for a wolf, `cat hedgehog squirrel` for a small mammal, `soccerball basketball tennisball` for a ball, `birthday.cake donut icecream.scoop` for a treat, `washer dryer refrigerator` for appliances and `cloud cloud.sun cloud.rain` for weather.
   - Consider the package's own custom symbols alongside Apple's. `refs` takes either by name and `refs --match` searches both. Find custom peers by meaning with `sfbuilder search animal --source custom`, using the actual concept, and pass the names to `refs`.
5. Give each reference a clear purpose. Default to meaning only. Record any requested role, such as matching a pose, keeping an identity or avoiding an example. An exact base fixes geometry. Identify each input by row or image number in external prompts. Say what to keep and what to invent. SF peers set the style.
   - Prefer a custom peer for subject, pose and construction when it is the closest drawing or a sibling in the same family. Let a system peer set the stroke weight and its growth from Ultralight to Black. Check a custom peer's wall, size and bearings against a system peer at every weight before borrowing them. A logo or any row flagged `fixed` is no guide to weight. `refs` prints a custom row as `custom:NAME`; write `custom:NAME` to choose the package row when both exist.
6. **Fill in the missing design choices.** Consider different silhouettes, then pick one that reads at 17 pt. Choose one or two distinguishing cues and decide which openings or details survive in the fill. Preserve explicit choices even when a default example differs.
   - Scale detail to size. The smaller a part is drawn, the fewer features it carries, with its real proportions kept.
   - Leave room to resolve curves. For the bee, ant antennae and ladybug symmetry leave the wing shape open, and abdomen stripes can carry the idea at small sizes without a face.
   - For an organic subject settle a convincing silhouette and natural proportions in one Regular drawing before refining handles or making three masters. A mathematically polished version of a poor drawing is still a poor drawing.
7. Use this same brief for direct TOML drawing or translate it to the selected artist's prompt. Include the intended view, distinguishing cues, reference roles, protected geometry, intended cuts and small-size constraints. Keep the first candidate independent of other artists.

## Size the whole symbol

Before drawing or prompting, choose three whole Apple symbols that could sit beside the result. Start with the category and the likely row of controls. A home and an airplane can share a row. Reach across categories for a closer match in proportion, density or arrangement. Prefer two useful neighbors to an unrelated third. Record the main one in `peer` and the others in `peers`. Use `refs --for NAME --recipes DIR --board NAME` to see them before a recipe exists. A reference for a part, such as the globe in a stack, need not set the size of the whole.

Plan the visible width and height at each weight from those peers. Compare both cuts on `native/peers.png` at **17 and 20 pt** at the same weight, scale and baseline. Look at the silhouette, then its openings and ink. A tip may project well past the square while a dense shape may sit inside it. Use the square, cap height and baseline for context. Keep the pen weight when tightening a composition. Adjust the parts and their spacing before shrinking detail.

Use the [non-script size table](../../guide/SIZING.md) printed by `plan`. Leave room for growth in both cuts. **Either axis of one delivered Small master counts.** Ultralight, Regular and Black widths stop at Apple's `house.lodge` (2850.2, 3284.6, 3543.6). Heights stop at the tallest non-script Apple symbol for the weight (2182.1, 2383.7, 2717.1). These are outer limits. Aim for the comfortable range of the chosen neighbors. Moving the margins, changing the aspect group, linking artwork or declaring a growth exception cannot change them.

Work back from an oversize result. Keep the intended meaning, pose, required counts and visual balance. Question which detail creates the span. Try moving it into the silhouette, sharing an edge, changing the proportions or reducing a nonessential repetition. Recheck stroke weight, gaps, apparent size and recognizability at both text sizes. A uniform reduction just to land on the ceiling leaves the construction unexamined.

Read the measurements after looking. Above global P95, [justify the size beside a planned Apple peer](judging.md#resolve-a-finding). Above P99, render and judge a meaningfully more compact alternative blind. Near a limit, explain the construction options you tried. A hard failure needs a redesign unless the user explicitly authorizes that exact exception. The separate footprint signal compares the square root of the convex hull area and either axis to their aspect-group P99 in two masters of one cut. One size decision can cover both signals. Check [growth](drawing.md#check-weight-growth) separately.

## Record the targets

Write `plans/NAME.toml` in the recipe directory before drawing or prompting and run `plan NAME --recipes DIR` as shown in the [engine example](../../guide/MANUAL.md#record-independent-targets). Declare the intended topology of both cuts from the brief. Name a fit peer, any required bases, the important runs and openings, their roles, and which reference governs each. Distinguish the system default, a measured peer, the intended pen and the visible result.

The engine inventories visible runs, counters, neighboring parts and bay openings. Reserve a reflection axis for a real design promise. A promised axis must hold at every weight. Near symmetry alone is a reason to look. Add local windows in drawing units for important runs or spaces once you know their positions, clear of branching points. Give corresponding gaps a group only if they should agree. Keep a deliberate taper bounded, describe which end should be thin and draw it with [`taper`](drawing.md). A solid label cannot excuse a long thin run. Save supplied references and the initial artist output locally. Rerun `plan` with `--reason` for revised evidence, new windows or a move. Inspect earlier assumptions and identify retrospective work.

Add the blocks below that apply. Each is short; the [plan block reference](../../guide/MANUAL.md#plan-blocks) lists every key. A declared block turns its check into a technical failure when the drawing breaks it. An undeclared case is screened, not passed: most screens are information that marks a place to look, a few ask for review (see [Review](delivery.md#review-the-exported-artwork)).

```toml
brief = "Show three drops falling from the long spout of a tilted watering can."
peer = "oilcan"
peers = ["mug", "sprinkler.and.droplets"]
cuts = ["outline"]                       # delivered cuts; default both
outline = [4, 2]                         # can and three drops, openings in body and handle

[subject]
is = "a watering can tipped forward"
doing = "pouring water"
essential = ["can with handle", "long spout", "three drops"]
simplify = ["body seams", "holes in the nozzle"]
confusions = ["teapot"]
strategy = "continuation"

[[element]]
part = "can"
role = "main"
does = "The body and handle show the tilt of the can."

[[element]]
part = "spout"
role = "continuation"
does = "Extends from the body toward the falling water."

[[element]]
part = "drop"
role = "emission"
does = "Shows water falling from the tip of the spout."
count = 3

[[relation]]
name = "spout.body"
a = "spout"
b = "can"
cut = "both"
kind = "join"
source = "Spout and body share one outline, as in the native peer."
```

| Block | Short form | The engine verifies | Stays visual judgment |
|---|---|---|---|
| `[subject]` | `is`, `doing`, `essential`, `simplify`, `confusions`, `strategy`, `why`, optional `adapt` (planned fill differences) | `plan` lists missing fields. `side_by_side` and `stacked` need `why`. Without a subject, review marks the interpretation `unverified`. | Whether the drawing means it. |
| `[[element]]` | `part`, `role`, `does`, optional `count`, `cut`, `native` with `redrawn` | `plan` checks that each element says what it does. Parts exist and are visible. A native symbol named in the name (`globe` and `book` in `globe.and.book`, an arrow) that no part links is a design deviation unless an element records `native` and `redrawn = "why"`. A count applies per cut: each cut shows that many instances, knocked-out holes included. `cut = "outline"` or `"fill"` limits an element to the cut that draws it. The name's count token matches. `.axis` needs an `axis` element in every delivered cut. | Whether each role reads. |
| `cuts` | `["outline"]`, `["fill"]` or both | Both cuts are built and shown; findings, receipts and installable hashes cover only the delivered ones. A second identical cut of a linear arrow is flagged. | Whether a fill is a distinct symbol. |
| `[[relation]]` | `a`, `b`, `cut`, `kind`, optional `box`, `gap`, `uniform` | Contact, gap range, uniformity, cut-through bridge and seams on the visible ink at 65 weights, in the declared cut only. A `separate` without `gap` outside the default (in a fill the fill gap, 60 / 100–120 / 120–130; in an outline the native clearance) is a design deviation; a miss of a declared `gap` fails. Undeclared, two meeting elements take the native default at the masters: the same shape repeated connects in the outline at every weight; a different object connects or keeps exactly the native clearance (information); fills keep the fill gap; anything else, or a stroke that stops short of the element it aims at, is a design deviation. `kind = "separate"` keeps a moat on purpose. | Which relation the design needs. |
| `[[corner]]` | `cut`, `at`, `kind` (sharp, cusp, crop, pointed, round), or `reference = "moon"` (optionally with `at`) | Only declared breaks may break; a cusp gets the measured opening allowance; a reference's sharp junctions, notches, cusps and crops must survive, registered on the part that links it or at `at`. Undeclared, an acute counter tip whose exterior radius is at most 0.7 of the wall must be sharp (a design deviation names the radii and wall); `kind = "round"` there records a deliberate soft tip. | Whether the corner style suits the subject. |
| `[[nested]]` | `parts = [inner, outer]`, `relation = "concentric"` | Wall or gap through each corner, skew, clearances built by scaling. An `optical` entry needs `reason` and `measured`. | How the frame reads at text size. |
| `[[overlap]]` | `parts`, `cut`, `kind` (single_shape, knockout, layered, none), `reason` | Doubled paint fails review in every cut, even without a declaration. | Which distinct levels should overlap. |
| `[[allow]]` | `kind`, `near` and `radius` (or `layer` alone for a whole part), `reason` | Suppresses only that contour finding within the radius in every master; `kind = "gap"` records the reason for a fill gap outside 60 / 100–120 / 120–130, `kind = "cuts"` why the two cuts differ at a place, and `width`, `spacing`, `parallel`, `tip`, `continuation`, `construction` or `scale` why a [finish finding](judging.md#resolve-a-finding) is deliberate. | That the shape is deliberate. |
| `[[text]]` | `part`, `string`, `font` | Provenance, stem, counters, Mono grid. | Legibility and balance. |
| `[[arrow]]` | `family`, `head`, `shaft`, `direction`, `source`, optional `attached`, `variant` (`compact`, `double`) | Name against family, head on the shaft's tangent, proportions, mirrored variants, clearance. An authored head where the family's native arrow exists is a design deviation naming the source; `shape = "arrowhead"` is for a curved shaft. | How the head reads against its neighbors. |
| `[family]` | `name`, `[[family.share]]` with `part`, `with`, `transform`, `what` | The shared part matches each sibling within `tolerance` after the transform, and (except `translate`) keeps its place in its symbol within `placement`; a mirrored sibling keeps the symbol's size. A missing sibling is `unverified`. | Optical per-sibling adjustments (`optical`). |

## Choose the cuts

Default to a matched outline and fill pair. Deliver a fill only when filling the main shape makes a distinct, legible symbol. Use a single glyph when the mark is inherently linear or filling it would erase its identity: a plain arrow, a line diagram, a magnifying glass. A circled arrow or circled magnifying glass has a fillable enclosure. Check the actual shape and closest peers, not the name prefix. A heavier duplicate is not a fill. Record the choice in plan `cuts`. Honor explicit single-cut requests and preserve an existing cut when adding only its missing sibling. The recipe still builds both cuts internally; deliver and install only the declared ones.

**Match proportions by eye.** Start with shared geometry, then compare both cuts at text size. Solid features can look larger. Adjust their size, placement or contour so both read as [one design](workflow.md#one-design-in-two-cuts) with the same pose and expression. A small accent can stay solid in both cuts. Reverse internal seams to true openings where needed. At review, check that every intended cut exists and reads at text size. If a requested pair comes back incomplete, recover the missing cut within budget or report the omission.

## Prepare references

[Check the selection](workflow.md#choose-the-construction) against `work/references/ID/peers.png` and `metrics.json`. For example, `refs dog cat hare --board wolf --focus dog hare` puts the chosen Regular rows on `focus.png` and separates the available cuts into `focus.outline.png` and `focus.fill.png`. If the guide or AppKit is missing, use the semantic index and permitted local renders. External artists need a real visual reference. Report a blocker if none is available.

**Handle user images.** Inspect them locally first. Use a supplied image directly as an additional reference when sharing it with the selected provider is authorized. Otherwise keep it local and describe permitted cues. Ask before uploading if permission is unclear and the image itself is essential. Explain which images will be sent. Keep restricted art, project files, templates, paths and measurement files local. Report any required reference you leave out.

**Use [local drawing comparisons](advisor.md).** After the unmarked draft, use `advisor inspect` with the plan's peers when available. Compare revisions with the current assignment's own source. Keep this evidence out of the independent judge's packet. Save explicit approvals and corrections only as authorized in the [personal preferences guide](advisor.md#personal-preferences).

## Redraw existing artwork

**Establish what the drawing means.** Check both original cuts and their source name before simplifying. A proposed filename can hide the distinction. Look for how SF Symbols depicts the concept. A source icon named `transparency` maps to circle.on.circle.intersection.dashed, which follows `square.on.square.intersection.dashed`. Keep a separate name for a different construction, such as `spiralbound.book.*` versus `book.closed.*`. If the source is unsuitable, flag it for a decision before redrawing. An excluded source stays excluded even when its literal name is absent in SF Symbols.

**Render the original natively.** For a redraw, compile the current asset and inspect its three Small masters first. Plain SVG viewers can paint a clear-behind layer as ink, hiding eyes and interior strokes. Record the eye centers and other identifying landmarks relative to the visible bounds at each weight. When adding a missing cut, pair the new artwork with the actual existing asset in the native proof. Keep the existing cut intact unless its revision is requested. If the original has a raster issue, reproduce it separately and distinguish it from the new work.

## Compare independent runs

Use this section only for a comparison or evaluation the user asked for. A specified evaluation budget overrides the usual exploratory count. Count one proposed design across its requested cuts as one attempt. Use an isolated context and directory per attempt. Preserve the first pair, even when rejected. Record all outcomes before choosing any finalists. Do not install evaluation work. When comparing, use identical subjects, views, cues, cuts, focused references, user-image roles, required bases and attempt limits. Use a fresh `work/ID/ARTIST/` per run with ARTIST set to `model`, `quiver` or `gptimage`. Keep the raw candidate separate from the recipe directory. Use distinct sketch IDs. Record the actual model or tool, prompt, attempts, elapsed time and corrections. Judge the first draft separately from the corrected native result. Compare recognizability at 17 and 20 pt, peer fit, base fidelity, stroke and opening consistency, fill stability and revision effort. Show the same labeled masters for each run. Report unavailable or failed runs explicitly. Leave comparisons in scratch unless the user selects a result to install.
