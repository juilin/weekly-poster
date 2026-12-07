---
name: create-weekly-poster
description: Create or revise a weekly-report completion poster. Use for theme ideation, an actual composition draft, style selection, and visual review of the final image. Not for writing the weekly report itself.
---

# Create a weekly poster

Default to Traditional Chinese, a landscape 16:9 image and exact display text `CV週報完成`. Take the user's current wording, aspect ratio, characters and permitted reference images over defaults. New concepts do not inherit last week's scene, props, or additional text.

1. **Theme.** If none is given, ask 「這週想用什麼主題？還沒想法的話，我可以先提三個。」 If the user says they have no idea, give three genuinely different visual stories. For each, name the action and the physical surface carrying the display text. Recommend one with a concrete reason. A supplied theme skips this step; accept combinations and explicit delegation.
2. **Composition draft.** Generate and show one actual draft using simple blocking. Plan foreground, background, size and overlap so a viewer can read the action and message without the prompt. Inspect the returned image before suggesting a style; use the composition checks in [references/visual-review.md](references/visual-review.md). Fix a broken action or unreadable message, then reinspect.
3. **Style.** Recommend one style based on the actual draft; explain how it changes light, texture or lettering. Offer at most two alternatives if useful. Use an already-specified style. If asked to handle everything, still make and inspect a draft before finishing, but do not pause for selection.
4. **Final.** Use the approved or latest chosen composition as the reference. Generate the finished image; inspect the returned image at full size and approximately 390 px wide. Check exact characters, punctuation and symbols; check that hands touch the intended objects, the style is shared by all elements, and the visual reveal works. Fix the smallest area necessary, then reinspect that area and its surroundings. After two attempts at the same defect, switch to the best earlier reference or stop and disclose the defect. Deliver one final image and a brief review note.

For revisions, track the current source image, chosen composition and style, exact text, and the latest accepted adds/removals. When the user asks for an earlier look, use that look as a style reference and retain later approved content changes. When they say to use a specific image as the starting point, use that image for composition. On “只評論” or “先給想法”, do not render.

Use whichever image tool is available; this skill does not call or require an API on its own. If no tool is available, give one usable prompt for the current step and state that no image was generated. Never report visual checks as passed without seeing the result.
