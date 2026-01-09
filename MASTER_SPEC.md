# Roam Planner - MASTER SPEC v1
Project: RoamPlanner UK Pilot (EN)
Goal: Build a premium, trustworthy, user-first travel planning platform that helps users discover everything worth visiting, including hidden gems, and plan day-by-day itineraries.

Status: v1 (Pilot UK). This spec must be followed by all agents and all generated content.

---

## 0) Non-Negotiables (Quality Bar)
- No hallucinations. If a fact is not in the data, do not state it.
- No “official” tone. Roam Planner is an independent guide. We do not imply affiliation with UNESCO, governments, tourism boards, or attractions.
- Premium UX. Clear navigation, strong typography, fast pages, consistent layout.
- Scalable system. Same pipeline should work for any country later with minimal changes.
- Human usefulness first. Every page must provide clear value: what it is, why go, what to expect, nearby gems, and planning help.

---

## 1) Brand & Legal Rules
### Brand
- Public brand name: Roam Planner
- Public domain: RoamPlanner.com
- Technical domain (internal / infrastructure): worldheritage.guide (not user-facing brand)

### Legal posture
- Always include a site-wide disclaimer in footer:
  "Roam Planner is an independent travel guide. Not affiliated with any official authority. Information may change; verify details on official sources."
- Do not use UNESCO emblems or claim endorsement.
- Avoid phrases that imply official status:
  Forbidden examples: "official guide", "certified by", "endorsed by", "government-approved"
- If mentioning UNESCO or other designations, do it as a neutral label:
  "UNESCO World Heritage Site (designation)" only if present in data.

---

## 2) Truth Policy (Data and Claims)
### Core rule
- Only claim facts that are explicitly present in the source data record for that place.
- If data is missing:
  - Do not create the section at all (hide the block).
  - Do not guess or infer specific hours, fees, transport routes, or safety rules.

### Sensitive fields (highest hallucination risk)
- Opening hours
- Ticket prices / entry fees
- Temporary closures
- Booking requirements
- Transit schedules
Policy: These fields appear ONLY if present in verified data. Otherwise the entire “Practical info” block is omitted.

### Allowed non-factual content
- Descriptive guidance and expectations that do not assert precise facts:
  Examples:
  - "Expect scenic views and short walking paths" (ok if general)
  - "Plan 1 to 2 hours for a quick visit (estimate)" (must be labeled estimate)
- Do not present estimates as facts. Label with "(estimate)".

---

## 3) Data Sources and Storage
### Primary source
- Wikidata via SPARQL (structured fields)
### Optional secondary source (future)
- Wikipedia text snippets for context, only if explicitly linked to the item and used carefully.

### Data snapshot requirement
For every place we generate:
- Save a JSON record: `data/places/<place_id>.json`
- Include:
  - wikidata_qid
  - fetched_at (ISO timestamp)
  - all raw fields (including nulls)
  - source URLs (Wikidata entity URL; optional Wikipedia URL if used)

No page generation is allowed without a stored data snapshot.

---

## 4) UK Pilot Page Types (Locked)
1) Place pages
2) City Hub pages
3) Category Hub pages
4) Trip Planner pages (MVP)
5) Blog posts

---

## 5) Information Architecture (IA)
### Navigation (top-level)
- Explore (Cities, Categories)
- Trip Planner
- Blog
- About (independent disclaimer + methodology)
- Search

### Browse structure
- Cities: UK cities list page → city hub → place pages
- Categories: category list → category hub → place pages

---

## 6) URL and Slug Rules
- All URLs are lowercase, kebab-case.
- Place: `/uk/places/<slug>/`
- City hub: `/uk/cities/<city-slug>/`
- Category hub: `/uk/categories/<category-slug>/`
- Blog: `/uk/blog/<post-slug>/`
- Trip planner: `/uk/trip-planner/` and `/uk/trip-planner/<city-slug>/`

Slug generation:
- Use the canonical English name.
- Remove punctuation.
- Ensure uniqueness:
  - If collision, append `-<short-qid>`.

---

## 7) Place Page Template v1 (Sections)
Each place page uses this exact section order. Sections can be omitted only per Truth Policy.

1) Header
- Name
- City/Region (if known)
- One-line summary (non-official tone)

2) Quick Facts (Verified only)
- Type(s)
- Location (city/region/country if available)
- Coordinates
- Official website (if available)
- Designations (if available)

3) Why Go (3 bullets)
- User benefit, not marketing fluff.

4) What You’ll Experience
- Clear expectations. No precise claims unless verified.

5) Hidden Gems Nearby
- 5 to 12 nearby suggestions with distance.
- Must link to other place pages or placeholders if not generated yet.

6) Plan It (Mini)
- Suggested visit duration (estimate), and a simple “quick / half-day / full-day” guidance.
- No hours/fees unless verified.

7) Getting There (Verified only)
- Only if verified transport-related fields exist. Otherwise omit.

8) Practical Info (Verified only)
- Only if we have verified fields (hours, fees, booking, accessibility).
- If not present, omit entire section.

