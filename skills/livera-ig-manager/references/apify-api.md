# Apify API Reference

Token: read from config.md
Base URL: `https://api.apify.com/v2`

## Actor handles
- Profile scraper (initial 30-post pull): `apify~instagram-profile-scraper`
- Post scraper (delta refresh): `apify~instagram-post-scraper`

## Run an actor
```bash
# Start run
RUN_ID=$(curl -s -X POST \
  "https://api.apify.com/v2/acts/apify~instagram-profile-scraper/runs?token=[TOKEN]" \
  -H "Content-Type: application/json" \
  -d '{"usernames":["[HANDLE]"],"resultsLimit":30}' \
  | python3 -c "import sys,json; d=json.load(sys.stdin); print(d['data']['id'])")

echo "Run started: $RUN_ID"
```

## Poll for completion
```bash
# Poll every 10 seconds
while true; do
  STATUS=$(curl -s \
    "https://api.apify.com/v2/acts/apify~instagram-profile-scraper/runs/$RUN_ID?token=[TOKEN]" \
    | python3 -c "import sys,json; print(json.load(sys.stdin)['data']['status'])")
  echo "Status: $STATUS"
  if [ "$STATUS" = "SUCCEEDED" ] || [ "$STATUS" = "FAILED" ]; then break; fi
  sleep 10
done
```

## Fetch results
```bash
curl -s \
  "https://api.apify.com/v2/acts/apify~instagram-profile-scraper/runs/$RUN_ID/dataset/items?token=[TOKEN]" \
  > /tmp/[brand]-posts.json
```

## Parse results (Python)
```python
import json

with open('/tmp/[brand]-posts.json') as f:
    posts = json.load(f)

# Sort chronologically for first-30-posts analysis
posts_sorted = sorted(posts, key=lambda x: x.get('timestamp', ''))

for p in posts_sorted[:30]:
    print(p.get('timestamp'), p.get('type'), p.get('likesCount'), p.get('caption','')[:80])
```

## Key fields in response
- `timestamp` — post date
- `type` — Image / Video / Sidecar (carousel)
- `likesCount`, `commentsCount`
- `caption` — full caption text
- `url` — post URL
- `displayUrl` — image URL
- `shortCode` — post ID

## Competitor handles (last known — verify before scraping)
- Dose: `dose_official` or `dose.daily`
- Grüns: `grunswellness`
- Lemme: `lemme`
- AG1: `drinkag1`
- Seed: `seedhealth`
- Bloom: `bloomsupps`
- Arrae: `arrae.co`
- Momentous: `livemomentous`
- Hilma: `hilmahealth`

Verify handles are correct before running — stale handles waste API calls.

## Daily delta refresh pattern
For ongoing daily refresh, use `apify~instagram-post-scraper` with `fromDate` set to yesterday:
```bash
curl -s -X POST \
  "https://api.apify.com/v2/acts/apify~instagram-post-scraper/runs?token=[TOKEN]" \
  -H "Content-Type: application/json" \
  -d '{"directUrls":["https://www.instagram.com/[HANDLE]/"],"resultsLimit":10,"onlyPostsNewerThan":"[YESTERDAY_DATE]"}'
```
