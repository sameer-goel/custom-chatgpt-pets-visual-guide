# From one photograph to a character that moves

*A visual guide to creating a custom ChatGPT Pet, with four characters from one person's life.*

**Draft status** — The yoga test passes the required sprite-sheet checks. Its facial likeness and a faint color fringe still need improvement. This post shares generated avatars and preview sheets. Original photographs remain private.

One portrait can suggest a character. A moving companion needs much more. It must still look like the same person while it blinks, runs, greets, pauses, reacts, and looks around. We built a repeatable workflow to make those decisions visible and to check the result before adding it to Pets.

## A glimpse of the characters

| Reggae | Explorer | Commander | Yoga test |
| --- | --- | --- | --- |
| ![Sami Reggae in a striped cap, sunglasses and long locks](public-assets/reggae/Sami-Reggae-HD.png) | ![Sami Explorer in a brown hat and travel clothes](public-assets/explorer/Sami-Explorer.png) | ![Sami Commander wearing a fringed coat over gold armor](public-assets/commander/portrait.png) | ![Sami Yoga in a yellow kurta and cream stole](public-assets/yoga/portrait.png) |
| [Blink preview](public-assets/reggae/Idle.gif) | [Motion preview](public-assets/explorer/Sami-Explorer.gif) | [Idle preview](public-assets/commander/idle.gif) | [Yoga idle preview](public-assets/yoga/idle.gif) |

These are different looks drawn from personal photos. The face is the anchor. Eyes should stay their natural size, brows retain their shape, and skin and beard texture should remain visible. At pet size, those details are easy to lose, so the small animation frames need their own review.

<details>
<summary>Open the animation and gaze sheets for every character</summary>

| Character | Actions and poses | Gaze directions |
| --- | --- | --- |
| Reggae | ![Reggae action sheet](public-assets/reggae/contact.png) | ![Reggae gaze sheet](public-assets/reggae/look.png) |
| Explorer | ![Explorer action sheet](public-assets/explorer/contact.png) | ![Explorer gaze sheet](public-assets/explorer/look.png) |
| Commander | ![Commander action sheet](public-assets/commander/contact.png) | ![Commander gaze sheet](public-assets/commander/look.png) |
| Yoga test | ![Yoga action sheet](public-assets/yoga/contact.png) | ![Yoga gaze sheet](public-assets/yoga/look.png) |

</details>

## The workflow at a glance

**Photograph → identity brief → full-size character → nine action strips → four gaze anchors → sixteen gaze poses → validated sprite sheet → motion preview → Pets collection**

The image-generation steps are creative and can vary between runs. The layout, frame extraction, validation, and reports are repeatable. We save every approved strip so that a later mistake only requires fixing the affected row.

### 1. Find the character in the photograph

Start with the visible details that make the person recognizable. Record the eye shape, brow asymmetry, hairline, beard, smile, skin texture, clothing layers, and accessories. Choose one outfit and a small set of gestures. Generate a full-size portrait, then look at it beside the source photo and at the size of one pet frame.

![Full-size yoga portrait with yellow kurta and cream stole](public-assets/yoga/portrait.png)

The yoga photograph gave us a yellow kurta, cream stole, red brooch, swept hair, beard, and joined palms. The first generated portrait carried those cues into a full-body character. The face still needs a closer match at animation size. That finding belongs in the record before the character is presented as finished.

### 2. Make actions that read in a small frame

The Pets v2 layout has nine action rows. Each row is generated as a separate strip, then extracted and inspected. This keeps changes local when a gesture fails.

![Contact sheet showing the yoga character's nine actions and gaze rows](public-assets/yoga/contact.png)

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

The yoga test caught an unrequested laptop in the active-work row. We regenerated that strip and inspected it again. The character can express concentration with hands, head, and eyes without adding a prop that changes its identity.

![Yoga jump preview showing lift and landing](public-assets/yoga/jump.gif)

### 3. Let the character look around

Make four clear reference poses first, looking up, right, down, and left from the viewer's perspective. Build the intermediate poses as one clockwise loop. The head and gaze lead while clothing and feet remain registered to the same position.

![Labeled sheet of sixteen yoga gaze directions](public-assets/yoga/look.png)

The sheet makes the order inspectable. A blind review asks other viewers to classify directions without seeing the intended labels. In the yoga test, three reviewers covered fourteen pairs. One almost-down pose needed a closer horizontal-axis review. The main directions were confirmed.

### 4. Check the actual moving pet

The finished sprite sheet is 1,536 × 2,288 pixels. It has eleven rows, eight columns, 73 populated frames, and fifteen transparent unused cells. Each frame is only 192 × 208 pixels. We run the bundled atlas and quality checks, inspect action GIFs, and ask Pets to validate the exact file that would be uploaded.

![Full yoga sprite sheet with all 73 frames](public-assets/yoga/spritesheet.png)

The yoga sheet passed the bundled checks and Pets validation. That proves the file is compatible with the required layout. It does not prove perfect facial likeness. At native size the face looks softer than the photograph, and a slight pink fringe remains near the cream stole. We recorded those findings and left this yoga version out of Pets.

## What makes the process repeatable

Keep an identity brief, the original references, the approved base portrait, each generated strip, its prompt, and the inspection report. Record the source and final file hashes. When a strip fails, repair it and rebuild the sheet from the saved good rows. Run the same validation on the exact bytes that will be uploaded. Inspect the face at full size **and** at 192 × 208 pixels.

The [step-by-step workflow](docs/WORKFLOW.md) contains the production sequence. The [quality record](docs/QA.md) lists the evidence, the yoga test result, and the remaining work. Original photographs and working files stay outside this repository. Only the generated images selected for this visual guide are included.

## The next iteration

The process can produce a valid animated pet from a new photo. The next visual pass should give the face more room within each frame and clean the last colored edge near the stole. Then we can repeat the native-size likeness review and update this draft with the final result.