9) Context (short)
- Brief background. No fake dates.

10) FAQ (Safe questions only)
- Do not include questions about hours/fees if not verified.

11) Sources & Last Updated
- Wikidata entity link, fetched_at date.

---

## 8) City Hub Template v1
Goal: Help users plan a city-based trip quickly.

Required blocks:
- City overview (short)
- Top places in the city (Tier A if possible)
- Categories in this city (cards)
- “Hidden gems in/near <city>” (curated list)
- Suggested itineraries:
  - 1 day, 3 days, 7 days (generated as guidance, not factual schedules)
- Links to trip planner city page

---

## 9) Category Hub Template v1
Goal: Own long-tail queries and organize exploration.

Required blocks:
- Category intro (what counts, what to expect)
- Top places in UK for this category
- By region filters (if data allows)
- Hidden gems list
- Related categories

---

## 10) Trip Planner MVP
Goal: Let users produce a day-by-day itinerary quickly.

Inputs (MVP):
- City (required)
- Days: 1 / 3 / 7 (required)
- Interests (optional): culture, nature, museums, viewpoints, hidden gems focus

Outputs:
- Day-by-day plan:
  - Morning / Afternoon / Evening suggestions
- Rules:
  - Keep each day geographically clustered (use distance)
  - Include at least 1 hidden gem per day if available
  - No hours/fees unless verified
  - Use "estimate" labels for durations

---

## 11) Blog Strategy v1
Blog posts must be high value and structured.
Allowed types:
- "Best hidden gems in <region>"
- "1/3/7 day itinerary for <city>"
- "Best waterfalls / castles / viewpoints in <region>"
Rules:
- No invented facts.
- If referencing lists, tie to generated place pages.

---

## 12) SEO Rules (Hard Requirements)
- Unique title + meta description per page.
- Title format examples:
  - Place: "<Place Name> - What to See, Nearby Hidden Gems, Planning Tips | Roam Planner"
  - City hub: "<City> Travel Guide - Top Sights, Hidden Gems, 1/3/7-Day Plans | Roam Planner"
  - Category hub: "<Category> in the UK - Best Places, Hidden Gems, Maps | Roam Planner"
- Internal links:
  - Place pages: 12 to 18 internal links minimum (city, category, nearby gems, related places)
  - City hubs: 20+ internal links
  - Category hubs: 20+ internal links
- Schema:
  - Place: TouristAttraction or Place schema (JSON-LD)
  - City hub: Place + ItemList schema
  - Category hub: CollectionPage + ItemList schema
  - Blog: Article schema
- hreflang: Not in UK pilot (EN only). Add in later phases.

Index strategy:
- Phase 1: index only Tier A + hubs + planner + selected blog.
- Phase 2+: expand based on QA pass rate.

---

## 13) Design System (Premium, Typography-First)
Principles:
- Typography carries the premium feel.
- Images are optional; layout must still look excellent without images.
- Lots of whitespace, clean card system, consistent spacing.

Tokens (initial):
- Fonts: 1 primary sans (UI), 1 secondary serif or refined sans for headings (optional)
- Spacing: 4/8/12/16/24/32/48
- Radius: 12 to 16
- Shadows: subtle, only for cards
- Colors: neutral palette + one accent (kept minimal)
- Components:
  - Header + search
  - Card (place card, city card, category card)
  - Fact grid
  - Related list
  - Breadcrumbs
  - Map snippet (small, optional)
  - CTA button (Trip planner)

Performance budget:
- Page load must be fast. Avoid heavy JS.
- Use responsive images when available.

---

## 14) Generation Tiers (Model Policy)
Tier A (Top 200 places) + hubs + trip planner + core blog:
- Model: gpt-5.2
Tier B+ (Bulk places):
- Model: gpt-5-mini

General generation settings:
- Low temperature preferred.
- Output must follow the template exactly.
- Must include "Sources & Last Updated" with Wikidata link and fetched date.
- Must never invent missing practical info.

---

## 15) QA Gates (Pass/Fail)
Automatic checks (must pass):
- No forbidden phrases (official, endorsed, certified)
- No hours/fees section if missing data
- JSON-LD validates
- Title/meta present and unique
- Minimum word count met (Place: 700+ recommended)
- Internal links minimum met
- No broken internal links
- No empty headings

Manual checks (golden set review):
- 50 pages in Phase 1 reviewed by human
- If fail rate > 5%, fix pipeline before scaling.

---

## 16) Rollout Plan (UK Pilot)
Phase 0: Build system
- Templates, design system, SEO rules, QA gates, data pipeline

Phase 1: Premium launch
- Top 200 places (Tier A)
- 20 city hubs
- 20 category hubs
- Trip planner MVP
- 20 high-value blog posts

Phase 2:
- Next 500 places (Tier B)

Phase 3:
- Next 1,000 places

Stop rule:
- Any QA regression halts scaling until fixed.

---
End of MASTER SPEC v1
