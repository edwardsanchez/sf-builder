# How large should a symbol look?

**Choose the size from comparable whole symbols.** The common point size is the control. A reference for a part, such as a globe, can be much too large for that part in the finished composition. Apple recommends starting with a [similar symbol](https://developer.apple.com/design/human-interface-guidelines/sf-symbols) and explains [why symbols occupy different amounts of space](https://developer.apple.com/videos/play/wwdc2020/10207/?time=1023).

## Public SF Symbols

The [size table](../bin/guide/data/sizing/26B131.csv) starts from the 8,647 public names on macOS 27.2.1 (26B131). It excludes 533 script samples in the `textformat`, `character`, `characters` and `numbers` families, including localized cuts such as `numbers.ml`. That leaves 8,114 names, each measured once at each Small master. A pictogram with a number in its name remains eligible. The exclusion concerns the reference population only. Every new drawing is checked.

| Small master | Median width × height | P95 width × height | P99 width × height | Hard width × height |
|---|---:|---:|---:|---:|
| Ultralight | 1,525 × 1,524 | 2,225.35 × 1,809.9 | 2,807 × 1,955.061 | 2,850.2 × 2,182.1 |
| Regular | 1,615 × 1,614 | 2,434.7 × 1,938.07 | 2,906 × 2,122 | 3,284.6 × 2,383.7 |
| Black | 1,725 × 1,720 | 2,682 × 2,102 | 3,255.22 × 2,305 | 3,543.6 × 2,717.1 |

The width ceiling deliberately uses `house.lodge` at every weight. Wider non-script composites contribute to the distribution. The height ceilings are actual non-script maxima, reached by `cloud.sun.bolt`, `car.side.rear.and.collision.and.car.side.front.and.arrow.forward` and `rectangle.portrait.rotate` respectively. The CSV keeps each observed `maximum` separate from the policy `ceiling` and its `reference`.

The table summarizes each axis separately. The median width and height can come from different symbols. In the guide's [591 screened references](DRAWING.md#size-priors-for-genuinely-new-outlines), the Regular medians are 1,220 × 1,747 for tall shapes, 1,650 × 1,647 for compact shapes and 2,023 × 1,388 for wide ones. Those are useful starting points when there is no close peer.

## A second measure for shapes with different corners

The convex hull is the smallest convex shape enclosing the visible drawing. This study uses the square root of its area as a measure of **footprint**, a length in the same units as height. It distinguishes a thin diagonal from a square of the same width and height. Interior holes have no effect on the hull, so inspect ink area and the fill separately. A distant dot can inflate the hull.

| Apple Regular | Width | Height | Footprint | Ink / box |
|---|---:|---:|---:|---:|
| `square` | 1,457 | 1,458 | 1,443 | 34% |
| `circle` | 1,615 | 1,614 | 1,431 | 27% |
| `star` | 1,761 | 1,683 | 1,449 | 27% |
| `sun.max` | 1,703 | 1,708 | 1,445 | 22% |

The star is 15% taller than the square. The footprints of all four are within 1.3% of one another. The Regular square's footprint of 1,443 is close to the non-script median of 1,443.2. Use the square as a visual reference and the baseline and cap line to judge placement.

## Review rule

1. **Plan against three whole Apple peers** at a common point size before drawing. Start with symbols likely to appear together, then look across categories for a similar shape, complexity or layout. Give references for individual parts separate roles. Compare both cuts at 17 and 20 pt without fitting each to a box.
2. **Measure each axis independently.** The size check flags either dimension over global P95 in even one Ultralight, Regular or Black master of either delivered cut. Explain what needs room beside a named Apple peer at 17 and 20 pt. At 95% of a hard limit, explain the construction choices too.
3. **Above global P99, test a more compact alternative.** Reconsider the layout, proportions, overlap and level of detail. Protect identifying features, count, stroke weight and balance. The [blind trial](../skills/sf-builder/judging.md#resolve-a-finding) must be at least 5% smaller along each over-P99 axis in its affected master and fit within all global P99s. Compare at 17 and 20 pt beside relevant Apple peers. Choose the compact option on a tie.
4. **Over either hard limit, redesign.** Work toward the comfortable range of the peers. The program blocks delivery unless the user [explicitly authorizes that exact excess](MANUAL.md#absolute-size-exceptions). The other checks still apply.
5. **Keep the footprint as a separate signal.** `size.large` calls for one observation when either axis **and** the footprint exceed their respective P99 for the same weight and aspect group in at least two of the three masters of one cut. When another size decision is already required, it covers that signal too. The reverse P1 test picks out many intentional lines and marks, so it stays informational.

Use the signal to prioritize review. The fit check still shows differences over 20% from the main peer. It asks separately about unusual alignment or ink coverage. The growth check measures changes between weights.

**Earlier footprint study.** For each of the original 8,627 eligible Apple names, the study recalculated the upper thresholds without names sharing its first dotted component. The trial selected 0.8% unchanged. Multiplying width, height and footprint by 1.05, 1.20 and 1.30 selected 1.9%, 16.7% and 54.9% respectively. These synthetic changes tested the earlier footprint signal alone. A real peer comparison remains essential.
