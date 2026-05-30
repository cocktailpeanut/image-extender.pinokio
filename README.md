# Image Extender Pinokio Launcher

Image Extender is a web studio for AI outpainting and 2D game-art generation. It can extend images in any direction, create parallax backgrounds, generate autotile sets, build sprite animations, and produce transparent decoration props using Gemini image models through OpenRouter.

## Use

1. Click **Install** to clone `boona13/image-extender` into `app/` and install its Node dependencies.
2. Click **Start** to launch the Next.js web app on `127.0.0.1` using an available Pinokio port.
3. Open the Web UI. On first use, paste an OpenRouter API key in the app settings. The key is stored in your browser local storage.

The server can also use a fallback key. After install, create `app/.env.local` with:

```bash
OPENROUTER_API_KEY=your_key_here
```

## Scripts

- `install.js` clones the upstream app and runs `npm install`.
- `start.js` runs `npm run dev -- --hostname 127.0.0.1 --port {{port}}` and exposes the captured local URL in the Pinokio menu.
- `update.js` pulls the launcher scripts, pulls the upstream app, and refreshes dependencies with simple cross-platform commands.
- `reset.js` removes the cloned app and local cache.

## API

The app is a Next.js server. Use the Web UI for normal workflows, or call the JSON endpoints directly once the launcher is running. Every endpoint accepts an `apiKey` field in the JSON body, or uses `OPENROUTER_API_KEY` from `app/.env.local` as a fallback.

Main endpoints:

- `POST /api/generate`: create an image or game-art sheet. Required fields: `prompt`, `width`, `height`. Optional fields include `artStyle`, `model`, `layerRole`, tile, sprite, and prop options. Returns `{ "imageUrl": "...", "names": [] }`.
- `POST /api/extend`: outpaint an already-expanded canvas. Required fields: `expandedCanvas`, `direction`, `extensionAmount`. Optional fields include `customPrompt`, `artStyle`, `model`, `chunkInfo`, `extensionInfo`, `layerRole`, and `sceneBrief`. Returns `{ "imageUrl": "...", "chunkInfo": ... }`.
- `POST /api/scene-brief`: build shared art direction for parallax layers. Required field: `anchorPrompt`. Returns `{ "sceneBrief": "..." }`.
- `POST /api/prop-brief`: generate prop ideas for a biome. Required field: `prompt`. Optional fields include `count`, `existing`, `sceneBrief`, and `artStyle`. Returns `{ "ideas": [...] }`.
- `POST /api/tile-review`: review a generated tileset. Required field: `previewImage` as a data URL. Optional `sheetImage`. Returns `{ "ok": true, "issues": [], "fix": "" }`.
- `POST /api/sprite-review`: review a sprite sheet. Required field: `sheetImage` as a data URL. Optional `anchorImage`. Returns `{ "ok": true, "issues": [], "fix": "" }`.

### JavaScript

```javascript
const baseUrl = process.env.IMAGE_EXTENDER_URL || "http://127.0.0.1:3000"

const response = await fetch(`${baseUrl}/api/generate`, {
  method: "POST",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify({
    apiKey: process.env.OPENROUTER_API_KEY,
    prompt: "misty cyberpunk alley, cinematic lighting",
    width: 1024,
    height: 1024,
    artStyle: "cinematic"
  })
})

const result = await response.json()
console.log(result.imageUrl)
```

### Python

```python
import os
import requests

base_url = os.environ.get("IMAGE_EXTENDER_URL", "http://127.0.0.1:3000")
payload = {
    "apiKey": os.environ.get("OPENROUTER_API_KEY"),
    "prompt": "lush mossy platformer tileset",
    "width": 1024,
    "height": 1024,
    "tileSheet": True,
}

response = requests.post(f"{base_url}/api/generate", json=payload, timeout=300)
response.raise_for_status()
print(response.json()["imageUrl"])
```

### Curl

```bash
curl -X POST "$IMAGE_EXTENDER_URL/api/scene-brief" \
  -H "Content-Type: application/json" \
  -d '{
    "apiKey": "'"$OPENROUTER_API_KEY"'",
    "anchorPrompt": "snowy pine forest foreground for a side scrolling platformer",
    "artStyle": "pixel-art"
  }'
```

If `IMAGE_EXTENDER_URL` is not set, use the Web UI URL shown by Pinokio after `start.js` captures it.
