# NanoBanana 2 Prompting Guide

Based on the official Google Gemini 3.1 Flash Image documentation (4889 lines analyzed).

---

## Golden Rules

1. **Narrative descriptions > keyword lists** — The model understands language deeply. Write descriptive sentences, not tag soup.
2. **First words have the HIGHEST weight** — Lead with the most important element.
3. **One intent per generation** — Don't combine "make X AND change Y AND add Z". Split into separate calls.
4. **Positive framing** — "bright sunny day" instead of "not dark". Describe what you WANT, not what you don't.
5. **Be hyper-specific** — "ornate elven plate armor, etched with silver leaf patterns" beats "fantasy armor".
6. **Provide context and intent** — "a logo for a high-end minimalist skincare brand" beats "a logo".
7. **Ground in physical reality** — Don't describe how things LOOK. Describe how they EXIST and WHY. See [Physical & Logical Grounding](#physical--logical-grounding).
8. **Brand elements = reference images** — Never describe logos, icons, or brand marks textually. Upload the actual asset. Text descriptions will always produce a model's reinterpretation, not the real thing.

---

## Prompt Structure

Build prompts using this framework (adapt order based on what matters most):

```
[Subject] + [Action/State] + [Environment] + [Composition] + [Style] + [Lighting] + [Mood] + [Technical]
```

Not all elements needed every time — use what's relevant.

---

## Physical & Logical Grounding

**This is the most common failure mode in complex prompts.** Without physical grounding, the model produces images that look plausible at first glance but fall apart under scrutiny — wrong object counts, illogical placement, inconsistent orientation.

### The Problem

When you describe only the VISUAL outcome ("boxes stacked on a pallet with orange seals"), the model fills in all physical details by itself — often incorrectly. It optimizes for visual appeal, not physical correctness.

### The Solution: Think Like an Engineer, Not a Photographer

Before writing any prompt for a scene with physical objects, answer these questions:

**1. Spatial math — do the numbers add up?**
Calculate exact dimensions and explain the math to the model. Don't say "boxes stacked on a pallet" — say:
```
The pallet is 120×80 cm. Each box is 60×40 cm. Along the 120 cm length: exactly
2 boxes fit (2 × 60 = 120). Along the 80 cm width: exactly 2 boxes fit (2 × 40 = 80).
That means EXACTLY 4 boxes per layer. Not 3, not 6 — exactly 4.
```

**2. Orientation — which face is visible?**
Objects have specific sides. Define which side faces the camera and what's on each side:
```
All boxes oriented identically: 60 cm side runs left-right, 40 cm side faces camera.
The LEFT 60 cm face has a printed logo. The RIGHT 60 cm face is blank. Both 40 cm
faces (front and back) are completely blank — just plain brown cardboard.
```

**3. Process — how did it get this way?**
Describe the real-world sequence that produced the scene. This gives the model causal logic:
```
BOX CLOSURE SEQUENCE:
Step 1: Customer fills box with items.
Step 2: Top flaps folded shut.
Step 3: Clear transparent packing tape seals the center seam on top.
Step 4: One orange VOID seal sticker placed ON TOP, bridging the seam perpendicular
        to the tape — so opening the box would tear the sticker.
```
This is far more effective than "a box with an orange sticker near the top" because the model understands WHY the sticker is where it is.

