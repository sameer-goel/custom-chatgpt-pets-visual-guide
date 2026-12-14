# Custom ChatGPT Pets from personal photos

This repository documents a repeatable way to turn a reference photograph into an animated ChatGPT Work pet. It targets the Pets v2 sprite format, with nine action loops, sixteen look directions, and 73 populated frames. It records the creative decisions and runs the validator bundled with the installed `work-pets:create-pet` skill. Image generation and the Pets connection are required to make and upload a pet.

## Start here

1. Read [the creation workflow](docs/WORKFLOW.md) and [the quality checklist](docs/QA.md).
2. Keep source photos and generated art in an ignored local `work/<pet-name>/` folder.
3. Review the [yoga test record](docs/QA.md#yoga-test-outcome-14-december-2026). Structural validation passed, while facial likeness still needs improvement.
4. Review the [visual blog draft](blog.md), which uses Sami Reggae as the illustrated example. The yoga test remains in the quality record.

The `work-pets:create-pet` skill and its scripts are installed locally by the Pets plugin. This repository documents their use. It does not vendor them or claim that image generation can be made deterministic.

## What can be repeated

The prompts, references, chroma key, frame extraction, composition, checks, reports, and upload sequence can be saved and replayed. Keep approved generated rows, then regenerate only a row that fails. Record input hashes and the exact atlas hash so that a validation result always refers to the bytes uploaded.

## Privacy

Personal source photos, local photo paths, credentials, upload sessions, and working sprite sheets stay out of version control. The `public-assets/` folder contains only generated images selected for the visual blog. Review every added image before publishing future changes.
