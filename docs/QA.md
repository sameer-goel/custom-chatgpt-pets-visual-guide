# Quality and test record

Use this checklist for every new pet, including the yoga photograph used to test this workflow. Mark a check passed only with the named evidence. A valid atlas proves structural compatibility. Visual likeness and motion need separate review.

## Test subject

Record the source photo privately, its SHA-256 hash, run date, skill version, image prompts, chosen chroma key, and final atlas hash. For the yoga photograph, preserve the subject's natural eyes, brows, smile, beard texture, swept hair, bright yellow kurta, cream scarf, and joined palms. The joined palms may guide an appropriate greeting pose. Do not infer identity or unrelated personal details from the photo.

## Required checks

| Check | Evidence | Pass condition |
| --- | --- | --- |
| Canonical portrait | Full-size and pet-size previews | Face retains natural proportions and visible texture; clothing matches the source |
| Each action row | Extracted frames and row inspection JSON | Correct count, meaning, identity, connected silhouette, scale, and baseline |
| Jump and runs | Animated previews | Visible lift and landing; alternating strides in the correct direction |
| Look cardinals | Four-pose strip at pet size | Up, right, down, and left are unambiguous |
| Look loop | Labeled direction sheet and continuity JSON | Sixteen clockwise directions with stable registration and no reversal |
| Final atlas | Bundled structural validation JSON | Transparent v2 dimensions, 73 populated cells, 15 empty cells, no chroma panel |
| Final quality | `validate_pet_quality.py` JSON | `ok: true` for the exact atlas bytes |
| Pets preflight | `validate_pet_spritesheet` response | `valid: true` for the same file hash |
| Playback | Contact, GIFs, all-state preview, jump transition | No clipped limb, detached detail, distracting pop, or changed face |
| Collection | `create_pet` and `list_pets` responses | Stable ID appears with correct metadata and requested active state |

## Failure handling

Classify a failure as source likeness, pose meaning, frame extraction, alignment, chroma edge, look direction, or upload. Preserve passed rows and repair the smallest failing source. Regenerate an entire look row if its direction family is inconsistent. Reassemble and rerun checks after any repair. Record the observed failure and the fix. Never edit a report to convert a failing result into a pass.

## Earlier character runs

The earlier Reggae, Explorer, and Commander runs contain successful bundled quality reports, but each has direction continuity warnings and no saved independent blind direction verdicts. Treat them as examples of generated artifacts, not evidence that every review gate passed. Structural validation alone cannot establish facial likeness. Compare each native 192 × 208 frame with the supplied photo. Record any unavailable blind review as NOT TESTED.

## Yoga test outcome, 14 December 2026

**Structural workflow passed. Visual likeness gate remains open.** The new yoga photo produced nine action rows and sixteen look directions, totaling 73 populated frames. The first active-work row added an unrequested laptop. It was regenerated, and the corrected row passed inspection. The bundled atlas and final quality reports returned `ok: true`. Pets preflight returned `valid: true` for the revised file. Its SHA-256 is `c79f28719c7a654cb33192e6021f6d83a46d8e0144fa635888b28fd3a996bbd1`.

Independent inspection of the local `outputs/yoga/contact.png` and `outputs/yoga/look.png` found recognizable hair, beard, yellow kurta, cream stole, brooch, and joined hands. Facial details are soft in the native 192 × 208 frames. The generated face has some drift from the photograph, so exact likeness is unverified. A revised bundled chroma cleanup from the raw atlas reduced edge color, though a pink tint remains near the cream stole. The continuity report flags three local transitions. The labeled loop appears coherent on visual review.

Three independent blind reviews covered fourteen direction pairs. The combined verdict report returned `ok: true` and a review warning for one nearly downward horizontal pose. No cardinal mismatch was found. Evidence is stored locally under ignored `work/yoga/qa/`. The private source and generated art are intentionally excluded from Git.

The test demonstrates that the documented workflow can build and structurally validate a new pet. It does **not** yet meet the stated facial-detail goal. The yoga pet was not uploaded. The public visual guide describes this open issue and shares generated previews only. Improve the source art's face scale and regenerate affected rows before treating this as a quality exemplar.
