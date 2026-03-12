---
name: nanobanana-image-gen
description: "NanoBanana Image Generator — generate and edit images via KIE.ai NanoBanana 2 API (Gemini 3.1 Flash Image). Use when user wants to create, generate, or edit images — banners, mockups, product shots, social media graphics, illustrations, photo editing. Triggers: 'generate image', 'create banner', 'make graphic', 'edit photo', 'product shot', 'mockup', 'wygeneruj obraz', 'zrob grafike', 'stworz banner', 'edytuj zdjecie', 'vygeneruj obrazok', 'vytvor grafiku', 'NanoBanana', 'Nano Banana'."
---

# KIE Media Generator — NanoBanana 2

Generate and edit images via KIE.ai API using **NanoBanana 2** (Gemini 3.1 Flash Image).
One unified model for text-to-image AND image editing. Max 20,000 char prompt. Up to 14 reference images.

## Setup

Read the API key — check project `.env` first, then global `~/.env`, then env var:
```bash
KIE_API_KEY=$(grep KIE_API_KEY .env 2>/dev/null | cut -d'=' -f2 | tr -d '"' | tr -d "'" || true)
[ -z "$KIE_API_KEY" ] && KIE_API_KEY=$(grep KIE_API_KEY ~/.env 2>/dev/null | cut -d'=' -f2 | tr -d '"' | tr -d "'" || true)
[ -z "$KIE_API_KEY" ] && KIE_API_KEY="${KIE_API_KEY:-}"
```
If still empty, use AskUserQuestion to request it. NEVER hardcode or guess.

## Workflow

### Step 1: Gather context

Before generating ANYTHING, understand the request:
- Read CLAUDE.md / branding docs if the project has them (brand colors, logo, fonts, style)
- Review the conversation history for relevant context
- Identify: WHAT the user wants, WHERE it will be used (web, social, print), WHAT STYLE

### Step 2: Assess confidence

Rate your understanding of the request 0-100%:
- **80-100%:** Proceed directly to prompt building
- **Below 80%:** Use AskUserQuestion to clarify. Ask about:
  - Desired style (photorealistic, illustration, flat design, 3D render?)
  - Aspect ratio / format (square, landscape 16:9, portrait 9:16?)
  - Purpose (web banner, Instagram post, product photo, mockup?)
  - Colors / mood / branding constraints
  - Text to include (if any)
  - Reference images to use (if editing or consistency needed)

Only ask what's genuinely unclear — don't interrogate for obvious requests.

### Step 3: Choose generation mode & reference strategy

Read `references/api-reference.md` for exact parameter format.

| Mode | When | image_input |
|------|------|-------------|
| **Text-to-image** | No reference images | omit |
| **Single reference** | Edit existing image or use as style/object reference | 1 URL |
| **Multi-reference** | Combine objects/characters from multiple sources | 2-14 URLs |
| **Iterative edit** | Refine a previously generated image | previous result URL |

**Reference image strategy (critical):**
- **Brand logos/icons → ALWAYS upload** the actual asset file. Text descriptions produce the model's reinterpretation, never the real logo.
- **Upload the MINIMUM needed.** If you need only the logo — upload the flat logo graphic, NOT a fully branded product photo. Full product refs cause the model to replicate branding on every visible surface, overriding text instructions.
- **Label every reference** in the prompt: "Image 1 is the logo — reproduce EXACTLY. Image 2 is the environment style to match."
- **When refs and text conflict, images win.** The model treats visual evidence as stronger than text. Plan refs accordingly.
- See `references/prompting-guide.md` → "Reference Image Strategy" for details.

### Step 4: Build the prompt

Read `references/prompting-guide.md` BEFORE writing the prompt.

Key rules:
- **Narrative descriptions > keyword lists** — write sentences, not tags
- **First words have the HIGHEST weight** — lead with what matters most
- **One intent per generation** — don't combine multiple goals
- **Positive framing** — "bright sunny day" not "not dark"
- **Photography language** for realism — mention lens, camera, lighting, depth of field
- **Exact text in quotes** — for text rendering: `bold sans-serif white text reading "HELLO"`
- **For editing:** describe the CHANGE, not the whole scene