**4. What is NOT there — enforce blank spaces**
The model fills empty spaces with content. If a surface should be blank, state it explicitly and repeatedly:
```
Both 40 cm short sides are COMPLETELY BLANK — no logo, no text, no markings.
Just plain brown corrugated cardboard with visible flute texture. Nothing printed.
```
Even with reinforcement, the model may still add content to blank areas. This is a known limitation — see [Model Behavior Patterns](#model-behavior-patterns).

### Grounding Checklist

Before sending any prompt with physical objects:
- [ ] Did I calculate exact dimensions and counts with arithmetic?
- [ ] Did I specify orientation of every object (which face points where)?
- [ ] Did I describe the real-world process that created this arrangement?
- [ ] Did I explicitly define what is NOT on each surface?
- [ ] Did I state materials and their visual properties (kraft cardboard, pine wood, transparent tape)?
- [ ] Would a warehouse worker or factory engineer say "yes, that's how it actually works"?

---

## Reference Image Strategy

Reference images are powerful but have complex interactions with text prompts.

### The Hierarchy Rule

**When reference images and text instructions conflict, images win.** The model treats visual information as stronger evidence than textual description. This has critical implications:

| Scenario | What happens |
|----------|-------------|
| Ref shows branded box on all sides + text says "front face is blank" | Model puts branding on all sides (image wins) |
| Ref shows blue logo + text says "print in black only" | Model may use blue (image wins) |
| Ref shows product in studio + text describes warehouse | Model usually follows text for environment (no conflict) |
| No ref image + text describes logo in detail | Model invents its own interpretation (always wrong for real brands) |

### When to Use Reference Images

| Use case | Upload | Why |
|----------|--------|-----|
| **Brand logos/icons** | ALWAYS | Text descriptions → model's reinterpretation, never accurate |
| **Specific products** | ALWAYS when available | Ensures correct shape, color, proportions |
| **Environment/mood** | OPTIONAL | Text usually sufficient, but ref helps match specific aesthetic |
| **Style/art direction** | RECOMMENDED | "Make it look like this" is clearer than describing a style |
| **Character faces** | ALWAYS for consistency | Only way to maintain identity across generations |

### Reference Image Conflicts — How to Avoid

If your reference shows the object from one angle but you need a different arrangement:

**Bad:** Upload a photo of a fully branded box → ask for blank sides. The model sees branding and reproduces it everywhere.

**Good:** Upload ONLY the logo/icon as a flat graphic → describe where to place it in text. The model treats it as a design element to position, not a box to copy.

**Rule of thumb:** Upload the MINIMUM visual information needed. If you only need the logo — upload just the logo, not a fully staged product photo.

### Labeling Reference Images

Always tell the model what each reference image IS and HOW to use it:
```
REFERENCE IMAGES:
- Image 1 is the company logo. Reproduce it EXACTLY as shown, in black monochrome print.
- Image 2 shows the warehouse environment — match this style and lighting.
- Image 3 is the product box design — match the proportions but orient as described below.
```

Without labels, the model guesses the purpose of each image and may combine them unpredictably.

---

## Model Behavior Patterns

Observed patterns from testing. These are consistent tendencies — not bugs to fix, but constraints to design around.

### Counts and Dimensions
The model **frequently ignores exact counts** when they conflict with visual composition. If you say "exactly 4 boxes per layer" but the frame composition suggests 6 would look better, the model often chooses 6. Mitigation:
- Show the arithmetic explicitly ("2 × 60 cm = 120 cm, so exactly 2 fit")
- Repeat the count in multiple places in the prompt
- Accept that exact counts may require multiple attempts

### Horror Vacui (Fear of Empty Space)
The model **fills blank surfaces** with content. If surrounding objects have logos/text, blank objects nearby will often get logos too. Mitigation:
- Describe blank surfaces with POSITIVE attributes ("plain brown kraft with visible corrugated texture") instead of negative ("no logo")
- Minimize branded reference images when blank surfaces are important
- Consider generating blank objects first, then adding branding via edit mode

### Spatial Reasoning
The model is **weak at distinguishing top/front/side surfaces** from text alone. "Place sticker on top of the box" may result in sticker on the front face if that face is more visible to the camera. Mitigation:
- Use camera angle to make the target surface most visible
- Describe placement relative to the camera: "visible only when looking down from above"
- Describe what the camera CANNOT see to reinforce what's hidden

### Reference Image Dominance
Reference images **set style expectations globally**. One branded box in references → branding appears on all boxes in output, even those specified as blank. Mitigation:
- Upload logos/icons as flat graphics, not as photos of branded products
- Separate "what it looks like" (reference) from "where it goes" (text prompt)

---

## 6 Generation Templates

### 1. Photorealistic Scenes

Use photography terminology: camera, lens, lighting setup, depth of field.

**Template:**
```
A photorealistic [shot type] of [subject], [action or expression], set in
[environment]. The scene is illuminated by [lighting description], creating
a [mood] atmosphere. Captured with a [camera/lens details], emphasizing
[key textures and details]. [Aspect ratio format].
```

**Example:**
```
A photorealistic close-up portrait of an elderly Japanese ceramicist with
deep, sun-etched wrinkles and a warm, knowing smile. He is carefully
inspecting a freshly glazed tea bowl. The setting is his rustic, sun-drenched
workshop. The scene is illuminated by soft, golden hour light streaming
through a window. Captured with an 85mm portrait lens, resulting in soft
bokeh. The overall mood is serene and masterful.
```

**Photography terms to use:**
- Shot types: close-up, medium shot, wide shot, aerial, macro, overhead flat lay
- Lenses: 24mm wide-angle, 50mm standard, 85mm portrait, 200mm telephoto, macro lens
- Lighting: golden hour, soft diffused, harsh directional, rim lighting, three-point softbox, natural window light
- Depth: shallow depth of field, bokeh, tilt-shift, deep focus

### 2. Stylized Illustrations & Stickers

Explicitly specify the art style, line quality, and color approach.

**Template:**
```
A [style] sticker/illustration of a [subject], featuring [key characteristics]
and a [color palette]. The design should have [line style] and [shading style].
The background must be [background description].
```

**Example:**
```
A kawaii-style sticker of a happy red panda wearing a tiny bamboo hat.
It's munching on a green bamboo leaf. The design features bold, clean
outlines, simple cel-shading, and a vibrant color palette. The background
must be white.
```

**Style keywords:** kawaii, vector flat, watercolor, ink wash, comic book, art nouveau, art deco, pixel art, isometric, low-poly, paper cut-out, linocut

### 3. Accurate Text in Images

Gemini excels at text rendering. Provide exact text in quotes and describe the font style.

**Template:**
```
Create a [image type] for [brand/concept] with the text "[exact text]"
in a [font style description]. The design should be [style], with a
[color scheme].
```

**Example:**
```
Create a modern, minimalist logo for a coffee shop called 'The Daily Grind'.
The text should be in a clean, bold, sans-serif font. The color scheme is
black and white. Put the logo in a circle. Use a coffee bean in a clever way.
```

**Tips:**
- Always put the exact text in quotes
- Describe the font style narratively ("clean bold sans-serif" not "Helvetica")
- For multi-line text, describe the hierarchy ("large heading reading 'SALE' above smaller text reading '50% OFF'")
- When generating text for an image, generate the text content first, then ask for the image

### 4. Product Mockups & Commercial Photography

Studio setup language for clean, professional shots.

**Template:**
```
A high-resolution, studio-lit product photograph of a [product] on a
[surface/background]. The lighting is a [setup] to [purpose]. The camera
angle is a [angle] to showcase [feature]. Ultra-realistic, with sharp
focus on [detail]. [Format].
```

**Example:**
```
A high-resolution, studio-lit product photograph of a minimalist ceramic
coffee mug in matte black, presented on a polished concrete surface. The
lighting is a three-point softbox setup designed to create soft, diffused
highlights and eliminate harsh shadows. The camera angle is a slightly
elevated 45-degree shot to showcase its clean lines. Ultra-realistic,
with sharp focus on the steam rising from the coffee.
```

### 5. Minimalist & Negative Space

Clean designs ideal for text overlay, presentations, marketing backgrounds.

**Template:**
```
A minimalist composition featuring a single [subject] positioned in the
[position] of the frame. The background is a vast, empty [color] canvas,
creating significant negative space. Soft, subtle lighting. [Format].
```

**Example:**
```
A minimalist composition featuring a single, delicate red maple leaf
positioned in the bottom-right of the frame. The background is a vast,
empty off-white canvas, creating significant negative space for text.
Soft, diffused lighting from the top left. Square image.
```

### 6. Sequential Art (Comic Panels)

For comics, storyboards, and visual narratives.

**Template:**
```
Make a [N] panel comic in a [style]. Put the character in a [scene type].
```

**Example:**
```
Make a 3 panel comic in a gritty, noir art style with high-contrast
black and white inks. Put the character in a humorous scene.
```

---

## 6 Editing Templates

When editing, describe the CHANGE — not the entire image.

### 1. Adding/Removing Elements

```
Using the provided image of [subject], please [add/remove/modify]
[element]. Ensure the change [integration description].
```

Example: "Using the provided image of my cat, please add a small knitted
wizard hat on its head. Make it look comfortable and match the soft lighting."

### 2. Inpainting (Semantic Masking)

```
Using the provided image, change only the [specific element] to [new
description]. Keep everything else exactly the same.
```

Example: "Change only the blue sofa to a vintage brown leather chesterfield.
Keep the rest of the room unchanged."

### 3. Style Transfer

```
Transform the provided photograph of [subject] into the artistic style
of [style/artist]. Preserve the original composition but render with
[stylistic elements].
```

Example: "Transform this city street photo into Van Gogh's Starry Night style.
Keep the composition but use swirling brushstrokes and deep blues with bright yellows."

### 4. Combining Multiple Images

```
Create a new image by combining elements from the provided images.
Take the [element from image 1] and [action] with [element from image 2].
The final image should be [description].
```

Example: "Take the blue dress from the first image and let the woman from
the second image wear it. Generate a realistic full-body fashion photo."

### 5. High-Fidelity Detail Preservation

```
Using the provided images, place [element from image 2] onto [element
from image 1]. Ensure [critical features] remain completely unchanged.
```

Example: "Add the logo from the second image onto her black t-shirt.
The woman's face must remain completely unchanged. The logo should look
naturally printed on the fabric."

### 6. Bring to Life (Sketch to Finished)

```
Turn this rough [medium] sketch of a [subject] into a [finished style].
Keep the [specific features] but add [new details].
```

Example: "Turn this pencil sketch of a futuristic car into a polished
showroom photo. Keep the sleek lines but add metallic blue paint and
neon rim lighting."

### 7. Character Consistency (360 View)

```
A studio portrait of [this person/character] against [background],
[pose/angle description].
```

Use up to 4 character reference images for consistency across generations.

---

## Reference Images

| Type | Max count | Purpose |
|------|-----------|---------|
| Object references | 10 | Preserve appearance of objects (products, logos, items) |
| Character references | 4 | Maintain face/body consistency across scenes |

Total combined: up to 14 images per request.

---

## Thinking Level

| Level | When to use |
|-------|-------------|
| `minimal` (default) | Simple generations, fast iteration, drafts |
| `High` (capital H!) | Complex prompts, text-heavy images, detailed compositions, final production |

The model generates up to 2 interim "thought images" before the final output.
Thinking tokens are billed regardless of the `includeThoughts` setting.

---

## Google Search Grounding

Set `google_search: true` when the prompt needs:
- Current/real-time information (weather, news, sports scores)
- Accurate depiction of real brands, products, or locations
- Recent events or data-driven visualizations

Example: "Make a stylish graphic of last night's Arsenal game in the Champions League"

### Image Search Grounding (exclusive to 3.1 Flash)

Web images as visual context — the model searches for reference images automatically.
Example: "Use image search to find accurate images of a resplendent quetzal bird.
Create a beautiful wallpaper of this bird."

---

## Thought Signatures

In multi-turn editing, responses include `thought_signature` fields.
These encrypted signatures preserve reasoning context between turns.
**Always pass them back** when sending conversation history for the next edit.
If using the chat/multi-turn pattern, signatures are handled automatically.

---

## Common Mistakes to Avoid

| Mistake | Fix |
|---------|-----|
| Keyword soup: "cat, cute, fluffy, 4K, HDR" | Narrative: "A fluffy orange cat sitting on a windowsill, bathed in warm afternoon light" |
| Conflicting instructions: "dark moody AND bright cheerful" | Pick one mood, be consistent |
| Over-specification: describing every pixel | Focus on 3-5 key elements, let the model fill the rest |
| Negative prompting: "no cars, no people" | Positive: "an empty, deserted street with no signs of traffic" |
| Lowercase resolution: "2k" | Uppercase: "2K" |
| Generic edit prompt: "make it better" | Specific: "increase the contrast, make the sky more vibrant blue" |
| Repeating the whole scene in edit | Describe ONLY the change: "add a red scarf to the person" |
| Describing logos/icons in text only | ALWAYS upload the actual logo as a reference image — text will produce a reinterpretation |
| Describing appearance without physics | Describe the real-world process, materials, and spatial math — not just how things look |
| Saying "exactly N objects" once | Repeat the count, show the math (2×2=4), and state "not 3, not 6 — exactly 4" |
| Saying "this surface is blank" once | Repeat blankness, describe what IS there (texture, material), and add "nothing printed" |
| Uploading fully branded product as ref | Upload ONLY the logo/icon as flat graphic — full product refs make the model brand everything |
| Assuming top/front/side from text alone | Model confuses surfaces. Describe placement relative to camera and viewer angle |
| Trusting the first result without counting | Always count objects, check proportions, verify orientation. Be skeptical, not generous |

---

## Limitations

- **Refuses:** public figures (identifiable real people), NSFW, violence, children in unsafe contexts
- **SynthID watermark** on ALL generated images (invisible digital watermark)
- **Best languages:** EN, DE, FR, ES, IT, PT, JA, KO, ZH, RU, AR, HI, ID, VI, UA
- No audio or video input
- May not always match exact requested number of output images
- Text generation works best when you generate the text content first, then ask for the image with that text
