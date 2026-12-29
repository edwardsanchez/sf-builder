---
name: sf-builder-gptimage
description: Use only when GPT Image is requested for a custom SF Symbol. Requires Codex image generation or the OpenAI GPT Image API. Rebuild the raster concept as an editable SF Builder recipe.
---

Use an Apple silicon Mac with macOS 27 or later and full Xcode. Use the compiled `bin/sfbuilder` at the root of this repository. Follow [setup](../../guide/MANUAL.md#run) in a separate writable client workspace.

## Start here

1. Read the [shared workflow](../sf-builder/workflow.md) whole. It is short, and it names the file to open at each later step. Open each one in full when you reach it.
2. Complete the destination, coverage, peer, original and base checks. Preserve a supplied sketch as a visual reference.
3. Run `refs --subject "SUBJECT, ACTION AND VIEW" --board ID` to [choose the construction](../sf-builder/workflow.md#choose-the-construction), and record the [plan](../sf-builder/planning.md) with its independent targets before drawing or prompting.
4. Read [drawing](../sf-builder/drawing.md) and [joins](../sf-builder/joins.md) before rebuilding the geometry, and use the independent Small targets for it. Link the arrow and every other native part named in the request instead of tracing the sketch's version.
5. Follow [art direction](../sf-builder/workflow.md#art-direction). On hard originals compare distinct silhouettes within budget, then prove Black early. [Preserve the concept](../sf-builder/workflow.md#preserve-the-concept) through the masters.
6. Use the [visual review](../sf-builder/judging.md) before adapting the first draft and before delivery, with the [independent judge](../sf-builder/judging.md#independent-judge) when it is available and authorized. Judge the enlarged curves and text sizes separately.
7. Finish with [delivery](../sf-builder/delivery.md), then [install](../sf-builder/installing.md) at the chosen destination. Apply the shared verdict and disclosure rules.

Keep the requested model and effort throughout unless the user says otherwise. Use only general category guidance after explicit opt-in. Never bring saved drawings or comments into the brief.

## Prompt and rebuild

Require GPT Image with reference input, including for simple shapes and derivatives. Prefer the built-in Codex GPT Image tool. Otherwise use an authorized GPT Image API image edit with the board as input. Check available cost information before generating. If neither route works, stop this run and identify the missing access. Never switch to Quiver, a different image model or a model-only drawing.

Tell the user which references will go to GPT Image. Inspect `focus.png` and any authorized user images. In Codex pass local paths in `referenced_image_paths`. For chat attachments use the tool’s supported image inputs. If the tool cannot accept all essential references together, explain the limitation before generating. Keep paths and project details out of the prompt.

Specify what each input controls. When the user wants an existing character in a new action, give GPT Image that exact character as the identity reference. State what must stay and what must move. A pose reference controls the action. The clean SF rows guide proportions, spacing and weight. Avoid references whose pose fights the brief. For a derivative, protect the linked base and request only the change. Request one candidate per generation. Respect the allowed attempt count and use equal budgets for comparisons.

Default to both cuts in the first sketch. One candidate includes the pair. Where the plan's `cuts` names a single cut, request only that glyph and omit the side-by-side layout. Ask for one composed symbol, not separate objects side by side. Leave out letters, digits and words. Use a plain placeholder and set the text with `shape = "text"` afterwards. Leave arrowheads simple; they are replaced by the native family parts.

```text
Draw a matched Regular outline and fill pair of [subject] in [view]. Show [count] [essential parts] as one symbol. [Identify the pose or identity input if present and describe the requested change.] Draw one design twice: same subject, pose, proportions, parts and landmarks on both sides. Adapt the fill's contours and openings where a solid shape needs it to stay clear and balanced, with true openings. Preserve [fixed features]. Use [reference row] for [specific construction cue] and [reference row] for [spacing or weight]. Keep inside intersections sharp where strokes meet. Round continuous bends and exposed ends. Keep [opening] clear at 17 pt. Center the black outline on the left and fill on the right in equal square cells on white, with clear margins. Omit text, labels, grid, shading, texture and background objects.
```

When rebuilding an exterior cleft, preserve the sweep of both edges, including their mirrors. Inspect [diagonal samples](../sf-builder/judging.md#diagonal-samples) in the exported drawing. A vertical stub, a flattened curve or a rounded joint is no way to reduce the pixel count.

Confirm the intended cuts are present and inspect each at 17 pt. Reject doubled outlines, unwanted perspective and a wrong count. Keep a difference that helps the solid read clearly while preserving [one design in two cuts](../sf-builder/workflow.md#one-design-in-two-cuts).

Preserve the original PNG under the run directory. For one cut, run `sketch IMAGE ID`. For a clean equal-cell pair with the outline on the left, use `sketch IMAGE ID --pair`. Otherwise separate the two copies without resizing and use distinct IDs. Translate the landmarks on the grid into a minimal spline or centerline path. The bitmap itself is not auto-traced, embedded or shipped. Restore linked parts, native arrowheads and font lettering. Build corners with the engine's options.

[Compare the reconstruction](../sf-builder/workflow.md#preserve-the-concept) with `sketch IMAGE ID --for NAME --recipes DIR`. Add `--pair` for the paired source, or `--fill` for an isolated fill. Inspect each `reconstruction.png` before moving beyond Regular. Preserve the best silhouette and correct local drift. The editable drawing still needs all contour, corner, relation and overlap checks.

Unless the user explicitly requested a draft first, complete the shared three-master build, native review, template validation and corrections in this run. Return the original concept and reviewed SF Symbol SVGs separately.
