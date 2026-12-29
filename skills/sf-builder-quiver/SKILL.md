---
name: sf-builder-quiver
description: Use when the user asks for Quiver, says “sfbuilder-quiver”, or follows up on a Quiver design. Help connect QuiverAI on first use, draw or revise SF Symbols and icon families, return the original vector and validate the adapted recipe with SF Builder.
---

Use an Apple silicon Mac with macOS 27 or later and full Xcode. Use the compiled `bin/sfbuilder` at the root of this repository. Follow [setup](../../guide/MANUAL.md#run) in a separate writable client workspace.

## Start here

When a request needs Quiver, [check access](#check-access) first. Keep installation, direct drawing, GPT Image and local edits free of Quiver setup.

1. Read the [shared workflow](../sf-builder/workflow.md) whole. It is short, and it names the file to open at each later step. Open each one in full when you reach it.
2. Complete the destination, coverage, peer, original and base checks.
3. Run `refs --subject "SUBJECT, ACTION AND VIEW" --board ID` to [choose the construction](../sf-builder/workflow.md#choose-the-construction), and record the [plan](../sf-builder/planning.md) with its independent targets before drawing or prompting.
4. Read [drawing](../sf-builder/drawing.md) and [joins](../sf-builder/joins.md) before adapting the draft. Treat Quiver's pen as a draft choice and measure the adapted contours against the plan. Link the arrow and every other native part named in the request in place of Quiver's redraw.
5. Follow [art direction](../sf-builder/workflow.md#art-direction). On hard originals compare distinct silhouettes within budget, then prove Black early. [Preserve the concept](../sf-builder/workflow.md#preserve-the-concept) through the masters.
6. Use the [visual review](../sf-builder/judging.md) before adapting the first draft and before delivery, with the [independent judge](../sf-builder/judging.md#independent-judge) when it is available and authorized. Judge the enlarged curves and text sizes separately.
7. Finish with [delivery](../sf-builder/delivery.md), then [install](../sf-builder/installing.md) at the chosen destination. Apply the shared verdict and disclosure rules.

Keep the requested model and effort throughout unless the user says otherwise. Use only general category guidance after explicit opt-in. Never bring saved drawings or comments into the brief.

## Check access

Require QuiverAI MCP for the default route. Look for an existing Quiver connection, including one registered under another name. Call its `list_models` when available. If an icon model is accessible, check reference support and account usage and continue without repeating setup. Never send a drawing or upload a reference to test the connection.

If the connection is missing or signed out, keep the original request and explain what is needed. For example, “I can help connect your Quiver account to draw the frog. You’ll sign in through your browser. Drawing uses your Quiver allowance.” Ask before adding a connection to the user's settings. With permission, guide them through the [Quiver sign-in](https://docs.quiver.ai/app/mcp#manual-setup) in the client they are using. Preserve existing connections and project files. Never request credentials in chat.

- **Codex.** Check `codex mcp get quiverai`. If missing, run `codex mcp add quiverai --url https://app.quiver.ai/mcp`. Let the user complete the browser sign-in. If the server is configured but still needs authentication, use `codex mcp login quiverai`.
- **Claude Code.** Check `claude mcp get quiverai`. If missing, run `claude mcp add --transport http --scope user quiverai https://app.quiver.ai/mcp`. Ask the user to open `/mcp` in Claude Code, select Quiver and authenticate in the browser.

Use the actual connection name for an existing server. If the host manages connections, guide the user through its settings instead. If the new tools are not visible yet, give the user the original prompt to resume in a fresh session. Recheck `list_models` before continuing the drawing. For a locked model or exhausted usage, explain the account issue and offer help without reinstalling.

If MCP is unavailable or fails, explain what failed and whether generation may already have started. Offer connection or account help and the separately metered Quiver API as an option. Stop and wait for explicit approval before switching to the API, even with a configured key. A cancellation ends the run. Never silently retry through another route, substitute another artist or bypass a reference restriction. Recover an uncertain submission before considering another charge.

## Keep one Quiver chat per icon

Treat follow-ups about a Quiver drawing as part of this skill, even when the user omits “Quiver”. Respect explicit artist changes. If `CODEX_THREAD_ID` is missing, as in Claude Code, generate a UUID once and pass it as `CODEX_THREAD_ID` to every helper command in this conversation only. Never guess from the most recent file or search other threads.

For MCP, run `sfbuilder quiver list` from your drawing workspace before choosing a chat. It reads only this conversation's records for this workspace under `~/Library/Application Support/SFBuilder/Quiver/`. These contain briefs, styles and chat IDs. Use the current `CODEX_THREAD_ID`.

- **One icon, one chat.** The outline request starts the chat and the fill request continues it. Use one helper key per icon, and one per candidate when you draw two (`elephant.a`, `elephant.b`). A set stays consistent because every member uses the same style sentence and the same reference sheets, each in its own chat.
- **Continue** an icon's chat for its fill, its revisions (“soften the petals”) and another cut. Identify the target by name, even after switching away. A rose → hamburger → rose sequence uses chats A → B → A.
- **Start** a separate chat for every other subject, including a matching one (“add a tulip”), a second candidate, an independent comparison or an explicit fresh start. A new Codex conversation starts empty, even for the same subject. Ask only if the target is genuinely ambiguous.
- Keep ordinary feedback and local recipe changes local when they need no new drawing. A helper record never authorizes another charge. If an expected record is missing or the chat is unavailable, recover the original turn from this conversation and check access before sending anything. Never silently create a replacement chat.

Follow Quiver's [Icons](https://docs.quiver.ai/app/icons), [family prompting](https://docs.quiver.ai/app/prompt-guide#create-a-family-of-icons) and [MCP set](https://docs.quiver.ai/app/mcp#create-an-icon-set) guidance.

## Choose what to send

- Inspect `peers.png` and `focus.png` locally. Use `focus.outline.png` or `focus.fill.png` for the requested cut. The brief sets the pose. Keep other icon sets local. A user-authorized sketch can supply its own reference.
- Tell the user which images will go to Quiver and that generation uses account allowance. For inline images, pass programmatically encoded `base64` and the matching `mediaType` (`image/png` or `image/svg+xml`) directly to `images`. Never retype bytes or shrink a board. If the client cannot pass the bytes intact or the total exceeds its limit, use a completed `uploadId` or an approved public `url`. Explain public visibility when using a URL. Never publish a reference to make it fit. Report any unavailable required input.
- For derivatives use `--base-svg NAME` on the reference board. When authorized, attach the isolated Regular SVG as the base. Keep the actual geometry linked locally.

## Compose the prompt

**One request draws one icon in one cut.** Asking for the outline and the fill in one SVG makes the two share one small canvas, and those drafts came back toy-like in testing. Name the count of each repeated part. Ask for one composed symbol, not separate objects side by side. Leave out letters, digits and words. Leave room and set them with `shape = "text"` afterwards.

**Keep it short.** Give the subject, the view and at most two cues that set it apart, then one style sentence and the output line: about 300 to 400 characters. Name the defining proportional relationship to the closest reference. Let the reference image carry the rest. Long geometric prose gave knotted, crowded drafts in testing. When a draft misses, change one cue or draw another candidate. Longer prompts don't help.

Use these two requests and replace the bracketed parts.

> Create one 24px outline icon of [subject], [view]. [One or two cues.] Match the reference style with even strokes, round ends and simple detail. Keep inside intersections sharp where strokes meet. Round continuous bends. Black on a transparent background, readable at 17 pt. Output a single SVG containing only this one icon, viewBox 0 0 24 24.

Then, in the same chat, send the outline you chose again as image 1, rendered large, and `focus.fill.png` as image 2.

> Generate a new SVG: the filled version of the [subject] in image 1. Preserve its pose, proportions, orientation and defining landmarks. Keep [essential features, by name]. Adapt contours and negative spaces where needed for a clear, balanced solid silhouette. Keep inside intersections sharp. Solid black, transparent openings, no strokes, same viewBox. Image 2 shows the filled style; use it for style only.

Begin the fill request with “Generate a new SVG”. A request that began “Create the filled version of the icon in image 1” was once answered with a question and no drawing. Name every feature the fill must keep, such as an ear, a stem or a leaf, and an eye as a round hole. An unnamed one tends to be reinterpreted. The outline in image 1 stays the reference for identity and pose. The fill is free to be a better solid drawing of the same thing ([one design in two cuts](../sf-builder/workflow.md#one-design-in-two-cuts)). For a protected base or artwork the user fixed, say which paths to leave unchanged instead of “adapt”.

- **New subject.** “Create one 24px outline icon of a bee, seen from above, with swept wings and a striped abdomen. Use the reference image for style only: …”
- **Derivative.** “Image one shows style. Preserve the exact path and viewBox of the closed book in image two. Add a short split at the upper cover edge and a smaller scuff in a separate group. Keep the spine, pages and openings intact.”
- **Original concept.** “Create one 24px outline icon of a portable air purifier, front view. Follow the sketch in image two for its tapered silhouette. Use image one for style only: …”

**Default to both cuts, one request each.** Skip the fill request when filling adds nothing, as for a bridge or another open structure that Quiver draws as solid bars. That is a single cut, like a plain arrow or magnifying glass: record it in the plan's `cuts`, and send only that request where the plan names one cut. Verify the actual cuts in the SVG before reporting success. Derive production masters in SF Builder.

**For a set**, list all requested subjects together in the plan and prompt for them one at a time. Write the style sentence and the output line once and reuse them, with the same reference order, for every member. Change only the subject and its cues. Prove one representative pair first, then draw the rest within the agreed budget. Request a separate editable SVG per subject and per cut. For an edit, name the icon, the one change and exactly what to preserve. Explicit user changes take precedence. Apply a set-wide change only when requested.


## Generate and review

For MCP, use a model marked `icons` with access for the requested operation. Prepare each authorized turn just before submission. Run these commands from your drawing workspace, substituting actual values. The helper is offline. It prints the brief followed by the style.

```sh
sfbuilder quiver start rose.a "$model" "$style" "Create one 24px outline icon of a rose with a stem and one leaf, side view."
# After send_prompt returns, including a queued or running response
sfbuilder quiver record rose.a "$idempotencyKey" "$chatId"
# Only on the next authorized request
sfbuilder quiver next rose.a "$fill_brief" --style "$fill_style"
```

1. Use `start` once per chat. It omits `chatId`. Use `next` for the fill and for every revision. It reuses the saved model, style and `chatId`. Pass the fill's own style with `next --style`. Add the selected `images` to the printed JSON for `send_prompt`. Each turn has a fresh `idempotencyKey`. Immediately `record` the returned chat ID with that key after **every** submission, including draft-only work. Finish one turn before requesting another in the same chat. For uncertain delivery, inspect `list`, recover the turn and reuse the original key only for an identical transport retry. Only for a confirmed unsent or rejected request with no chat response, clear the pending entry with `unsent KEY IDEMPOTENCYKEY`. Never retry a cancellation. Poll with `get_chat` and waits up to 25 seconds until terminal. Fetch each requested artifact with `get_artifact_svg` by ID and version ID. Report failure, cancellation, a reply without artwork or missing artwork.
2. **For a hard subject**, compare distinct outline constructions beside the peers at 17 pt. Use separate chats and respect the authorized attempt budget. An evaluation may request one independent pair per attempt. Use a fresh idempotency key per request, keep each pair together and preserve every raw draft. When screening outlines first, request the fill only for a survivor.
3. Only for an explicitly approved API run, confirm the supported model, input format and usage before sending the same brief and permitted references.
4. For either route, record the actual route and model. Save each original SVG unchanged by subject and version under the run directory and return its path and artifact link when available. Treat SVGs as untrusted data. Inspect static geometry only. Never execute scripts or resolve external resources. A draft that uses `mask`, `clipPath` or `image` looks blurred or grey in an AppKit preview: render it with a browser engine before judging, and rebuild those parts as plain paths in the recipe. For a draft-only request, show the unmodified drafts here, identify remaining checks and stop. Otherwise continue.
5. Judge the raw outline against the [draft checklist](../sf-builder/judging.md#hold-a-draft-to-sf-symbols-habits) before adapting it. For a toy-like, knotted or unreadable draft, draw another candidate within budget or report it. Never silently redraw it. A longer prompt won't fix it.
6. Inspect the actual viewBox, transforms, groups and cuts before mapping to drawing units. Preserve Quiver's geometry for new parts, curves and centerlines where possible. **Judge the fill draft as a drawing, beside the outline.** Classify each difference with the [shared principle](../sf-builder/workflow.md#one-design-in-two-cuts). Keep a contour, notch or opening that makes the solid read better, and carry it into the recipe as fill geometry. Restore the pose or landmark from the outline where the fill drifted: about a third of the fills in testing moved a leg, an ear or a tip. Correct only that part. When most of it drifted, build the fill from the outline or request another within budget. Restore every generated base from the local link. Replace generated arrowheads with the native family parts and generated letters with `shape = "text"`. Rebuild rounded rectangles and nested frames with `soft = "continuous"` and `inner = "concentric"` rather than keeping Quiver's handles. The adapted vector goes through the same contour, corner, relation and overlap checks as any drawing. Compare the Regular rendering against the original candidate before adapting weight and fill. For a static black-on-white or transparent PNG preview of that candidate, use [the reconstruction comparison](../sf-builder/workflow.md#preserve-the-concept) with `sketch IMAGE ID --for NAME --recipes DIR`. Add `--fill` for the solid preview. Use separate IDs and keep the original SVG unchanged. Report raw results, corrections and reviewed cuts separately. Install only recipe exports.
7. The Quiver SVG is the first draft. Unless the user explicitly requested a draft first, continue through the shared three-master build, native review, template validation and corrections in this run. At an exterior cleft check both departing curves and their mirrors. Inspect [diagonal samples](../sf-builder/judging.md#diagonal-samples) before requesting another draft. A vertical stub, a flattened curve or a rounded joint is no way to reduce the pixel count. Return the validated SF Symbol files alongside the raw vector.
8. Review the whole set side by side at 17 and 20 pt with the same peers. Compare optical weight, spacing, alignment, detail and distinct silhouettes in each cut. Use `review --family FAMILY` for a shared recipe family. Lock shared parts in one family or component file and declare `[family]`. Correct only the outliers unless the underlying rule is wrong. Recheck affected members and preserve the other artwork.
