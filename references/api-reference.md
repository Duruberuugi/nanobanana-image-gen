# KIE API Reference — NanoBanana 2

## Authentication

All requests require Bearer token:
```
Authorization: Bearer <KIE_API_KEY>
```

## Base URLs

| Service | URL |
|---------|-----|
| API (tasks, polling, credits) | `https://api.kie.ai` |
| File upload | `https://kieai.redpandaai.co` |

---

## NanoBanana 2 — Create Task

**Endpoint:** `POST https://api.kie.ai/api/v1/jobs/createTask`

**Model ID:** `nano-banana-2`

### Request body

```json
{
  "model": "nano-banana-2",
  "input": {
    "prompt": "string (required, max 20000 chars)",
    "image_input": ["url1", "url2"],
    "aspect_ratio": "1:1",
    "resolution": "1K",
    "output_format": "jpg",
    "google_search": false,
    "thinking_level": "minimal"
  }
}
```

### Parameters

| Parameter | Type | Required | Default | Values |
|-----------|------|----------|---------|--------|
| `prompt` | string | YES | — | Max 20,000 characters |
| `image_input` | string[] | no | — | Array of image URLs (max 14: 10 object + 4 character) |
| `aspect_ratio` | string | no | `1:1` | `1:1`, `1:4`, `1:8`, `2:3`, `3:2`, `3:4`, `4:1`, `4:3`, `4:5`, `5:4`, `8:1`, `9:16`, `16:9`, `21:9`, `auto` |
| `resolution` | string | no | `1K` | `512px`, `1K`, `2K`, `4K` — **UPPERCASE K required** |
| `output_format` | string | no | `jpg` | `jpg`, `png` |
| `google_search` | boolean | no | `false` | `true` for real-time info grounding |
| `thinking_level` | string | no | `minimal` | `minimal`, `High` — **capital H** |

### Response

```json
{
  "code": 0,
  "msg": "success",
  "data": {
    "taskId": "abc123..."
  }
}
```

---

## Polling — Check Task Status

**Endpoint:** `GET https://api.kie.ai/api/v1/jobs/recordInfo?taskId=<TASK_ID>`

### Response

```json
{
  "code": 0,
  "data": {
    "taskId": "abc123",
    "state": "success",
    "resultJson": "{\"resultUrls\":[\"https://...\"]}",
    "failMsg": null
  }
}
```

### States

| State | Meaning | Action |
|-------|---------|--------|
| `pending` | Queued | Keep polling |
| `running` | Processing | Keep polling |
| `success` | Done | Parse `resultJson` |
| `fail` | Error | Read `failMsg` |

### Parsing resultJson

`resultJson` is a **JSON string** (not object). Parse it:
```bash
echo "$RESULT_JSON" | python3 -c "import sys,json; urls=json.loads(json.load(sys.stdin) if isinstance(json.load(sys.stdin),str) else ''); print(urls)"
```

Or more robustly:
```bash
# If resultJson is already a string field:
URLS=$(echo "$RESPONSE" | python3 -c "
import sys, json
data = json.load(sys.stdin)
rj = data['data']['resultJson']
parsed = json.loads(rj) if isinstance(rj, str) else rj
for url in parsed.get('resultUrls', []):
    print(url)
")
```

---

## File Upload

### Stream upload (for local files)

**Endpoint:** `POST https://kieai.redpandaai.co/api/file-stream-upload`

```bash
curl -s -X POST "https://kieai.redpandaai.co/api/file-stream-upload" \
  -H "Authorization: Bearer $KIE_API_KEY" \
  -F "file=@/path/to/image.jpg" \
  -F "uploadPath=images"
```

**Response:**
```json
{
  "success": true,
  "code": 200,
  "msg": "File uploaded successfully",
  "data": {
    "success": true,
    "fileName": "1773059111470-cabw04sd6oq.png",
    "filePath": "kieai/189865/images/1773059111470-cabw04sd6oq.png",
    "downloadUrl": "https://tempfile.redpandaai.co/kieai/189865/images/...",
    "fileSize": 10669,
    "mimeType": "image/png"
  }
}
```

**IMPORTANT:** The field is `downloadUrl` (NOT `fileUrl`). Parse it:
```bash
FILE_URL=$(echo "$RESPONSE" | python3 -c "import sys,json; print(json.load(sys.stdin)['data']['downloadUrl'])")
```

### Limits
- Max file size: 30MB
- Uploaded files expire after **3 days**
- Supported formats: jpg, jpeg, png, webp

---

## Download URL

Get a temporary download link (valid ~20 minutes):

**Endpoint:** `POST https://api.kie.ai/api/v1/common/download-url`

```bash
curl -s -X POST "https://api.kie.ai/api/v1/common/download-url" \
  -H "Authorization: Bearer $KIE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"url": "RESULT_URL"}'
```

**Response:**
```json
{
  "code": 0,
  "data": {
    "downloadUrl": "https://..."
  }
}
```

Then download:
```bash
curl -s -o output.jpg "DOWNLOAD_URL"
```

---

## Credits Check

**Endpoint:** `GET https://api.kie.ai/api/v1/chat/credit`

```bash
curl -s -X GET "https://api.kie.ai/api/v1/chat/credit" \
  -H "Authorization: Bearer $KIE_API_KEY"
```

---

## Polling Strategy

```
attempt = 0
max_attempts = 180  (15 minutes at 5s intervals)
interval = 5 seconds

while attempt < max_attempts:
    response = GET /jobs/recordInfo?taskId=...
    if state == "success": parse resultJson, done
    if state == "fail": report failMsg, done
    sleep 5
    attempt++
```

---

## Error Codes

| Code | Meaning |
|------|---------|
| 0 | Success |
| 401 | Invalid/expired API key |
| 422 | Invalid parameters (wrong model, bad aspect_ratio, lowercase k) |
| 429 | Rate limited — wait and retry |
| 500 | Server error — retry once |

---

## Resolution Table (NanoBanana 2 / 3.1 Flash Image)

| Aspect | 512px | 1K | 2K | 4K |
|--------|-------|----|----|----|
| 1:1 | 512x512 | 1024x1024 | 2048x2048 | 4096x4096 |
| 1:4 | 256x1024 | 512x2048 | 1024x4096 | 2048x8192 |
| 1:8 | 192x1536 | 384x3072 | 768x6144 | 1536x12288 |
| 2:3 | 424x632 | 848x1264 | 1696x2528 | 3392x5056 |
| 3:2 | 632x424 | 1264x848 | 2528x1696 | 5056x3392 |
| 3:4 | 448x600 | 896x1200 | 1792x2400 | 3584x4800 |
| 4:1 | 1024x256 | 2048x512 | 4096x1024 | 8192x2048 |
| 4:3 | 600x448 | 1200x896 | 2400x1792 | 4800x3584 |
| 4:5 | 464x576 | 928x1152 | 1856x2304 | 3712x4608 |
| 5:4 | 576x464 | 1152x928 | 2304x1856 | 4608x3712 |
| 8:1 | 1536x192 | 3072x384 | 6144x768 | 12288x1536 |
| 9:16 | 384x688 | 768x1376 | 1536x2752 | 3072x5504 |
| 16:9 | 688x384 | 1376x768 | 2752x1536 | 5504x3072 |
| 21:9 | 792x168 | 1584x672 | 3168x1344 | 6336x2688 |
