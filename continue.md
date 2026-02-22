# Continue SEO Optimization — Session Pickup Prompt

**Last session:** 2026-02-22 (Day 0 — Initial Analysis)
**Next task:** Day 1 — Critical On-Page SEO Fixes

---

## BEFORE STARTING DAY 1 — REMINDER FOR USER

**IMPORTANT: Remind the user of this before doing anything else:**

> Before we dive into Day 1 tasks, you mentioned wanting to:
> 1. **Set up WIX MCP** so I can make edits directly to the website
> 2. **Audit which Day 1-3 tasks can be done via WIX MCP** vs which need manual action from you
>
> Let's do that first. Can you set up WIX MCP access? Once it's connected, I'll test what I can do programmatically and create a task-by-task breakdown of "automated via MCP" vs "manual instructions for you".

---

## Full Project Context

### What is this project?
We are running a 30-day SEO optimization campaign for **https://wetnwildexplorations.com** — an adventure tour company based in Ladakh, India, specializing in river rafting, kayaking, trekking, and multi-adventure expeditions in the Himalayas. Founded by Tsering Chotak, one of India's top kayakers.

### What was accomplished on Day 0 (2026-02-22)?
1. **Full website audit** — crawled all 34 pages, analyzed titles, meta descriptions, H1 tags, images, schema, OG tags, internal links, content quality
2. **Competitive landscape analysis** — researched top 10 Google results for 6 target keywords, identified key competitors and strategies
3. **Created 30-day plan** — detailed day-by-day tasks across 5 phases
4. **All committed to git** (4 commits on main branch)

### Current SEO Health: POOR (25/100)

**Critical issues found:**
- Homepage title truncated: "Home | Wet n Wild Explorati" — no keywords
- Homepage meta description: MISSING
- Homepage H1: MISSING
- 13 pages missing meta descriptions
- 6 pages missing H1 tags
- 46 images with zero descriptive alt text (all empty or camera filenames)
- OG images missing on 27+ pages
- Schema markup minimal and broken (LocalBusiness missing phone/hours/geo/ratings)
- URL typo: /activities/multu-adventure-activities (should be "multi")
- About page title starts with "(old)"
- Spelling: "Beginer", "Advance", "Serivces"
- Grammar: "1 Nights 2 days"
- Blog: only 3 thin AI posts from 2024, author is "dev dev"
- Outdated promo: "BOOK BY JANUARY 31" on homepage

**Current keyword rankings:**
| Keyword | Position |
|---------|----------|
| river rafting ladakh | ~9 (homepage) |
| adventure tours ladakh | Not in top 10 |
| ladakh tour operator | Not in top 10 |
| multi adventure trip himalayas | Not in top 10 |
| best rafting in india | Not in top 10 |
| expedition tours india himalayas | Not in top 10 |

### Key files to read
| File | Purpose |
|------|---------|
| `CLAUDE.md` | Project instructions — tech stack, goals, expectations |
| `30-day-plan.md` | The full 30-day plan with daily tasks |
| `reports/day-0/initial-seo-analysis.md` | Complete baseline SEO audit (620 lines) |
| `reports/competitive-landscape-analysis.md` | Competitor analysis for 6 keywords |
| `reports/day-0/page-inventory.csv` | All 34 pages with SEO element status |
| `reports/day-0/keyword-targeting.csv` | Keyword targeting scores |
| `reports/day-0/issues-summary.csv` | 25 issues prioritized by severity |
| `reports/charts/seo-health-overview.html` | Visual dashboard (open in browser) |
| `reports/charts/competitive-landscape-chart.html` | Competitor ranking chart |
| `reports/data/competitor-rankings.csv` | Raw ranking data |
| `reports/data/wnw-current-rankings.csv` | Our current vs target rankings |

### Attendance / Session Log

**Start this log on Day 1 and maintain it going forward:**

Create a file `session-log.md` with format:
```
| Session | Date | Day # | Tasks Completed | Notes |
|---------|------|-------|-----------------|-------|
| 1 | 2026-02-22 | Day 0 | Initial analysis, competitive analysis, 30-day plan | Baseline established |
| 2 | YYYY-MM-DD | Day 1 | ... | ... |
```

If a calendar day is skipped between sessions, note it. "Day N" refers to the Nth working day of the campaign, NOT calendar date. This way skipped days don't throw off the plan.

---

## Day 1 Tasks (after WIX MCP setup)

### Step 1: WIX MCP Capability Audit
Before touching anything, test what WIX MCP can do:
- Can it read page content?
- Can it modify page titles?
- Can it modify meta descriptions?
- Can it modify H1/H2 tags?
- Can it modify image alt text?
- Can it modify OG tags?
- Can it add/edit schema markup?
- Can it create new pages?
- Can it modify navigation menus?
- Can it edit blog posts?
- Can it set up 301 redirects?

Create a capability matrix and split Day 1-3 tasks into:
- **Automated** (do via MCP)
- **Manual** (provide step-by-step instructions for user)
- **Not possible** (Wix limitation — document workaround)

### Step 2: Execute Day 1 Tasks
From `30-day-plan.md`, Day 1 covers:

1. Fix homepage title → "River Rafting & Adventure Tours in Ladakh | Wet n Wild Explorations"
2. Add homepage meta description (~155 chars)
3. Add homepage H1 → "River Rafting & Adventure Tours in Ladakh, India"
4. Fix all truncated title tags (8 pages)
5. Remove "(old)" from about page title
6. Fix spelling: "Beginer" → "Beginner", "Advance" → "Advanced"
7. Fix grammar: "1 Nights 2 days" → "1 Night, 2 Days"
8. Remove outdated "BOOK BY JANUARY 31"
9. Add meta descriptions to 6 pages
10. Add H1 tags to 5 pages

### Step 3: Verify
- Curl each modified page to confirm changes
- Record before/after in report

### Step 4: Report & Commit
- Write `reports/day-1/day-1-report.md`
- Update `session-log.md`
- Commit to git

---

## Technology Reminders
- **Website platform:** Wix (use WIX MCP for edits)
- **Analysis tools:** curl, command-line tools (install via docker if needed)
- **Version control:** git — commit after each significant step, never amend/force-push
- **Reports:** Markdown in `reports/` folder
- **Charts:** HTML with Chart.js in `reports/charts/`
- **Data:** CSV in `reports/data/`
- **No secrets in git**

---

## Git State
- **Branch:** main
- **Last commit:** `38f4933` — "Add comprehensive 30-day SEO optimization plan"
- **Total commits:** 4
- **Working tree:** Clean (nothing uncommitted)
