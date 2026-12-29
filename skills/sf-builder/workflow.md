# Shared SF Builder workflow

Read [setup](../../guide/MANUAL.md#run). Run sfbuilder from the client drawing workspace.

## Read each part when you reach it

This file holds what every drawing needs. Read it whole, then open each file below in full at its step.

| Step | Read | Covers |
|---|---|---|
| 1. Plan | [planning.md](planning.md) | Brief, peers, size, plan blocks, cuts, references |
| 2. Draw | [drawing.md](drawing.md) | Strokes, curves, linked bases, weight growth, color, motion |
| 2. Draw | [joins.md](joins.md) | Inside corners, counters, nested walls, gaps between parts |
| 3. Judge | [judging.md](judging.md) | Visual review, independent judge, resolving findings |
| 4. Review | [delivery.md](delivery.md) | Native review, decisions, template checks, bearings |
| 5. Install | [installing.md](installing.md) | The selected client app |

Open these only when the drawing needs them.

- [lettering.md](lettering.md): letters, digits or words, and any glyph inside a container.
- [arrows.md](arrows.md): any arrow or arrowhead.
- [advisor.md](advisor.md): local drawing comparisons and saved feedback.

## Rules that fail most

Read before drawing. Each names its key or command. Evidence: [drawing guide](../../guide/DRAWING.md#7-native-measurements).

1. **Compose one symbol.** Overlap, inset or continue the main idea. Side by side needs a native peer that does the same (`[subject] strategy`, `why`).
2. **Record the meaning, then treat the name as provisional.** `[subject]`, `[[element]]`. Counts and `.axis` in the name must match the drawing. Flag a conflict.
3. **Link the arrow and every other native part named in the request.** `shape = "symbol"`, `#N`, miniature heads. Trianglehead in tight or combined spaces, `arrow` alone (`[[arrow]]`).
4. **Outlines connect, fills keep a gap.** Overlapping elements default to that; `[[relation]]` declares otherwise.
5. **Derive a counter by offsetting its outline.** `wall`, `inner = "concentric"` or a closed stroke: tips with no room stay sharp. Scaling or redrawing rounds them. `sfbuilder corners NAME`, `[[corner]]`.
6. **Round bends. Keep intersections sharp.** [Decide each meeting](joins.md#decide-the-inside-corners) before drawing. Round caps independently. A T, Y, crossing or deliberate notch ends in a point inside the ink. Keep that point when drawing the openings as cutouts.
7. **Deliver a fill only when it makes a distinct symbol.** Plan `cuts`. Draw both as [one design](#one-design-in-two-cuts): same subject, pose and structure, contours adapted where the solid needs it.
8. **Set lettering from the font.** `shape = "text"`: Rounded by default, Mono for binary and technical grids, superscripts compensated.
9. **Paint each area once.** One contour, a hidden clear mask, `paint = "replace"` or `[merge.NAME]`; `[[overlap]]`.
10. **Share family parts with `[family]`.** [Size the whole symbol](planning.md#size-the-whole-symbol) beside three comparable Apple symbols at 17 and 20 pt.

## What counts as finished

**Mandatory validation, discretionary acceptance.** Every artist uses the same targets, export measurements, native checks and visual decision. Make ordinary design decisions yourself. The user supplies the subject and any constraints. You own the measurements and the evidence for exceptions.

Deliver a validated SF Symbol by default. Only stop at a draft when the user explicitly requests a draft, preview or concept first. A short prompt, a trial of the skill, “let's see”, feedback on a sketch or a request for Regular weight alone does not create that exception. A draft request applies to that step. Install the finished symbol where [Choose the destination](#choose-the-destination) says. Keep a draft in scratch.

1. Follow the [visual review](judging.md) for every artist. Review the first drawing against the brief, references and user feedback before making masters. Inspect both cuts enlarged and at text size. Trace the inside and outside of each turn, especially pinches, tangent breaks, bumps where strokes end and narrow spaces between layers. Correct defects at their source. Do not require the user to approve this routine review.
2. Build compatible Ultralight-S, Regular-S and Black-S masters in one SF Builder recipe. Inspect every exported cut again. Read the [weight growth](drawing.md#check-weight-growth) and run the asset-specific [review checks](delivery.md#review-the-exported-artwork). Repair technical defects. Investigate design findings. Compare another stroke only when the choice is unclear. Leave genuinely unmeasured features unverified.
3. Require a visual decision on the final pair as well as a passing technical review. Use the [independent judge](judging.md#independent-judge), with its blind first look, when one is available and authorized; your own pass is then a self-check. Return the actual template SVGs and labeled native master and text-size proofs. Distinguish original artwork from corrected exports. Report validation for the exact delivered files, including threshold-sensitive cases. Engine unit tests and ordinary SVG previews alone cannot establish that an asset passed. For an explicit draft, label the result as a draft and state which steps remain.

**Stop on the drawing’s merits.** Check the native sheet beside Apple’s peers at 17 pt, especially Black. A disappearing slit, broken stroke or filled counter needs a repair. After the first fix for a small-size finding, make at most two more tries, each for a visible loss. Use no search scripts, parameter sweeps or home-made raster simulators to clear samples. Never reshape the drawing to move a pixel. A taper can land between pixels even in Apple’s symbols. If the feature reads correctly, [note the observation once with the nearest Apple example](judging.md#diagonal-samples) and move on. Report any remaining technical block without approving the drawing.

## Choose the destination

Draw in a writable client workspace. Keep plans, references and original recipes
there. Deliver reviewed SVGs, then [install locally](installing.md#extend-locally-in-an-app)
and add the [Swift extension](https://sfgiant.app/docs/#extend-locally) when the user has selected an app.
Never change a package dependency checkout.

## Art direction

Use the requested model for the artist, early selector, blind readers, lead judge and any fresh second look. Keep the same effort unless the user specified a different one. The chosen drawing tool is a separate choice. Give each role an independent context. Do not poll several reviewers for a majority.

**Start with the whole.** Establish the gesture, supporting surfaces and relative masses before adding identifying marks. Compare the main silhouette with two or three native examples in a compatible view. Name the one relationship that will make this pose convincing. Check it enlarged and at 17 and 20 pt separately.

**Draw both sides of each separation.** Trace the foreground contour into the opening. Continue the hidden form mentally behind it. On a fold or spiral the edge may describe a single continuous surface. Follow both edges to their ends. Keep a true corner where forms meet and let the adjoining curve flow naturally into it. A correct gap width cannot excuse a kink, nib or bulge. Compare the smoothest weight with the others before changing the join.

**Before investing in masters.** For a difficult original with room in the authorized budget, prepare two distinct Regular constructions. A third is useful only for a genuinely different idea. Keep an outline and fill pair together. For a simple shape or a single permitted attempt, check the one drawing yourself and proceed. Do not spend extra generations on a comparison.

When independent review is available, run `sfbuilder choose NAME --recipes DIR --options work/a.png work/b.png --peers work/peers.png`. Supply black artwork on white with outline on the left, fill on the right and space between. A one-cut plan uses one glyph per file. Add `--black work/a-heavy.png work/b-heavy.png` only for real corresponding sketches. Keep the unmarked originals. Give a fresh art director only the printed packet. Run the printed `--result` command to recover the choice, strength and any local repair. A preference does not approve an export. If neither works, reconsider the construction within the budget. Make a real Black proof of the selected design early, while the masses and openings are still easy to change.

**Local preferences.** Only with private guidance enabled, the artist can run `sfbuilder advisor principles --subject "SUBJECT, ACTION AND VIEW"` before drawing or revising. Apply only relevant category or shared principles. Never retrieve saved drawings or quote earlier critiques as input to this workflow. The independent reader receives only the present drawing brief and permitted references. Keep personal guidance out of generation prompts.

## Choose the construction

Run `sfbuilder refs --subject "SUBJECT, ACTION AND VIEW" --board ID` before an original drawing. Inspect `peers.png` at all three weights. For a derivative, inspect and link its exact base first.

1. **Check the match.** A modifier or prop can distract from the subject. Resolve ambiguity yourself with `--topic ID` from `refs --topics`. For unfamiliar forms try up to two relationships, such as `--relationship crossing --relationship attachment`.
2. **Choose complementary examples.** Aim for two or three in the right view. Compare silhouette, the hardest joint or opening, and spacing. Record each role in the plan’s [`[reference]` table](../../guide/MANUAL.md#choose-a-few-peers-first). Check the clean sheet for conflicting gestures or equipment. Replace weak rows with `--focus PEER1 PEER2` or named peers. Keep detail analogies, measurements and personal notes local. When only details match, find suitable whole references before prompting.
3. **Draw the spaces too.** Establish masses and gaps together. Inspect `landmarks.png` where available. Check that a scan crosses comparable parts before using a width, pitch or clearance. Record critical runs and gaps with `[[feature]]`.

### Figures and hands

- **Figures.** Place the head, shoulders, hips, support and leading limb. Compare trunk and limb weights, head clearance and the space inside each bend in Black. Trace hidden limbs through overlaps. Locate grips and seats before adding equipment. Confirm which disc is the head. Many [action figures](../../guide/FAMILIES.md#gestures-and-figures) need one solid cut.
- **Hands.** Start with the heel, side taper, thumb web and knuckle arc. In profile, follow the loaded edge from wrist to fingertips, with the thumb attached to the palm. Allow fingers to overlap in projection. Preserve a believable supporting surface even with nothing resting on it. Compare shaft widths, root gaps and fingertip heights separately. Folded digits shorten in projection. Preserve the bends, thumb joint and palm shape across cuts.

### Preserve the concept

Use [supplied images](planning.md#write-the-brief) for meaning by default. Respect the pose, count and identity the request calls for. For a new action by the same character, start with that character and keep its distinctive proportions. Explore different constructions within budget. Once you choose a design, save its strongest Regular draft before repairs. Check it at 17 and 20 pt before building the masters.

[Compare the rebuild](../../guide/MANUAL.md#sketch-with-gpt-image) with the original. Inspect the changed ink around openings and joints, even when the counts agree. Recover a lost gesture from the earlier version. Keep intentional optical changes that read better at text size.

## One design in two cuts

The outline and the fill are two representations of one thoughtfully designed symbol. Start from shared geometry and keep it when it is excellent in both. Otherwise adapt the fill on purpose: say what a feature communicates and keep that, even when the contour that carries it changes. These are relations a person sees, not matching coordinates, and there is no permitted percentage of difference.

- **Preserve** unless the user asks otherwise: the subject; its pose, action, orientation and perspective; essential anatomy or structure; the number of meaningful parts; the defining gesture or expression; where landmarks sit relative to each other; what is attached to what and what is in front; character and recognizable proportions; the meaning of important interior details; apparent size, balance and position when the cuts switch; geometry the user protected or a required native base fixes.
- **May adapt** for a visual reason: local exterior contours, curves and transitions; the exact place of a tangent or junction; the prominence of a detail; how far shapes overlap and how a limb or handle meets the main mass; the size and shape of negative spaces; whether an interior line becomes a cut, a notch, an opening or part of the silhouette edge; small optical changes of proportion or overall size; detail that turns busy when solid.
- **Drift** is a reason to revise: the pose changes; a limb moves on the body; a part changes its relation to another or comes loose without a design reason; the gesture disappears; the subject turns, leans, shrinks or changes perspective; an identifying feature is dropped because filling it was hard; unrelated decoration or different anatomy appears; a clear overlap turns ambiguous; the personality changes.

For each place where the fill will differ materially, settle six questions:

1. What does the outline communicate here?
2. What happens if this is filled mechanically?
3. Does the solid mass still read the same way?
4. Would a different contour, overlap, separation or amount of detail read better?
5. How do comparable Apple symbols solve it?
6. Does it still look like the same symbol at 17 and 20 pt?

Where two constructions read equally well, take the simpler one. Many fills need no redesign: `ant.fill` is the outline filled. Adapt where the subject needs it, as in these patterns, then look at the [animal pairs](../../guide/FAMILIES.md#animals-and-organic-forms).

- An inner line that shows form becomes one light cut that starts at the edge, as at the haunch of `hare.fill`, or short notches in the silhouette, as on the flippers of `sealion.fill`.
- A shared wall between two masses becomes a gap, as between the dome and disk of `flyingsaucer.fill` or the cloud and sun of `cloud.sun.fill`.
- Dark details reverse and keep their place, as with the spots of `ladybug.fill`.
- Gaps cost mass. Where cuts at the rule would reduce a small part to slivers, cut fewer of them or join the part to its neighbor. The gap rule stays the same.

Give the fill its own path with `fill.d` or a fill-only part ([recipe reference](../../guide/MANUAL.md#edit-a-recipe)). Only the three masters within one cut must interpolate; the outline and the fill may have different nodes, parts and layers. List planned differences in `[subject] adapt`, so a reviewer can tell them from accidents. Every technical check applies to both cuts unchanged. A good reason for a shape does not clear a failed check, and a passed check does not prove the drawing is good.
