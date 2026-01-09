# Roam Planner - QA GATES v1.1

**Authority:** This document holds veto power over all releases.
**Role:** QA Gatekeeper.
**Goal:** Ensure "Premium Independent Guide" status through strict validation.

---

## 1. Automated Checks (Pass/Fail)
Every page generation and build artifact must pass these checks before deployment.

### 1.1 Content & Tone Safety
| Check | Condition to Fail | Remediation |
| :--- | :--- | :--- |
| **Forbidden Phrases (Authority)** | Contains: "official guide", "certified by", "endorsed by", "government-approved". | Remove content. Flag for tone review. |
| **Forbidden Phrases (Marketing)** | Contains: "best deal", "book now", "must-see attraction of the year", "hurry", "don't miss out", "last chance". | Rewrite to neutral tone. |
| **Forbidden Phrases (Fluff/Lazy)** | Excessive use of: "stunning", "amazing", "incredible" (> 2 occurrences per page). | Replace with precise descriptors (e.g., "panoramic", "historic"). |
| **Affiliation Disclaimer** | Missing "Independent Guide" disclaimer string in footer/body. | Inject disclaimer. |

### 1.2 Structure & Completeness (Template Validation)
| Check | Condition to Fail | Remediation |
| :--- | :--- | :--- |
| **Header Integrity** | `H1` is missing or empty. | Hard failure. |
| **Empty Sections** | A Section Header exists with < 50 characters of content following it. | Remove header or generate content. |
| **Schema Validation** | `JSON-LD` fails Google Rich Results validation. | Fix JSON structure. |
| **Image License** | Image exists AND license is NOT in: `CC0`, `Public Domain`, `CC-BY`, `CC-BY-SA`. (If image missing = PASS). | Remove image. |
| **Thin Content (Tier A)** | Word count < 500 words (FAIL). 500-699 (WARN). Target 700+. | Mark as draft or regeneration required. |
| **Thin Content (Tier B/C)** | Word count < 300 words. | Mark as `noindex` or draft. |

### 1.3 Truth Policy (Omission Rules)
*Logic: If Data Field is NULL -> UI Element MUST be ABSENT.*

| Data Field (JSON) | UI Element Pattern (Regex/DOM) | Result |
| :--- | :--- | :--- |
| `opening_hours = null` | Contains "Opening Hours" table row, header, or schema field. | **FAIL** |
| `fees = null` | Contains "Tickets", "Price", "£", "entry fee" rows or schema fields. | **FAIL** |
| `getting_there = null` | Contains "Getting There" section header. | **FAIL** |
| `website = null` | Contains button/link text "Official Site". | **FAIL** |
| `address = null` | Contains address block. | **FAIL** |

### 1.4 SEO & Links
| Check | Condition to Fail | Remediation |
| :--- | :--- | :--- |
| **Title Uniqueness** | `Duplicate Title Tag` found in build map. | Append QID or location. |
| **Broken Links** | Internal `href` returns 404. | Fix link or remove. |
| **Orphan Page** | Page has 0 incoming internal links. | Add to City/Category Hub. |
| **Link Count (Place)** | < 12 internal out-links. | Add "Hidden Gems" or "Near City" links. |
| **Link Count (Hubs)** | < 20 internal out-links. | Add more Place/Category cards. |

---

## 2. Manual Golden-Set Checklist
**Scope:** Random sample of 50 pages per Phase (20 Places, 10 City Hubs, 10 Category Hubs, 5 Planner Results, 5 Blog Posts).
**Threshold:** > 5% Fail Rate (3 pages) halts the release.

### 2.1 The "Premium" Scan
- [ ] **Typography:** Usage of `Outfit` for headings and `Inter` for body is consistent. No broken hierarchy (e.g., H3 before H2).
- [ ] **Whitespace:** No cramped sections. 64px gaps between major sections.
- [ ] **Formatting:** Lists are properly bulleted, not wall-of-text.

### 2.2 The "Truth" Scan
- [ ] **No Guesswork:** Check "Getting There" – did AI invent a bus number?
- [ ] **No False Precision:** "Walk takes 12 minutes" (Fail) vs "Walk takes 10-15 mins (estimate)" (Pass).
- [ ] **Dates:** Are historical dates verified or hallucinated? (Spot check against Wikipedia/Wikidata).

### 2.3 The "Useful" Scan
- [ ] **Why Go:** Does it actually give a reason? (Fail: "It is nice." Pass: "Views of 3 counties.")
- [ ] **Hidden Gems:** Are they actually nearby? (Spot check 1 distance).
- [ ] **Planner Output:** Is the day geographically clustered? (No jumping 50 miles back and forth).

---

## 3. Release Gates by Phase

### Phase 1: Premium Pilot
*   **Goal:** Launch Top 200 Places (Tier A) + Core Hubs.
*   **Halt Conditions:**
    *   Any critical "Truth Policy" violation (showing fake hours).
    *   Tier A Word Count Failures (< 500 words).
    *   Automated Check Fail Rate > 0%.
    *   Manual Golden-Set Fail Rate > 5%.
*   **Required Fixes:**
    *   Must fix 100% of broken internal links.
    *   Must have unique meta descriptions for all 200 places.

### Phase 2: Expansion (Tier B)
*   **Goal:** Roll out next 500 places.
*   **Halt Conditions:**
    *   Content thinness (> 10% of pages < 300 words).
    *   Slug collisions detected.
*   **Required Fixes:**
    *   Automated link distribution check (orphan prevention).

---

## 4. Cross-Spec Contradictions Report
The following contradictions were detected across specifications. **Proposed fixes** define the rule used in this QA document.

| Conflict Area | Source A | Source B | QA Resolution (The Fix) | Action Item |
| :--- | :--- | :--- | :--- | :--- |
| **Minimum Word Count** | `MASTER_SPEC`: 700+ recommended. | `SEO_SPEC`: Fail < 300. | **Tier A: Fail < 500. Others: Fail < 300.** | Update `SEO_SPEC` table. |
| **Hidden Gem Radius** | `CONTENT_CONTRACT`: <= 60km. | `SEO_SPEC`: "within 50km". | **Urban <= 15km, Rural <= 60km.** | Update `SEO_SPEC` & `PRODUCT_IA`. |
| **Slug Collision** | `MASTER_SPEC`: append `-<short-qid>`. | `SEO_SPEC`: append `-q<numeric-qid>`. | **Use `-q<numeric-qid>`** (More deterministic). | Update `MASTER_SPEC` (minor). |
| **Image Licenses** | `DATA_SPEC`: Explicit allowlist. | `MASTER_SPEC`: Implied. | **Strictly enforce Allowlist if image exists.** | None. |
