# Your photo, your animated avatar

Turn one photo into a character that moves with you in ChatGPT Work. Install the [`avatar-creator` skill](skills/avatar-creator/SKILL.md), share a photo, and let it guide you through the look, motion, checks, and creation. You can make different versions of yourself: everyday, explorer, commander, or an original superhero.

| MYni-Original | MYni-Reggae | MYni-Explorer |
| --- | --- | --- |
| [![MYni-Original motion](public-assets/original/motion.gif)](public-assets/original/motion.gif) | [![MYni-Reggae jumping](public-assets/reggae/jumping.gif)](public-assets/reggae/jumping.gif) | [![MYni-Explorer movement](public-assets/explorer/Sami-Explorer.gif)](public-assets/explorer/Sami-Explorer.gif) |

| MYni-Commander | Dr MYni | MYni-CEO |
| --- | --- | --- |
| [![MYni-Commander idle](public-assets/commander/idle.gif)](public-assets/commander/idle.gif) | [![Dr MYni portal jump](public-assets/dr-myni/portal-jump.gif)](public-assets/dr-myni/portal-jump.gif) | [![MYni-CEO motion](public-assets/ceo/motion.gif)](public-assets/ceo/motion.gif) |

## Start with one photo

You need Codex with the ChatGPT Pets connection and image generation available. The visible character is your **avatar**. “Pets” remains the name of the ChatGPT setting and the underlying tools.

1. Install this repository's [avatar-creator skill](skills/avatar-creator/SKILL.md) with Codex's `$skill-installer` from [`skills/avatar-creator` on GitHub](https://github.com/sameer-goel/custom-chatgpt-pets-visual-guide/tree/main/skills/avatar-creator). Ask Codex to install that GitHub skill path.

2. Start a new turn, attach a clear photo of yourself, and say:

   ```text
   Use $avatar-creator to make an animated avatar from this photo. Keep my real facial details. Guide me through the choices and show the animation before adding it to ChatGPT.
   ```

3. If the skill needs a choice about the look, outfit, or signature gesture, answer it. The skill asks for a clearer face photo only when needed, prepares a visual brief, generates the animation, checks the result, and adds the avatar after the final file passes validation. Tell it if you want the new avatar selected.

The skill handles the production workflow. You choose what feels like you and review the moving result. Image generation can vary, and a valid animation file alone cannot prove facial likeness.

## What the skill gives you

- **A recognizable face:** it compares the face at portrait size and at the small size used in ChatGPT, watching for changed eyes, beard, hairline, and skin texture.
- **A character with range:** it maps your idea to nine supported action loops and sixteen look directions, including greetings, jumping, waiting, active work, and review.
- **Costumes and character ideas:** it can plan alternate looks, tools, multiple arms, and a portal scene within the supported animation format. A lasting costume change needs a separate avatar variant.
- **Repeatable production:** it saves approved source art, extracts and checks each animation row, assembles the final sheet, validates the exact bytes, and keeps motion previews for review. A failed row can be repaired without starting every row again.

| MYni-Original | MYni-Reggae | MYni-Explorer |
| --- | --- | --- |
| ![MYni-Original portrait](public-assets/original/portrait.png) | ![MYni-Reggae portrait](public-assets/reggae/Sami-Reggae-HD.png) | ![MYni-Explorer portrait](public-assets/explorer/Sami-Explorer.png) |
| [Motion](public-assets/original/motion.gif) | [Blink](public-assets/reggae/Idle.gif) | [Movement](public-assets/explorer/Sami-Explorer.gif) |

| MYni-Commander | Dr MYni | MYni-CEO |
| --- | --- | --- |
| ![MYni-Commander portrait](public-assets/commander/portrait.png) | ![Dr MYni portrait](public-assets/dr-myni/portrait.png) | ![MYni-CEO portrait](public-assets/ceo/portrait.png) |
| [Idle](public-assets/commander/idle.gif) | [Portal jump](public-assets/dr-myni/portal-jump.gif) | [Motion](public-assets/ceo/motion.gif) |

## Why this exists

In [“I and I” on Medium](https://medium.com/@inner-intelligence.org/just-do-227e1023e304), Sameer calls MYNI “My Digital Avatar” and invites readers to begin with one photo and a simple prompt. The article connects seeing your own face in a digital companion with attention to your choices and actions. This repository turns that invitation into an installable, guided creation workflow. It creates a visual avatar; it does not claim to model your mind or make decisions as you.

## Go deeper

- [Visual avatar guide](blog.md): MYni-Reggae from portrait to motion.
- [Production workflow](docs/WORKFLOW.md): the repeatable steps behind the skill.
- [Quality record](docs/QA.md): what passed, what remains imperfect, and the independent yoga-photo test.
- [Superhero example](skills/avatar-creator/references/hero-variants.md): costumes, extra arms, tools, and transformation scenes.

## Privacy and technical note

Your source photos and working files stay outside this public repository. Its `public-assets/` folder contains selected generated examples. In ChatGPT, the feature and API are named Pets. The installed `work-pets:create-pet` skill and its bundled scripts supply the supported sprite-sheet format and validator; `avatar-creator` guides the person-facing decisions and uses those tools. You need the Pets connection and image generation to create and add an avatar.
