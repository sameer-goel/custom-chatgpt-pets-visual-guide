# Costume and superhero avatar variants

Read this when the user requests costumes, extra limbs, tools, powers, or a transformation scene. Keep the core face and body identity from the main `SKILL.md` throughout every variant.

## Design map

Record a base costume and each alternate costume's materials, silhouette, colors, and distinguishing pieces. For each arm, record a shoulder origin, depth order, clothing, natural joint bend, hand, and any held tool. Extra arms should share the main pair's skin and fabric detail unless the user asks for a different material. Every tool needs a stable grip and readable shape at avatar size. Preserve handedness and prop role across frames and gaze directions.

Make the visual character original. A named superhero or film character may inspire mood or motion, but use distinct costume details, markings, and identity for the user's avatar.

## Map the signature scene

Storyboard portal entry, crossing, costume change, exit, and landing against the available movement frames. Show numbered key poses and a loop-back arrow before generating a row. If an arm count changes within a loop, show the reverse change or portal reset explicitly; the first and last frames must connect without a pop. Keep fire rings and other effects touching or overlapping the avatar, inside their frame, and cleanly extractable. Reject ghost arms, detached effects, afterimages, blur, floating symbols, and props that change hands. A looping row must return to the opening costume and a compatible pose before repeating. For a lasting new costume, create or update a separate avatar variant if requested.

Make a second, production-facing pose board after any cinematic exploration. Use isolated full-body silhouettes at consistent scale with no scenery, floor, shadow, detached particles, or decorative glow. Keep every wing, portal segment, tool, and costume piece inside its own `192x208` safe area; simplify anything that disappears or overwhelms the character at that size. Label the cinematic board **STORY ONLY** and the pose board **CONCEPT / NOT VALIDATED** until real strips and the final atlas pass the Pets gates.

Check the frame plan against the installed Pets contract: `running-right` and `running-left` show travel, `jumping` leaves and returns to the baseline, and `running` means active work in place. The other six states and sixteen look directions keep their required meanings. Preview the signature scene both as still frames and in motion. Reject face drift, limb detachment, costume pops, clipping, or an unreadable action before upload.

## Copyable advanced prompt

```text
Use $avatar-creator to create [AVATAR NAME] from my attached photo. Keep my actual eyes, brows, nose, face shape, hairline, beard or facial hair, skin texture, and natural asymmetries in every frame. Base outfit: [DETAILS]. Alternate outfit: [DETAILS OR NONE]. Character concept: [ORIGINAL POWERS AND PERSONALITY]. Arms: [NUMBER]; make each arm fully attached with matching skin and clothing detail. Hand map: [HAND -> TOOL OR GESTURE]. Signature scene: [PORTAL OR POWER MOVE]. Map it to the supported actions and make it loop cleanly. Show a face comparison and motion preview, repair visual failures, validate the exact final atlas, then add it to my collection. [Make it active / leave my current avatar active].
```
