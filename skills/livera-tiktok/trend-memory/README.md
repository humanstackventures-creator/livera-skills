# TikTok Trend Memory — Rolling 7-Day Window

## Overview

This directory maintains a daily snapshot of TikTok trends relevant to Livera's categories (liver health, bloating, energy support, wellness gummies, morning routines).

## How It Works

### Daily Operation
- Every day at automated time, a new file is created: `YYYY-MM-DD.md` (e.g., `2026-04-07.md`)
- Each file is a 200-word compressed snapshot of that day's trend scan across 4-5 core search queries plus 2-3 competitor queries
- File includes: Hook Patterns, Trending Formats, Ingredient Signals, Positioning Angles, Competitor Signals

### Rolling 7-Day Window
- Only 7 files are kept at any time (today + past 6 days)
- When Day 8 is written, Day 1 is automatically deleted
- This keeps memory fresh and token-efficient without losing signal

### Weekly Distillation (Every Sunday)
- Read all 7 daily files from the past week
- Identify **net-new signals only** — patterns that weren't already in `long-term-memory.md`
- Append/diff into `long-term-memory.md`
- Never rewrite what's already there — only add new observations

## File Format

Each daily file (e.g., `2026-04-07.md`) contains:

```markdown
# TikTok Trends — April 7, 2026

## Hook Patterns Found
[2-3 new hooks spotted that are driving 3s retention above 30%]

## Trending Formats
[Editing styles, visual patterns, pacing that's working this week]

## Ingredient Signals
[Ingredients mentioned in trending content — search volume, context, claim types]

## Positioning Angles
[How creators are framing liver/energy/wellness benefits]

## Competitor Signals
[Per watched account: dominant format, hooks used, claims, breakout posts]
```

## Searching Trend Memory

When writing new content, always reference:
1. **Today's file** (if it exists) — what's trending right now?
2. **Past 7 days** — is this hook already saturated?
3. **Long-term memory** — has this pattern been proven over time?

## When a Hook Repeats

If you're considering a hook that's already in the trend history:
- Flag it explicitly to Lucas: "This repeats Pattern X from [date]. That performed at Y% 3s retention. Worth repeating because [reason]."
- Add it to the Trend Blacklist with performance rationale

## Competitor Auto-Expansion

When a brand or creator appears in 3+ separate trend results in a single week:
- Automatically add to `competitor-watchlist.md`
- Flag in that day's file: "Added @x to watchlist — appeared in 3 separate results this week"
- Start capturing: dominant format, hooks, claims, breakout posts daily
