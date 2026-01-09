# Roam Planner - SEO Specification v1.1

**Scope:** UK Pilot (Phase 1)
**Source of Truth:** `MASTER_SPEC.md`
**Constraint:** Must align with Truth Policy (No invented data).

---

## 1. URL & Slug Rules

### global_rules
*   **Casing:** All lowercase.
*   **Separator:** Kebab-case (hyphens `-` only).
*   **Trailing Slash:** REQUIRED (e.g., `/uk/places/london/`).
*   **Root Prefix:** `/uk/` (for Pilot).

### page_slug_strategy

| Page Type | Route Pattern | Slug Source | Collision Handling |
| :--- | :--- | :--- | :--- |
| **Place** | `/uk/places/<slug>/` | Canonical English Name | Append `-q<numeric-qid>` (e.g., `national-gallery-q180788`) |
| **City Hub** | `/uk/cities/<slug>/` | Canonical City Name | Append `-q<numeric-qid>` |
| **Category Hub** | `/uk/categories/<slug>/` | Category Name | Append `-q<numeric-qid>` |
| **Trip Planner** | `/uk/trip-planner/` | (Static) | N/A |
| **Planner (City)** | `/uk/trip-planner/<city-slug>/` | City Slug | Inherit City Slug |
| **Blog Post** | `/uk/blog/<slug>/` | Article Headline | Append `-<increment>` (e.g., `best-castles-2`) |

### slug_generation_logic
1.  **Normalize:** Convert to lowercase.
2.  **Sanitize:** Remove all non-alphanumeric characters except spaces.
3.  **Hyphenate:** Replace spaces with hyphens.
4.  **Deduplicate:**
    *   **Entities:** Check database. If slug exists and QID differs, append `-q<numeric-qid>` (e.g. `bath-q12345`).
    *   **Blog:** If slug exists, append increment `-2`, `-3`, etc.

---

## 2. Title & Meta Templates

**Constraint:** All templates must generate unique strings. Variables are dynamically inserted.

### 2.1 Place Page
*   **Title:** `<Name> - What to See, Nearby Hidden Gems & Planning Tips | Roam Planner`
*   **Meta Description:** `Visit <Name> in <City/Region>. Discover what to see, practical tips, and <Count> carefully selected hidden gems nearby. Plan your trip with Roam Planner.`
*   **Fallbacks:** If City is unknown, use "UK".

### 2.2 City Hub
*   **Title:** `<City> Travel Guide - Top Sights, Hidden Gems & Itineraries | Roam Planner`
*   **Meta Description:** `Plan your trip to <City>. Explore top rated attractions, discover data-driven hidden gems, and view 1, 3, or 7-day itineraries.`

### 2.3 Category Hub
*   **Title:** `Best <Category> in the UK - Top Rated Places & Hidden Gems | Roam Planner`
*   **Meta Description:** `Explore the best <Category> in the UK. Curated list of top destinations, map views, and carefully selected hidden gems for <Category> lovers.`

### 2.4 Trip Planner (Landing)
*   **Title:** `UK Trip Planner - Create Your Perfect Day-by-Day Itinerary | Roam Planner`
*   **Meta Description:** `Build a custom UK travel itinerary in seconds. Choose your city, days (1/3/7), and interests to get a data-driven day-by-day plan.`

### 2.5 Trip Planner (City Result)
*   **Title:** `<City> Trip Planner - Custom Day-by-Day Itinerary | Roam Planner`
*   **Meta Description:** `Your personalized guide to <City>. A complete itinerary featuring top sights and hidden gems, clustered for easy travel.`

### 2.6 Blog Post
*   **Title:** `<Headline> | Roam Planner`
*   **Meta Description:** `<Excerpt/Summary> (Max 155 chars)...`

---

## 3. Internal Link Blueprint

**Goal:** Create a dense, relevant graph for crawler efficiency and user value.

### 3.1 Place Page (Target: 12-18 links)
*   **Breadcrumbs:** Home > UK > Cities > [City Hub] > [Place Name]
*   **Sidebar/Meta:** Link to [Category Hub] (e.g., "See all Castles").
*   **"Hidden Gems Nearby" Module:** 5 to 12 links to other [Place Pages] within 50km.
*   **"Mentioned In" (optional):** Links to [Blog Posts] featuring this place.