**Physical & logical grounding (critical for complex scenes):**

Before describing how the scene LOOKS, describe how it WORKS in reality:
1. **Spatial math** — calculate exact dimensions. "2 × 60cm = 120cm pallet length, so exactly 2 boxes fit. Not 3, not 1 — exactly 2."
2. **Orientation** — which face of each object points where. "The 60cm side runs left-right. The 40cm side faces the camera."
3. **Process causality** — describe the real-world sequence that created the scene. "Box filled → flaps closed → clear tape on seam → VOID seal ON TOP bridging the seam."
4. **Blank surfaces** — the model fills empty space. Explicitly describe blank areas with positive attributes: "plain brown kraft with visible corrugated texture, nothing printed."
5. **Materials** — name real materials: "natural pine wood", "kraft corrugated cardboard", "transparent polypropylene tape."

See `references/prompting-guide.md` → "Physical & Logical Grounding" for the full checklist.

Match prompt to the appropriate template from the prompting guide:
1. Photorealistic scenes — use photography/camera terminology
2. Stylized illustrations — specify art style explicitly
3. Text in images — exact text in quotes + font style description
4. Product mockups — studio setup, materials, lighting
5. Minimalist — negative space, clean backgrounds
6. Sequential art — panel layout, reading order

### Step 5: Choose parameters

| Parameter | Default | Options |
|-----------|---------|---------|
| `aspect_ratio` | `1:1` | 1:1, 1:4, 1:8, 2:3, 3:2, 3:4, 4:1, 4:3, 4:5, 5:4, 8:1, 9:16, 16:9, 21:9, auto |
| `resolution` | `1K` | 512px, 1K, 2K, 4K (UPPERCASE K required!) |
| `output_format` | `jpg` | jpg, png |
| `google_search` | `false` | true — for real-time info (weather, sports, news) |
| `thinking_level` | `minimal` | minimal, High (capital H! better quality, slower) |

Common presets:
- **Social square:** 1:1, 1K
- **Web banner:** 16:9, 2K
- **Instagram story:** 9:16, 1K
- **Product shot:** 4:3 or 1:1, 2K
- **Print quality:** any ratio, 4K

### Step 6: Execute API request

**Create task:**
```bash
curl -s -X POST "https://api.kie.ai/api/v1/jobs/createTask" \
  -H "Authorization: Bearer $KIE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "nano-banana-2",
    "input": {
      "prompt": "YOUR_PROMPT_HERE",
      "aspect_ratio": "16:9",
      "resolution": "1K",
      "output_format": "jpg"
    }
  }'
```

With reference images (editing/consistency):
```bash
curl -s -X POST "https://api.kie.ai/api/v1/jobs/createTask" \
  -H "Authorization: Bearer $KIE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "nano-banana-2",
    "input": {
      "prompt": "YOUR_EDIT_INSTRUCTION",
      "image_input": ["https://uploaded-image-url.jpg"],
      "aspect_ratio": "1:1",
      "resolution": "2K"
    }
  }'
```

**Parse response** — extract `taskId` from `data.taskId`.

**Poll for result:**
```bash
curl -s -X GET "https://api.kie.ai/api/v1/jobs/recordInfo?taskId=TASK_ID" \
  -H "Authorization: Bearer $KIE_API_KEY"
```
- Poll every 5 seconds, max 15 minutes (180 attempts)
- Success: `data.state == "success"` → parse `data.resultJson` (JSON string) → `resultUrls` array
- Failure: `data.state == "fail"` → read `data.failMsg`
- Pending: `data.state == "pending"` or `"running"` → keep polling

**Download result** (get temporary download URL, valid 20 min):
```bash
curl -s -X POST "https://api.kie.ai/api/v1/common/download-url" \
  -H "Authorization: Bearer $KIE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"url": "RESULT_URL_FROM_POLLING"}'
```

**Save to disk:**
```bash
curl -s -o output_image.jpg "DOWNLOAD_URL"
```

### Step 7: Evaluate and iterate

