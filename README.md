<p align="center">
  <img src="assets/banner.svg" alt="Idea Radar: scrape, score, shortlist startup ideas" width="100%">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/STATUS-EARLY%20DEV-FFE14D?style=for-the-badge&labelColor=000" alt="status: early development">
  <img src="https://img.shields.io/badge/REDDIT-READ--ONLY-FF6B9D?style=for-the-badge&labelColor=000" alt="Reddit: read-only">
  <img src="https://img.shields.io/badge/USE-PERSONAL-6BC5FF?style=for-the-badge&labelColor=000" alt="use: personal">
  <img src="https://img.shields.io/badge/AI%20TRAINING-NEVER-7CFFB2?style=for-the-badge&labelColor=000" alt="AI training: never">
</p>

# 📡 Idea Radar

**A small personal research tool that finds recurring problems people talk about in public, scores them, and shows me a short ranked list of product ideas worth looking at.**

It reads public posts, summarizes the problem each one describes, and rates how common and painful it seems. I review the shortlist myself. That's it.

> **Status:** 🚧 early development. This README describes the planned design. Check the roadmap below for what exists.

---

## How it works

<p align="center">
  <img src="assets/pipeline.svg" alt="Pipeline: sources, scraper, score, database, app" width="100%">
</p>

1. **Fetch.** A scheduled Python job reads recent public posts from a short list of sources, a few times per day.
2. **Dedupe.** Posts are de-duplicated by URL so nothing is processed twice.
3. **Score.** A language model reads each post and returns structured JSON (below). It is used for *analysis only*.
4. **Store.** Only ideas that score **7 or higher** are saved to a private database.
5. **Review.** A Flutter app (Android + web) shows the shortlist as a ranked feed. I save or skip each idea.

### What the feed looks like

<p align="center">
  <img src="assets/feed-preview.svg" alt="Preview of the ranked idea feed with mock data" width="80%">
</p>

---

## Sources

| Source | How it's read | Notes |
|---|---|---|
| **Hacker News** | Official Algolia search API | "Ask HN" and "Show HN" posts |
| **Reddit** | Official Data API, OAuth, **read-only** | Small list of subreddits, a few hundred requests per day |
| **App-store reviews** | Public reviews (1-3 stars) | Where unmet needs show up |

### Reddit usage (read this part)

This project follows Reddit's [Responsible Builder Policy](https://support.reddithelp.com/hc/en-us/articles/42728983564564-Responsible-Builder-Policy) and Data API terms.

- **Read-only.** It never posts, comments, votes, messages or moderates.
- **Official API only**, authenticated with OAuth. No scraping of Reddit pages.
- **Small footprint.** About 2-4 runs per day, a few hundred requests per day, well under the rate limits.
- **Descriptive User-Agent**, e.g. `idea-radar/0.1 by u/<your_reddit_username>`.
- **Private and non-commercial.** Data is stored in a private database. It is never shared, republished or resold.
- **No AI training.** Reddit content is not used to train or fine-tune any model. A model reads each post only to summarize and score it.
- **Deletions respected.** Removed or deleted posts are dropped on the next refresh.

Subreddits (read-only): `r/SaaS`, `r/SideProject`, `r/AppIdeas`, `r/Entrepreneur`, `r/indiehackers`, `r/startups`, `r/smallbusiness`

---

## Scoring output

Each post is turned into one small JSON object:

```json
{
  "is_real_problem": true,
  "who_has_it": "freelancers",
  "one_line_idea": "Invoice tracker that chases late payers",
  "pain": 9,
  "would_pay": 8,
  "competition": "low",
  "score": 9.1
}
```

Only `score >= 7` makes it into the database.

---

## Tech stack

| Layer | Pick |
|---|---|
| Scraper + scoring | Python, scheduled with GitHub Actions cron |
| LLM scoring | Claude API |
| Database | Supabase (Postgres), row-level security, read-only for the app |
| App | Flutter (Android + web) |
| Web fallback | Next.js, only if Flutter web proves painful to ship |

Secrets (Reddit credentials, API keys) live **only** in the scraper's environment. The app never sees them.

---

## Planned project layout

```
idea-radar/
├── scraper/          # Python: fetch → dedupe → score → store
├── app/              # Flutter app (Android + web)
├── supabase/
│   └── schema.sql    # ideas table + row-level security
├── assets/           # README graphics
└── README.md
```

## Setup (planned)

```bash
# 1. scraper
cd scraper
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env        # fill in the values below
python -m scraper.run

# 2. app
cd ../app
flutter pub get
flutter run
```

`.env` values:

```env
REDDIT_CLIENT_ID=
REDDIT_CLIENT_SECRET=
REDDIT_USER_AGENT=idea-radar/0.1 by u/<your_reddit_username>
ANTHROPIC_API_KEY=
SUPABASE_URL=
SUPABASE_SERVICE_KEY=
```

Never commit `.env`.

---

## Design language: neubrutalism

Flat colors, thick black borders, hard offset shadows, no blur, no gradients.

| Token | Hex | |
|---|---|---|
| Background | `#FFF8E7` | ![](https://img.shields.io/badge/-%23FFF8E7-FFF8E7?style=for-the-badge&labelColor=000) |
| Ink | `#000000` | ![](https://img.shields.io/badge/-%23000000-000000?style=for-the-badge&labelColor=000) |
| Yellow | `#FFE14D` | ![](https://img.shields.io/badge/-%23FFE14D-FFE14D?style=for-the-badge&labelColor=000) |
| Pink | `#FF6B9D` | ![](https://img.shields.io/badge/-%23FF6B9D-FF6B9D?style=for-the-badge&labelColor=000) |
| Blue | `#6BC5FF` | ![](https://img.shields.io/badge/-%236BC5FF-6BC5FF?style=for-the-badge&labelColor=000) |
| Green | `#7CFFB2` | ![](https://img.shields.io/badge/-%237CFFB2-7CFFB2?style=for-the-badge&labelColor=000) |

**Fonts:** Space Grotesk (headings), Space Mono (scores and tags)

```css
.card {
  background: #fff;
  border: 3px solid #000;
  box-shadow: 4px 4px 0 #000;   /* hard shadow, no blur */
  padding: 16px;
  transition: 0.1s;
}
.card:hover {
  transform: translate(2px, 2px);
  box-shadow: 2px 2px 0 #000;   /* "pressed" feel */
}
```

Flutter equivalent:

```dart
BoxDecoration(
  color: Colors.white,
  border: Border.all(color: Colors.black, width: 3),
  boxShadow: const [BoxShadow(color: Colors.black, offset: Offset(4, 4), blurRadius: 0)],
)
```

---

## Roadmap

- [ ] Supabase schema + row-level security
- [ ] Hacker News fetcher
- [ ] Claude scoring step (structured JSON)
- [ ] Reddit fetcher (pending API access)
- [ ] GitHub Actions cron
- [ ] Flutter feed screen with save / skip
- [ ] Android build + web build
- [ ] App-store review source

## License

MIT. See `LICENSE`.

---

<p align="center"><b>Built for personal research. Read-only. Private. No AI training.</b></p>
