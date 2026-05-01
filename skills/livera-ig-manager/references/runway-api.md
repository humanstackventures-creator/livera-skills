# RunwayML API Reference

Base URL: `https://api.dev.runwayml.com/v1`
Auth header: `Authorization: Bearer [API_KEY_FROM_CONFIG]`

## Check available models
```bash
curl -s -H "Authorization: Bearer [KEY]" \
  "https://api.dev.runwayml.com/v1/models"
```

## Image generation (text-to-image)
```bash
curl -s -X POST "https://api.dev.runwayml.com/v1/tasks" \
  -H "Authorization: Bearer [KEY]" \
  -H "Content-Type: application/json" \
  -d '{
    "taskType": "textToImage",
    "model": "gen3a_turbo",
    "ratio": "1280:1024",
    "promptText": "[YOUR PROMPT]",
    "seed": [RANDOM_INT]
  }'
```

For 4:5 feed posts use ratio `"1080:1350"` or nearest available.
For 1:1 carousel use `"1080:1080"`.

## Image-to-video (Reel generation)
```bash
curl -s -X POST "https://api.dev.runwayml.com/v1/image_to_video" \
  -H "Authorization: Bearer [KEY]" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "gen3a_turbo",
    "promptImage": "[BASE64_OR_URL_OF_REFERENCE_IMAGE]",
    "promptText": "[MOTION DESCRIPTION]",
    "duration": 5,
    "ratio": "9:16",
    "seed": [RANDOM_INT]
  }'
```

## Poll for task completion
```bash
# After POST, you get a task ID. Poll until status = "SUCCEEDED" or "FAILED"
curl -s -H "Authorization: Bearer [KEY]" \
  "https://api.dev.runwayml.com/v1/tasks/[TASK_ID]"
```
Poll every 5–10 seconds. `output` field contains the URL(s) when done.

## Download output
```bash
curl -L "[OUTPUT_URL]" -o "[LOCAL_PATH]"
```

## Practical generation workflow per post (4 options)
1. Run 4 concurrent POST requests with different seeds / slight prompt variations
2. Poll all 4 task IDs until each succeeds
3. Download each output to the post's Draft subfolder as option_1.jpg through option_4.jpg
4. If a task fails, retry once with a new seed before escalating

## Prompt variations for 4 options
Generate visual diversity across 4 options by varying:
- Option 1: product-forward (gummy close-up, packaging prominent)
- Option 2: lifestyle-forward (hands, context, environment)
- Option 3: ingredient/nature-forward (organic botanicals, earthy elements)
- Option 4: mood/abstract (color, texture, emotion — no product)

This gives Lucas real choice, not just 4 copies of the same shot.

## Handling text-heavy carousels
Runway is weak on text rendering. For educational carousels where text is the primary content:
- Generate a clean, beautiful background slide (no text)
- Note in brief.md: "Add text overlay in Canva using Livera typography. Background image in this folder."
- Provide 4 background options anyway so Lucas has design flexibility