After downloading:
1. **Visually analyze** — use the Read tool on the downloaded image file
2. **Critical verification** — be SKEPTICAL, not generous. Check:
   - **Count objects** — literally count them. Don't assume the grid is correct.
   - **Check proportions** — are dimensions realistic? Do boxes look like the specified aspect ratio?
   - **Verify orientation** — is branding where it should be? Are blank surfaces actually blank?
   - **Check placement logic** — are stickers/labels where they'd physically go in reality?
   - **Verify text accuracy** — exact spelling, diacritics, no hallucinated characters?
   - **Reference fidelity** — does the logo match the uploaded reference, or did the model reinterpret it?
3. **Report honestly** — list what's right AND what's wrong. Never mark something as correct without verifying.
4. **If good:** present to user with the file path
5. **If not good:** either:
   - Auto-edit: upload the result and send a corrective prompt (describe ONLY the change)
   - Inform user specifically what didn't work and suggest targeted adjustments
   - Consider if the issue is a known model limitation (see prompting-guide.md → "Model Behavior Patterns")

For iterative editing, upload the previous result first:
```bash
# Upload the generated image
curl -s -X POST "https://kieai.redpandaai.co/api/file-stream-upload" \
  -H "Authorization: Bearer $KIE_API_KEY" \
  -F "file=@output_image.jpg" \
  -F "uploadPath=images"
```
Then use the returned `downloadUrl` in `image_input` for the next generation.

## Upload local files

To use local images as references:
```bash
UPLOAD_RESPONSE=$(curl -s -X POST "https://kieai.redpandaai.co/api/file-stream-upload" \
  -H "Authorization: Bearer $KIE_API_KEY" \
  -F "file=@/path/to/local/image.jpg" \
  -F "uploadPath=images")
FILE_URL=$(echo "$UPLOAD_RESPONSE" | python3 -c "import sys,json; print(json.load(sys.stdin)['data']['downloadUrl'])")
```
Then use `$FILE_URL` in `image_input` array.

**Note:** The upload response field is `downloadUrl` (not `fileUrl`).

Upload limits: max 30MB per file. Uploaded files expire after 3 days.

## Check credits

Before generating, optionally check remaining credits:
```bash
curl -s -X GET "https://api.kie.ai/api/v1/chat/credit" \
  -H "Authorization: Bearer $KIE_API_KEY"
```

## Budget control

- **Default limit:** Max 10 generations per session without asking
- Track generation count internally
- After 10 generations: use AskUserQuestion to ask if user wants to continue
- If user specified a limit upfront, respect it
- Each generation = 1 count (polling doesn't count)

## Critical rules

### Prompt quality
1. **NEVER skip prompt optimization** — always read prompting-guide.md and apply techniques
2. **ALWAYS use narrative prompts** — never keyword soup
3. **First words = highest weight** — put the most important element first in the prompt
4. **For edits: describe the change**, not the entire scene
5. **Ground complex scenes in physical reality** — describe how things WORK, not just how they LOOK. Calculate dimensions, explain orientation, describe the real-world process that created the arrangement.
6. **Logos and brand marks = ALWAYS upload reference images** — text descriptions produce reinterpretations, never the actual logo. Upload the flat graphic, not a product photo with the logo on it.

### Reference images
7. **When ref images and text conflict, images win** — the model treats visual evidence as stronger. Plan refs carefully. Upload the minimum needed.
8. **Label every reference image** in the prompt — "Image 1 is X, use it for Y." Without labels the model guesses.

### Verification
9. **Be skeptical when evaluating results** — count objects, check proportions, verify blank surfaces are blank, read text for errors. Never give a pass without checking.
10. **Report honestly** — list both successes and failures. Known model limitations are not bugs to hide.

### API
11. **NEVER use old model IDs** — only `nano-banana-2`. NOT `google/nano-banana`, NOT `google/nano-banana-edit`, NOT `google/nano-banana-pro`
12. **Resolution K must be UPPERCASE** — `1K`, `2K`, `4K` (lowercase rejected)
13. **Thinking level "High" has capital H** — `"High"` not `"high"`
14. **Upload response uses `downloadUrl`** — not `fileUrl`
15. **ALWAYS download and visually verify** results — don't just return URLs
16. **ALWAYS save files** to project directory (or user-specified path)
17. **NEVER exceed budget** without permission
