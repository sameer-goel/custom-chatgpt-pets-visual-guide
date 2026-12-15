---
name: avatar-creator
description: Guide someone from a reference photo to a personal animated ChatGPT Work avatar, with optional costumes and superhero powers. Ask for the photo when missing, preserve likeness, create and review motion, and deliver the avatar through the Pets integration.
---

# Avatar Creator

Create a recognizable, animated avatar from a person's photo. Start with one clear photo and guide the person through the work in short visible stages. The user-facing word is **avatar**. `Pets`, `pet`, and names such as `create_pet` are product UI, schema, and tool terms; use them only when referring to those exact interfaces.

When someone asks to create or revise their likeness without a photo, ask them to attach one clear face photo, preferably showing the full body or outfit too. Tell them they may add a second outfit or pose reference if they want. A photo already attached is sufficient to begin; do not make them fill out a form. For a concept or prompt only, use placeholders and do not require a photo. If image generation or the ChatGPT Work Pets integration is unavailable, state which prerequisite is missing before promising creation. The skill file itself cannot supply those services.

## The guided journey

Use the creation skill's required four-step checklist. Map its steps to these avatar stages, giving a brief progress update as each artifact is ready:

1. **Your photo:** inspect the reference and establish a short identity brief. Name the best source for face, clothing, pose, and accessories. If the face is too unclear to verify, ask for a clearer face photo before claiming likeness or uploading.
2. **Your look:** infer a sensible style and name from the request and photo. Ask only for a choice that materially changes the result. Generate one canonical full-body avatar and compare face and silhouette with the reference at full size and at the final display size. Preserve natural eye size, face shape, hairline, beard or facial hair, skin texture, expression, and visible asymmetries. Do not silently beautify, enlarge eyes, or smooth away details. Record the approved image and prompt for reuse.
3. **Your movement:** map the concept to the nine supported animation states and sixteen look directions. Before generating animation strips, create a visual storyboard for each signature action. Show the canonical avatar beside numbered key poses, the action trigger, direction, hand and prop assignments, portal or costume beats, and the return from the last frame to the first. When comparing possibilities, show every possibility at the actual `192x208` display size, with a short legibility verdict for each. Mark concept panels as planned so they cannot be mistaken for approved frames. Review the board with the user, then generate grounded state strips from the approved canonical avatar. Keep appendages, costume parts, and held objects connected. Show an action contact sheet and actual motion previews.

   **Pets-readiness flag:** A cinematic storyboard with scenery, lighting, portal rings, labels, or differently scaled characters is a story reference only. Before calling a possibility viable for ChatGPT Pets, show a compact whole-body pose family on clean transparency or removable chroma, with one consistent character scale, safe padding, attached effects, and no scenery or loose glow. Inspect the actual `192x208` cells. Mark any failed identity, silhouette, clipping, or extractability check as **NOT PET-READY** and repair it before producing state strips. A pose concept is still not an atlas: only the bundled extraction, assembly, and final validation can establish upload readiness.
4. **Your review and avatar:** run the installed Pets creation or update skill's bundled extraction, assembly, direction, chroma, and quality checks. Inspect likeness, frame-to-frame continuity, all directions, and the exact encoded atlas that would be uploaded. Repair only the failing source row when possible. A passing file validator does not establish facial likeness; report any unresolved visual issue. After the preview has been shown and the exact bytes pass local and Pets preflight validation, create or update the avatar through the integration. Select it only if requested. Verify its stable ID, metadata, and active state, then give the user links to previews and a concise quality summary.

Use the installed `$work-pets:create-pet` skill and its sprite-sheet contract for a new avatar. Use `$work-pets:update-pet` for an existing avatar and preserve its stable ID. These authoritative skills own the v2 atlas geometry, image-generation jobs, bundled scripts, Library artifacts, validation gates, and upload sequence; follow them rather than rebuilding those mechanics here. Use `$imagegen` for every generated or edited visual. Never claim that this skill alone installs the Pets integration or creates an avatar when those tools are unavailable.

## Variants and powers

For outfits, props, extra arms, portals, or superhero scenes, read [the advanced character guide](references/hero-variants.md). Use one face identity across variants. A looping animation must return to a compatible starting appearance; a lasting costume change needs a separate avatar variant. The runtime has nine fixed action types, so express extra gestures as pose beats within a compatible state rather than claiming new action types.

## Reuse and delivery

Keep the source photo private. Save the identity brief, prompt, canonical art, approved rows, inspection reports, contact sheets, motion previews, exact atlas hash, and service validation in the user's Library as directed by the Pets skill. Reuse approved rows and deterministic scripts across revisions; regenerate only visuals that fail. Do not publish a person's source photo or generated likeness to a public repository without their instruction.

If the user asks for a copyable starting instruction, give [the one-photo prompt](references/master-prompt.md). If they ask only for a concept or prompt, stop after that deliverable without creating or changing an avatar.
