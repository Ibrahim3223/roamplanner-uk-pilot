# Roam Planner - PRODUCT IA & BACKLOG (Phase 1)

**Source of Truth:** `MASTER_SPEC.md`
**Scope:** UK Pilot (Phase 1)
**Constraints:** No new page types. No code.

---

## 1. Primary Navigation & Sitemap

### Top-Level Navigation
*   **Explore** (Dropdown: Top Cities, Categories)
*   **Trip Planner**
*   **Blog**
*   **About** (Methodology + Disclaimer)
*   **Search** (Icon/Bar)

### Sitemap (Locked to 5 Page Types)
1.  **Place Page** `p_place`
    *   URL: `/uk/places/<slug>/`
    *   Parent: City Hub or Category Hub
2.  **City Hub** `p_city`
    *   URL: `/uk/cities/<city-slug>/`
    *   Parent: Explore (Cities)
3.  **Category Hub** `p_category`
    *   URL: `/uk/categories/<category-slug>/`
    *   Parent: Explore (Categories)
4.  **Trip Planner** `p_planner`
    *   URL: `/uk/trip-planner/` (Input)
    *   URL: `/uk/trip-planner/<city-slug>/` (Pre-filled or Results)
5.  **Blog Post** `p_blog`
    *   URL: `/uk/blog/<post-slug>/`
    *   Parent: Blog Index

---

## 2. User Flows

### Flow A: Explore (Discovery)
1.  **Entry:** User lands on **City Hub** (e.g., via Google "London travel guide").
2.  **Scan:** Reads "Top Places" and "Hidden Gems".
3.  **Select:** Clicks a **Place Card**.
4.  **Consume:** Reads **Place Page** (Why Go, Practical Info if available).
5.  **Loop:** Uses "Hidden Gems Nearby" module to jump to next **Place Page**.

### Flow B: Search (Intent)
1.  **Action:** User clicks **Search Icon** in header.
2.  **Input:** Types "castles near Bath".
3.  **Results:** Sees list of **Place Pages** and **Category Hubs**.
4.  **Select:** Clicks "Bath City Hub".

### Flow C: Plan (Utility)
1.  **Entry:** User clicks **Trip Planner** in nav.
2.  **Input:** Selects City: "Edinburgh", Duration: "3 Days", Interest: "Hidden Gems".
3.  **Process:** System generates itinerary rules (cluster by distance).
4.  **Output:** View day-by-day list.
5.  **Action:** Clicks places in the itinerary to verify details on **Place Pages**.

### Flow D: Read (Inspiration)
1.  **Entry:** User reads **Blog Post** (e.g., "10 Best Hidden Gems in Scotland").
2.  **Conversion:** Clicks logical link to **Place Page**.
3.  **Explore:** Continues exploration via **City Hub**.

---

## 3. Page Responsibilities & Must-Have Modules

### 1) Place Page
*   **Goal:** The atomic unit of value. Provide clear value and actionable advice to the traveler.
*   **Must-Have Modules:**
    *   **Header:** Name, City, Summary.
    *   **Quick Facts:** Location, Website (if valid).
    *   **Why Go:** 3 bullets (User benefit).
    *   **Hidden Gems Nearby:** 5-12 cards with distance.
    *   **Plan It (Mini):** Duration estimate.
    *   **Disclaimer:** Independent guide warning.
    *   **Context:** Short background/history.
    *   **FAQ:** Safe questions only (no unverifiable info).
    *   **Sources & Last Updated:** Wikidata entity link + fetched_at date.
*   **Internal Link Target:** 12-18 internal links minimum.
*   **Conditional Modules (Truth Policy):**
    *   **Practical Info:** ONLY if hours/fees verified.
    *   **Getting There:** ONLY if transport data verified.

### 2) City Hub
*   **Goal:** High-level orientation for a specific destination.
*   **Must-Have Modules:**
    *   **Overview:** Short city intro.
    *   **Top Places List:** Tier A highlights (Data-driven Importance Score).
    *   **Internal Link Target:** 20+ internal links.
    *   **Category Cards:** "Museums in [City]", "Parks in [City]".
    *   **Hidden Gems Module:** Curated list.
    *   **Itinerary Suggestions:** Links to generated plans (1/3/7 days).
    *   **CTA:** "Plan your [City] Trip" button.

### 3) Category Hub
*   **Goal:** Capture long-tail interest (e.g., "Best Ruins in UK").
*   **Must-Have Modules:**
    *   **Intro:** Definition of the category.
    *   **Top Places:** Ranked list across the UK (Data-driven Importance Score).
    *   **Internal Link Target:** 20+ internal links.
    *   **Region Filters:** e.g., "in Scotland", "in Wales".
    *   **Hidden Gems:** specific to category.

### 4) Trip Planner (MVP)
*   **Goal:** Free users from planning logistics.
*   **Must-Have Modules:**
    *   **Input Form:** City, Days (1/3/7), Interests.
    *   **Result View:** Day 1 (Morning/Afternoon/Evening).
    *   **Logic:** Geographic clustering + 1 Hidden Gem/day.

### 5) Blog Post
*   **Goal:** SEO magnet + deep context.
*   **Must-Have Modules:**
    *   **Article Content:** H2/H3 structured.
    *   **Embedded Place Cards:** Deep link to content.
    *   **Sidebar/Footer:** Link to related City/Category Hubs.

---

## 4. Phase 1 MVP Backlog

### Epic 1: Core System & Infrastructure
| Item | Acceptance Criteria |
| :--- | :--- |
| **Design System** | Defined tokens (Fonts/Colors/Spacing) implemented in CSS. Premium typography. |
| **Page Templates** | All 5 locked page types implemented as HTML/Template structures. |
| **SEO Meta Engine** | Unique Title/Desc per page. JSON-LD Schema (Place, Article, ItemList). |
| **Legal Footer** | "Independent Guide" disclaimer on every single page. |

### Epic 2: Data Pipeline
| Item | Acceptance Criteria |
| :--- | :--- |
| **SPARQL Fetcher** | Fetches raw Wikidata. Saves `data/places/<id>.json` snapshot. |
| **Truth Filter** | Logic to hide blocks (Hours/Fees) if data is missing/null. |
| **Slug Generator** | Kebab-case, English name, handles uniqueness collisions. |

### Epic 3: Content Production (Pilot Volume)
| Item | Acceptance Criteria |
| :--- | :--- |
| **Tier A Places (200)** | Generated via GPT-5.2. Strict "No Hallucination" prompt. |
| **City Hubs (20)** | Top 20 UK cities generated. Valid internal links. |
| **Category Hubs (20)** | Top 20 categories. Valid filters. |
| **Blog Posts (20)** | High-value articles. No invented dates/facts. |

### Epic 4: Trip Planner MVP
| Item | Acceptance Criteria |
| :--- | :--- |
| **Itinerary Algorithm** | Clusters places by distance. Includes 1 hidden gem per day. |
| **UI Flow** | Input -> Valid Output. No infinite spins. |

### Epic 5: QA & Launch Gates
| Item | Acceptance Criteria |
| :--- | :--- |
| **Automated Checks** | Pass: No "official" phrases. Min word count met. No broken links. |
| **Golden Set Review** | 50 pages manually reviewed. <5% fail rate. |
