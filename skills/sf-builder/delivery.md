# Review and deliver

Read this before the first native review. [judging.md](judging.md) covers the visual decision itself.

**Contents:** [Review the exported artwork](#review-the-exported-artwork) · [Decide and disclose](#decide-and-disclose) · [Check the exported pair](#check-the-exported-pair) · [Set the bearings](#set-the-bearings) · [Recurring failure cases](#recurring-failure-cases) · [Time a batch](#time-a-batch)

## Review the exported artwork

Use `review NAME` to iterate. For delivery run `review NAME --steps 8 --native` with the same recipe directory and required bases. Exit 2 means incomplete. Both cuts are always built, measured and shown on the sheets. With plan `cuts` naming one, findings, receipts and installable hashes cover only that one.

Inspect in this order.

1. The unmarked images.
2. `marked/NAME.png`, `measurements.md`, `optics.json`, the check rows and any `native/thresholds.png`.
3. In the native folder, `alpha.png` (red marks paint applied twice in a translucent mode), `sizes.png` (11–28 pt at every shipped weight, light and dark) and `peers.png` (the candidate beside its plan peers).

Apple's named weights are not evenly spaced between the masters: Thin, Medium, Semibold, Bold and Heavy fall between the `--steps 8` samples. The review also audits each cut at those shipped positions, and a blocking issue found only there fails.

Follow the [visual decision and exception process](judging.md). Look at the user's marked locations, the composed edges, both cuts, all three masters and the native intermediate weights. Recheck a changed family together.

A **technical failure** must be fixed. A decision cannot override it. A **design deviation** needs the evidence requested in the template. For strokes and spacing give a short reason and an Apple peer or measurement. A **visual observation** needs a real look at the named place. Measure an **unverified** item or leave the review incomplete and say so. When a check errors, report its message. Do not reshape the drawing to avoid it.

Information rows (`observed`) keep their location and need no answer. These include numerical misses within 10% of a measured or declared limit, such as a gap range. A missing opening still fails. Other examples include kinks up to 15° on `corners` parts, undeclared flat spots, ripples and short straights, outline crossings, corner-count changes across weights, undeclared relation screens and `cross_cut` rows. Read them when a region looks wrong. Answer each review item specifically, at its own location, not with one generic note for many. Core measurements such as fit per weight, inspection cues and run variation are still listed one by one.

**Show the result.** Draw a [review sheet](../../guide/MANUAL.md#draw-a-review-sheet) of the final exports for the user: a first pass for a new drawing, an iteration sheet with `--before` for a revision the user asked for. Compare it with the version they commented on, even after further internal fixes, and state their request and the change in `--revision`. When only you or a judge asked for the change, show a first-pass sheet of the result and mention the fix in your reply. On an iteration sheet, check that every colored place is one you meant to change. The sheet is not a proof and doesn't replace the native review.

**Check the judged artwork.** The [independent judge](judging.md#independent-judge) reads the pictures first. When `judge check` returns exit 2, follow the printed reader assignment. Return measured questions to the same lead. Give only an independent second look to a fresh reviewer. The lead decides any disagreement. Rerun the check and retain only the final verified hash.

Only after explicit opt-in, follow [personal review after the verdict](judging.md#personal-review-after-the-verdict).

## Decide and disclose

1. Complete a copy of `decisions.template.json` in scratch. Preserve its exact ID lists for related findings, splitting them when the evidence differs. When an independent judge ran, attach its report as `"judge": {"round": N, "report": "<sha256>"}` and answer or list as residual each of its findings ([judging](judging.md#independent-judge)).
2. Submit the same native review command with `--decisions work/RUN/decisions.json`. Edits to the form reuse verified evidence for unchanged inputs. Only `passed` or `passed_with_deviations` with exit 0 supports delivery. A build, `check`, partial sample, cache hit or proof sheet alone doesn't. If incomplete, measure, repair or inspect what remains, then repeat.
3. Run sfbuilder install from the same workspace. It checks the exact pair against `work/reviews/NAME/` and the current inputs. A failed or incomplete review is not installed.

A normal handoff needs the verdict, proof and asset links, and a short account of what you verified. For each meaningful deviation say where, what differs from the reference and why it reads better. Report unverified items, residual judge findings, limitations and threshold-sensitive cases honestly. Keep bulk counts and logs in the report.

## Check the exported pair

Run `sfbuilder template OUTLINE.svg FILL.svg` on v5 exports, which a build writes to `work/build/RECIPES/svg/` (RECIPES is the `--recipes` directory). For v6 check the engine readback, anchors and motion proof. Use the [optical guide](../../guide/OPTICAL.md) and `sfbuilder wallcheck` on suitable paired contours with independently measured widths. Where normals land on neighboring folds, isolate a shorter run, compare another valid cross-section or measure the actual two lips. Compare the raw artist result separately so a good correction cannot hide a weak draft.

## Set the bearings

SF Symbols chooses each side bearing based on the edge at that side, and uses the same value at every weight.

| Edge at that side | Bearing | Example |
|---|---|---|
| Flat | 200 | `square` |
| Full round | 140 | `circle` |
| Point | 160 | `star` |

A point on a broader figure usually keeps 200, and points around a circle take 140. So a right-pointing triangle takes 200 and 160, as on `arrowtriangle.right`. Mirrored drawings need equal bearings, so declare `symmetry`. For a badge, set `badge = "part"`. Keep the base's advance and bearings and let the badge reach into the bearing on its side.

Review blocks any side that misses the [measured rule](../../guide/MANUAL.md#side-bearings). Record a deliberate exception, such as the play triangle's tip, with `optical = "reason"`.

## Recurring failure cases

- **Repeats and copies.** For a repeating outline use one open sector and `sectors`. For independent rotated parts use `copies`. Keep independent motion on its own layer.
- **Thin masks.** Check `rim` on hand-cut masks and set `min_ink` when a thin corner or the bridge between holes could vanish. See the control-point triangle.
- **Doubled opacity.** The exporter shares a fill across overlapping paths when their paint and motion agree, separately for each rendering mode. Check linked parts, mirrored strokes and copies under a translucent tint in `native/alpha.png`. If a join still doubles, use `[merge.NAME]` for one contour, a hidden `paint = "clear"` mask in the front part’s motion group or `paint = "replace"` on the front part. Preserve intentional overlaps between different hierarchy levels. Repeat native review.
- **Reversed details.** Compare them in all four native modes. A tinted inset needs a transparent cut in multicolor.
- **Inherited limits.** Inspect `reference_limited` separately from new issues.

## Time a batch

When timing a batch, run `sfbuilder timing TRACK NAME start` before authoring a pair. Use a separate track for each artist. Mark `draft`, `done` and any `resume` events in separate calls. Record the first draft, self-review and revision intervals separately. Count shared setup once. Report the duration for the pair since one recipe builds both cuts. Separate any final verification pass from drawing time.
