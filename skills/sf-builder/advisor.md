# Local design advice

**Contents:** [First use](#first-use) · [What the search includes](#what-the-search-includes) · [While drawing](#while-drawing) · [Personal preferences](#personal-preferences)

Use the advisor to find relevant drawings, test a hypothesis and compare revisions. The [interior line check](../../guide/MANUAL.md#interior-lines) runs separately during normal review. It cannot authorize installation, change a recorded target or resolve a finding. Use it in the artist's own review. Keep its measurements out of the [independent judge's packet](judging.md#independent-judge).

## First use

From your drawing workspace, follow [setup](../../guide/MANUAL.md#run) and run `sfbuilder advisor status --verify`. Check `default_channels` for the active tools. On first use, after a library change or if a fit needs rebuilding, run `sfbuilder advisor prepare`. This reads the package artwork and the public symbols available on this Mac, fits a compact statistical model and verifies it. It needs Xcode or a complete directory of three-master templates supplied with `--native DIR`. Use the same option when verifying. It does not download a model.

Projects share the system templates, index and fit under `~/Library/Caches/SFBuilder/`, separated by tool version and macOS build. Set `SFGIANT_NATIVE_CACHE` to override the template folder. Keep the [project files](../../guide/MANUAL.md#caches-and-project-files) for installation. Reports stay under `work/advisor/reports/`.

## What the search includes

Shape and pair search look among named peers, construction examples and siblings when at least two distinct designs qualify. Otherwise they keep the broader search. Within that pool the closest shape stays first and up to half the slots favor named peers and the guide. Scores report raw similarity. An identical export, matching ink or alias gets no second vote. Use `--peer` for the comparisons that matter even when a filename is generic.

Local detail search ranks patches by similarity across families. An explicit `--term` filters eligible designs and focuses the patch search too. Use `--variants` to include decorated cuts. Statistical ranges and model evaluation continue to hold out the entire family. Neither search nor the model grants approval.

## While drawing

1. Look at the unmarked candidate at text size first. For a first sketch, use an isolated transparent or black-on-white PNG per cut. For a recipe, inspect the exported templates. Supply a base name, `system:NAME`, `custom:NAME` or a file path. A sibling `.fill.svg` or `.fill.png` is found automatically, including separate symbol sets. Use `--fill PATH` for a different filename.
2. Choose a scope from the design brief. A short term like `animal`, `insect` or `furniture` matches a complete entry in the semantic index. Repeat `--term` for alternatives. Use the plan's own `--peer` names for a second opinion on departures. Also check an unfiltered detail search when another subject could solve the same junction.
3. Open the reported `outline.png` and `fill.png` when present. Each row has a separate purpose. A reference may explain an ear, a divider or an overlap without setting the size of the whole drawing. Return to `refs` and the native proof to compare actual sizes. Never trace a found neighbor.
4. Review the comparisons alongside the artwork. Name the visible problem and the feature to protect. A repeated exception among comparable examples can be intentional. An unexplained difference needs inspection. Only the author or reviewer can say why a decision was made. If no change is justified, keep the original. If trying a revision, save both versions and compare at the same size.

Start with the defaults. Use `--only` to isolate a particular comparison.

```sh
sfbuilder advisor inspect custom:sealion --term animal --peer hare
sfbuilder advisor compare work/a.svg --against work/b.svg
sfbuilder advisor inspect custom:flyingsaucer --only pairs
sfbuilder advisor inspect custom:sealion --only regions --region 8 40 40 72
sfbuilder advisor inspect work/draft.png --fill work/solid.png --only shape regions pairs
sfbuilder advisor compare work/a.svg --against work/b.svg --only stats pairs
sfbuilder advisor compare work/a.svg --fill work/x.svg --against work/a.svg --against-fill work/y.svg --only pairs
```

For a revision, `compare` writes `comparison.png` with both versions and `changes.png` when the fitted masks differ. Orange marks ink in A only, blue marks B only, and a detail box shows the largest local change. Match each observation against the reported weight and cut. A scale-only revision can leave the fitted masks identical. Check the separate size and bearing differences in `delta_units`.

Use `--json` for machine-readable output and `--tag ID` to group related results under `work/advisor/reports/ID/`. Open the specific folder returned by the command. Different inputs or channel selections have separate folders. Results bind to input hashes and the local index. The fitted previews preserve aspect. Their square runs from 0 to 112, right and down. A detail box is left, top, right, bottom. For templates, the report also gives boxes in drawing units relative to the center of the visible ink.

| Channel | What to use it for |
| --- | --- |
| `shape` | Find similar silhouettes by comparing coarse masks and projected ink. |
| `regions` | Local coverage matches around three unusual regions or one requested square. Low familiarity can simply mean an original feature. |
| `pairs` | Nearby examples of adding mass and clearing details. Check fitted ink ratio, removed ink, overlap and, for templates, actual size, ink ratio, parts and holes. The range needs at least eight independent families. |
| `stats` | A robust mean and spread from nearby drawings with similar aspect and complexity. One vote per family. Missing or weak measurements stay unmeasured. |
| `model` | Learned expectations conditioned on aspect, parts, holes and cut. The fit uses each source's weight flags on the affected axis. Inspect the actual value beside its estimate and named peers. The report also gives the family-weighted share of reference outlines or fills with at least as large a departure on any measured feature. A solid mass can produce a repeated span without containing a stroke. |

The measurement channels report recorded weight flags and documented bearing exceptions for the exact reference when available. A statistical outlier by itself says nothing about intent. Distances are in the Small master’s design units. Coverage and growth are ratios. `mass_dy` is the vertical offset of the center of ink from the template center, positive upward.

The `shape`, `regions`, `pairs`, `stats` and `model` channels run by default. Use `compare A.svg --against B.svg --only changes` to see the differences without building an index. Use `--variants` to include decorated forms. PNG drafts cannot establish optical size, bearings, wall width or weight progression.

## Personal preferences

Personal learning is off by default. Only use it when the user explicitly
opts in. Approval of a drawing alone gives no permission to store it.
In a Git workspace, set `SFBUILDER_PRIVATE=1` for the authorized commands.
Unset it or set it to zero to disable learning.

The advisor stores drawings, notes and choices locally under
`~/Library/Application Support/SFBuilder/Projects/`. Keep them out of
prompts, reports, recipes and the independent review. Use
`sfbuilder advisor principles --subject "SUBJECT, ACTION AND VIEW"` for general
questions only. Never retrieve old artwork or comments to brief an artist. Follow the
[personal review](judging.md#personal-review-after-the-verdict) only after
the independent verdict. Record only feedback the user actually gave.
For an explicitly approved drawing, use
`sfbuilder advisor feedback work/a.svg --source user --family animal --choice approved`
with the actual family and files. Never infer a vote. Use
`sfbuilder advisor show-memory ID` to inspect a record and
`sfbuilder advisor forget ID` to delete it.
