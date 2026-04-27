# ContentEngine

## Overview
2 posts/day on LinkedIn across 2 formats: text and images.
All content sourced from projects built in Claude Code.

## Daily Routine (20 minutes total)

### Step 1: Engage FIRST (10-15 min, before posting)
This is not optional. LinkedIn suppresses posts from people who only broadcast.
1. Open LinkedIn feed
2. Find 5-10 posts from people in your niche (founders, sales leaders, growth people)
3. Leave a real comment on each — an opinion, a question, or something you'd add. 2-3 sentences minimum. Not "great post."
4. This warms the algorithm and puts your name in front of prospects

### Step 2: Post (2-3 min)
1. Open ~/Documents/Claude/Projects/Engine/schedule.md — find today's date
2. Open the day's folder (e.g. 2026-04-15/)
3. Post 1 (morning): open post-1.md, copy text, attach image if present, paste into LinkedIn
4. Post 2 (afternoon): open post-2.md, same process

### Step 3: Respond (5 min, within first hour after posting)
Reply to every comment on your post in the first 60 minutes. Each reply counts as engagement and tells the algorithm to push the post further.

## Folder Structure
```
~/content/linkedin/
├── SYSTEM.md              ← you're here
├── schedule.md            ← master calendar (whole month view)
├── 2026-04-15/
│   ├── post-1.md          ← text to copy-paste
│   ├── post-1-image.png   ← image to attach (if image post)
│   ├── post-2.md
│   └── post-2-image.png
├── 2026-04-16/
│   └── ...
```

## Content Principles
- Show outcomes, not code. The audience cares about what the tool DOES.
- Signal Intelligence and LinkedIn Scraper are complementary — never frame as competing.
- "Signal-based prospecting" is the overarching narrative.
- Every post should make someone think "I want this person to build something for me."
- Practitioner voice, not guru voice.

## Weekly Mix (14 posts = 2/day)
| Day | Post 1 (morning) | Post 2 (afternoon) |
|---|---|---|
| Mon | Text — hot take / contrarian | Image — architecture or framework |
| Tue | Text — lesson learned / story | Image — data/stat card |
| Wed | Text — how it works / educational | Text — engagement question |
| Thu | Text — build diary / update | Image — before/after or process |
| Fri | Text — hot take | Text — personal / founder story |
| Sat | Text — manifesto / positioning | Image — weekly recap card |
| Sun | Text — insight / framework | Text — engagement question |

Split: 10 text + 4 image per week.

## Image Generation
- Tool: fal.ai nano-banana-pro (Gemini 3 Pro Image)
- Cost: $0.04/image (~$0.64/month for 4/week)
- Style: dark charcoal background, emerald green + white, clean infographic
- Format: 1:1 (1080x1080) for LinkedIn feed

## Source Projects
1. **Signal Intelligence** — open web signal-based B2B prospecting (Exa + Claude + BetterEnrich)
2. **LinkedIn Comment Scraper** — engagement-based prospecting from LinkedIn posts (Apify + Claude + BetterEnrich)

## Producing New Content
Tell Claude: "ContentEngine — give me next week" or "give me today's posts"
Claude writes all text + generates image prompts, organized into dated folders.

## Algorithm Warm-Up Context
- Ravi has 10,000+ connections (plenty of distribution potential)
- Was posting ~once every 1-2 weeks with no commenting (algorithm treated as inactive)
- Started daily posting + engagement April 15, 2026
- Expect 1-10 likes/post for days 1-7 (algorithm recalibrating)
- Expect 10-30 likes/post for days 8-14 (pickup)
- Expect 50-200+ impressions/post by day 15-30 (compounding)
- DO NOT judge content quality until at least 2 weeks of consistent daily posting + engaging