### 3.2 City Hub (Target: 20+ links)
*   **"Top Places" Module:** Links to Top 10 [Place Pages] in city (Tier A).
*   **"Categories" Module:** Links to 5+ [Category Hubs] filtered by city (if URL structure supports query params or static sub-hubs, otherwise general Category Hubs).
*   **"Hidden Gems" Module:** Links to 5+ [Place Pages] (Tier B/C).
*   **"Itineraries" CTA:** Link to [Planner (City)].

### 3.3 Category Hub (Target: 20+ links)
*   **"Top Places" List:** Links to Top 20 [Place Pages] in category ranking.
*   **"Related Categories":** Links to 5+ other [Category Hubs].
*   **"Regions":** Links to [City Hubs] (e.g., "Castles in London").

---

## 4. Schema Plan (JSON-LD)

**Validation:** Must pass Google Rich Results Test.

### 4.1 Place Page (`TouristAttraction` or `["Place", "TouristAttraction"]`)
*   **Type Rule:** Use `["Place", "TouristAttraction"]` if appropriate to capture broader semantics, otherwise `TouristAttraction`.

```json
{
  "@context": "https://schema.org",
  "@type": ["Place", "TouristAttraction"],
  "name": "<Name>",
  "description": "<Summary>",
  "url": "<Canonical URL>",
  "image": "<Image URL (if available)>",
  "address": {
    "@type": "PostalAddress",
    "addressLocality": "<City>",
    "addressRegion": "<Region>",
    "addressCountry": "UK"
  },
  "geo": {
    "@type": "GeoCoordinates",
    "latitude": "<Lat>",
    "longitude": "<Lon>"
  },
  "isAccessibleForFree": "<Boolean (only if verified)>"
}
```
*   **Constraint:** Do not include `openingHours` or `priceRange` unless data is `verified=true`.
*   **Constraint:** Omit the entire `address` object if `addressLocality` and `addressRegion` are both missing.

### 4.2 City/Category Hub (`CollectionPage` + `ItemList`)
```json
{
  "@context": "https://schema.org",
  "@type": "CollectionPage",
  "name": "<Page Title>",
  "mainEntity": {
    "@type": "ItemList",
    "itemListElement": [
      {
        "@type": "ListItem",
        "position": 1,
        "url": "<Place URL 1>"
      },
      {
        "@type": "ListItem",
        "position": 2,
        "url": "<Place URL 2>"
      }
      // ... Limit to top 10
    ]
  }
}
```

### 4.3 Breadcrumbs (Global)
```json
{
  "@context": "https://schema.org",
  "@type": "BreadcrumbList",
  "itemListElement": [
    { "@type": "ListItem", "position": 1, "name": "Roam Planner", "item": "/" },
    { "@type": "ListItem", "position": 2, "name": "UK", "item": "/uk/" },
    { "@type": "ListItem", "position": 3, "name": "<Current Page>", "item": "<Current URL>" }
  ]
}
```

---

## 5. Index Strategy & Phases

### Phase 1 (Premium Pilot)
*   **Index:**
    *   Home
    *   Trip Planner (Landing + City inputs)
    *   City Hubs (Tier A Cities)
    *   Category Hubs (Top 20)
    *   Place Pages (Tier A Only - Top 200)
    *   Blog Posts (Verified Set)
*   **NoIndex:**
    *   Search Results pages (`/search?q=...`)
    *   Any Place Page with < 300 words of content.
    *   Any placeholder pages.

### Phase 2 (Expansion)
*   **Action:** Remove `noindex` from Tier B Place Pages AFTER passing QA quality check (content uniqueness > 80%).

---

## 6. QA & Launch Checks

**Critical Gate:** If any "Fail" condition is met, the page MUST NOT be deployed.

| Check | Pass Condition | Fail Condition |
| :--- | :--- | :--- |
| **URL Collision** | Unique slug found. | Slug exists and QID/context mismatch. |
| **Title Uniqueness** | Title is unique in site DB. | Duplicate title tag detected. |
| **Truth Policy** | No "hours" displayed if data missing. | `openingHours` schema present but empty/null. |
| **Forbidden Phrases** | Text contains 0 forbidden words. | Contains "Official", "Certified", "Endorsed". |
| **Broken Links** | All internal `href` resolve to 200. | Any internal 404. |
| **Orphan Page** | Has > 0 incoming internal links. | 0 incoming links (unreachable). |
| **Thin Content** | Word count > 500 words. | Word count < 300 words. |
