# Repeatable avatar creation workflow

The [avatar-creator skill](../skills/avatar-creator/SKILL.md) guides this process for you. This page records the technical steps it follows through the installed `work-pets:create-pet` skill and its v2 format. Check that skill's version and script help before a new run because plugin updates may change arguments. Image generation can vary across runs. Save approved outputs as checkpoints.

## 1. Prepare references and identity

Collect consented source photos. Write an identity brief naming facial landmarks, asymmetry, hair, beard, skin texture, clothing, accessories, and features that must stay unchanged. Record source file hashes. For a person, compare the first generated portrait at full size and at the eventual 192 × 208 pixel cell size. Correct enlarged eyes, smoothed skin, beard drift, or changed facial shape before generating motion.

Keep one canonical base image and its prompt. Use reference images for later image generation. Choose a chroma key that contrasts with the character. Save `pet_request.json`, `imagegen-jobs.json`, prompts, references, and a short decision log. The preparation command creates a dependency graph and layout guides.

```bash
SKILL_DIR="$HOME/.codex/plugins/cache/openai-curated-remote/work-pets/0.1.6/skills/create-pet"
RUN_DIR="work/example"
python3 "$SKILL_DIR/scripts/prepare_pet_run.py" \
  --pet-name "Example" \
  --description "A concise avatar description." \
  --pet-notes "Natural facial proportions and consistent clothing." \
  --style-preset auto \
  --output-dir "$RUN_DIR"
```

Run `python3 "$SKILL_DIR/scripts/prepare_pet_run.py" --help` if the installation path or options differ. The resulting job manifest defines the exact image outputs and required reference paths.

## 2. Generate nine action strips

Use `$imagegen` for the canonical base, then for each standard action strip with the canonical base and its layout guide attached. Save each generated image at the manifest output path. Work in dependency order. The action rows are idle (6), running right (8), running left (8), waving (4), jumping (5), failed (8), waiting (6), active work (6), and review (6). Active work means thinking or processing in place.

After each strip, run the bundled extractor and inspector. Inspect the resulting frames at normal avatar size. Confirm pose count, recognizable identity, direction, baseline, attached parts, clear background, and movement meaning. If one row fails, fix that row and keep approved rows.

```bash
STATE=idle
python3 "$SKILL_DIR/scripts/extract_strip_frames.py" \
  --decoded-dir "$RUN_DIR/decoded" \
  --output-dir "$RUN_DIR/qa/rows/$STATE/frames" \
  --states "$STATE" --method auto
python3 "$SKILL_DIR/scripts/inspect_frames.py" \
  --frames-root "$RUN_DIR/qa/rows/$STATE/frames" \
  --json-out "$RUN_DIR/qa/rows/$STATE/review.json" \
  --states "$STATE" --require-components
```

After all nine strips pass, extract the complete frame set, inspect it, compose the nine-row atlas, and render a labeled contact sheet and per-state GIFs. The relevant bundled scripts are `extract_strip_frames.py`, `inspect_frames.py`, `compose_atlas.py`, `make_contact_sheet.py`, and `render_animation_previews.py`. Confirm the jump rises and lands, the two runs alternate correctly, and the nine actions remain visually distinct.

## 3. Generate sixteen look directions

Write down what stays anchored and what moves when the character looks around. Generate a four-pose cardinal strip in order up, screen-right, down, screen-left. Extract and inspect those anchors with `extract_cardinal_anchors.py`, then build the approved reference with `compose_cardinal_anchor_strip.py`.

Generate row 9 as eight clockwise poses from 000 through 157.5 degrees. Register it with `assemble_extended_atlas.py` and inspect its spacing and direction before generating row 10. Generate row 10 from 180 through 337.5 degrees. Assemble both rows using the same registration data. The sixteen poses should form a continuous loop, with no sudden flip at either row boundary. The first direction, 000, means up.

## 4. Validate the exact upload file

Run `despill_chroma_edges.py` once on the final assembled atlas. Use `validate_atlas.py --require-v2`, `make_contact_sheet.py`, `make_direction_qa_sheet.py`, and `measure_direction_continuity.py`. Visually inspect all sixteen labeled directions and write `qa/direction-semantics.json` with an observed landmark and verdict for each. Run `validate_pet_quality.py` with the atlas, structural validation, chroma report, frame review, direction report, and continuity report. Require `ok: true`.

The exact upload image must be a transparent 1536 × 2288 PNG or WebP under 20 MiB. It has eleven rows, eight columns, 192 × 208 pixel cells, 73 populated cells, and 15 transparent unused cells. Call Pets `validate_pet_spritesheet` with the final local image path and require `valid: true`. Revalidate after every pixel change. Save the SHA-256 hash of those exact bytes.

Render and inspect a contact sheet, nine action GIFs, an all-state preview, an idle-to-jump-to-idle preview, a look loop, and still frames. If independent reviewers are available, use the bundled blind direction sheet and verdict scripts. Show motion before upload.

## 5. Add or update the avatar in ChatGPT

For a new avatar, call `prepare_pet_upload` on the exact validated file, then pass its returned `upload.upload_session_id` once to `create_pet`. Keep the returned stable ID. Select the new avatar only when requested. Confirm its metadata and state in `list_pets`. To revise an existing avatar, use the `work-pets:update-pet` skill and its stable ID. A sprite URL or upload session is temporary and is not the avatar's identity.

## Save tokens and time

- Reuse the canonical base, identity brief, and approved rows as references.
- Save every generated strip and its prompt. Keep accepted strips when a later row fails.
- Run automatic frame inspection immediately after each strip. Visual repairs then stay local to one strip.
- Reuse generated strips only when clothing, accessories, handedness, and facial identity remain correct. A simple outfit change can affect every pose.
- Cache reports against the exact image hash. Re-run checks after changing pixels or script versions.
- Keep deterministic processing in the bundled scripts. Do not spend image generation calls correcting extraction or alignment problems that those scripts can resolve.

## GitHub release gate

First test a new subject end to end and document failures, fixes, hashes, visual verdicts, and Pets validation. Then review ignored and staged files for personal photos and generated likenesses. A public draft may share selected generated previews when its unfinished quality findings are clear. Treat the avatar as a quality exemplar only after its visual review passes.
