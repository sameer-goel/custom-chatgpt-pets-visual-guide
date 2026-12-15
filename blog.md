# From one photograph to an avatar that moves

*A visual guide to creating your own ChatGPT avatar, following MYni-Reggae from portrait to animation.*

**Draft status** — MYni-Reggae is a working example with 73 validated frames. Its direction continuity report contains three transitions flagged for visual review. This post shares generated images. Original photographs remain private.

One portrait can suggest a character. A moving avatar needs much more. It must still look like the same person while it blinks, runs, greets, pauses, reacts, and looks around. The [installable avatar-creator skill](skills/avatar-creator/SKILL.md) guides you from one photo through those decisions and checks the result before adding it to ChatGPT.

Sameer's [“I and I” article](https://medium.com/@inner-intelligence.org/just-do-227e1023e304) calls MYNI “My Digital Avatar” and starts with one photo and a simple prompt. The moving face makes the companion personal. This guide shows the visual work behind that invitation.

## A glimpse of the characters

| MYni-Original | MYni-Reggae | MYni-Explorer |
| --- | --- | --- |
| ![MYni-Original in a cyan-trimmed hoodie](public-assets/original/portrait.png) | ![MYni-Reggae in a striped cap, sunglasses and long locks](public-assets/reggae/Sami-Reggae-HD.png) | ![MYni-Explorer in a brown hat and travel clothes](public-assets/explorer/Sami-Explorer.png) |
| [Motion preview](public-assets/original/motion.gif) | [Blink preview](public-assets/reggae/Idle.gif) | [Motion preview](public-assets/explorer/Sami-Explorer.gif) |

| MYni-Commander | Dr MYni | MYni-CEO |
| --- | --- | --- |
| ![MYni-Commander wearing a fringed coat over gold armor](public-assets/commander/portrait.png) | ![Dr MYni with six hands](public-assets/dr-myni/portrait.png) | ![MYni-CEO in a navy suit](public-assets/ceo/portrait.png) |
| [Idle preview](public-assets/commander/idle.gif) | [Portal jump preview](public-assets/dr-myni/portal-jump.gif) | [Motion preview](public-assets/ceo/motion.gif) |

These are different looks drawn from personal photos. The face is the anchor. Eyes should stay their natural size, brows retain their shape, and skin and beard texture should remain visible. At avatar size, those details are easy to lose, so the small animation frames need their own review.

<details>
<summary>Open example animation and gaze sheets</summary>

| Character | Actions and poses | Gaze directions |
| --- | --- | --- |
| MYni-Reggae | ![Reggae action sheet](public-assets/reggae/contact.png) | ![Reggae gaze sheet](public-assets/reggae/look.png) |
| MYni-Explorer | ![Explorer action sheet](public-assets/explorer/contact.png) | ![Explorer gaze sheet](public-assets/explorer/look.png) |
| MYni-Commander | ![Commander action sheet](public-assets/commander/contact.png) | ![Commander gaze sheet](public-assets/commander/look.png) |

</details>

## The workflow at a glance

**Photograph → identity brief → full-size character → nine action strips → four gaze anchors → sixteen gaze poses → validated sprite sheet → motion preview → your avatar in ChatGPT**

The image-generation steps are creative and can vary between runs. The layout, frame extraction, validation, and reports are repeatable. We save every approved strip so that a later mistake only requires fixing the affected row.

### 1. Find the character in the photograph

Start with the visible details that make the person recognizable. Record the eye shape, brow asymmetry, hairline, beard, smile, skin texture, clothing layers, and accessories. Choose one outfit and a small set of gestures. Generate a full-size portrait, then look at it beside the source photo and at the size of one avatar frame.

![Full-size Reggae portrait with striped cap, sunglasses and long locks](public-assets/reggae/Sami-Reggae-HD.png)

The Reggae photograph gave us a striped cap, dark sunglasses, long locks, white shirt, jeans, and an open smile. The portrait establishes these details before motion begins. The sunglasses conceal the eyes, so the smile, beard shape, nose, and head silhouette carry more of the likeness review.

### 2. Make actions that read in a small frame

The ChatGPT avatar format has nine action rows. Each row is generated as a separate strip, then extracted and inspected. This keeps changes local when a gesture fails.

![Contact sheet showing MYni-Reggae's nine actions and gaze rows](public-assets/reggae/contact.png)

| Action | What to check |
| --- | --- |
| Idle | A visible blink or breath while the feet stay planted |
| Run right and left | Clear facing direction and alternating stride |
| Wave | A greeting made by the arm or hand |
| Jump | Feet leave the baseline and return to it |
| Failed | A readable reaction and recovery |
| Waiting | A request for help or input |
| Active work | Focused thinking or processing in place |
| Review | A distinct checking or inspecting pose |

The same row-by-row check applies here. Each strip has its own pose count and meaning. If one gesture adds an unwanted prop or changes the cap, sunglasses, beard, or locks, repair that strip and keep the approved rows.

![Reggae jump preview showing lift and landing](public-assets/reggae/jumping.gif)

### 3. Let the character look around

Make four clear reference poses first, looking up, right, down, and left from the viewer's perspective. Build the intermediate poses as one clockwise loop. The head and gaze lead while clothing and feet remain registered to the same position.

![Labeled sheet of sixteen Reggae gaze directions](public-assets/reggae/look.png)

The sheet makes the order inspectable. A blind review asks other viewers to classify directions without seeing the intended labels. The Reggae run has a labeled visual review and three numerical continuity warnings. Its independent blind-direction verdicts were not saved, so that part remains untested for this example.

### 4. Check the actual moving avatar

The finished sprite sheet is 1,536 × 2,288 pixels. It has eleven rows, eight columns, 73 populated frames, and fifteen transparent unused cells. Each frame is only 192 × 208 pixels. We run the bundled atlas and quality checks, inspect action GIFs, and ask Pets to validate the exact file that would be uploaded.

![Full Reggae sprite sheet with all 73 frames](public-assets/reggae/spritesheet.png)

The Reggae sheet passed the bundled atlas and quality checks and was created in ChatGPT. Those checks establish file compatibility and frame structure. Natural likeness still needs visual judgment at the actual 192 × 208 display size, especially where sunglasses cover the eyes.

## What makes the process repeatable

Keep an identity brief, the original references, the approved base portrait, each generated strip, its prompt, and the inspection report. Record the source and final file hashes. When a strip fails, repair it and rebuild the sheet from the saved good rows. Run the same validation on the exact bytes that will be uploaded. Inspect the face at full size **and** at 192 × 208 pixels.

Install the [avatar-creator skill](skills/avatar-creator/SKILL.md), attach a clear photo, and ask it to guide you. The [step-by-step workflow](docs/WORKFLOW.md) records the production sequence. The [quality record](docs/QA.md) includes a separate yoga workflow test and its remaining visual issues. Original photographs and working files stay outside this repository. Only the generated images selected for this visual guide are included.

## The next iteration

The process can produce a valid animated avatar from a new photo. The next improvement is to save independent blind-direction verdicts for every character and keep a native-size face comparison beside each final preview. Those records make the visual QA as repeatable as the file checks.
