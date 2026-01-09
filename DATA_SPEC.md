# Roam Planner - DATA SPEC v1.2

**Scope:** UK Pilot (Phase 1)
**Source of Truth:** `MASTER_SPEC.md`
**Constraints:** No invented facts. Strict schema alignment. Deterministic implementation.

---

## 1. Data Dictionary (`data/places/<qid>.json`)

Snapshot format for all generated places.

### 1.1 Core Identity
| Field | Type | Required? | Description |
| :--- | :--- | :--- | :--- |
| `qid` | String | **YES** | Wikidata ID (e.g., `Q123`). |
| `name` | String | **YES** | Canonical English name. |
| `slug` | String | **YES** | Generated URL slug. |
| `fetched_at` | ISO Date | **YES** | Timestamp of data fetch. |
| `source_url` | String | **YES** | Wikidata entity URL. |

### 1.2 Location (Canonical)
| Field | Type | Required? | Description |
| :--- | :--- | :--- | :--- |
| `coordinates` | Object | **YES** | `{ lat: float, lon: float }` |
| `location` | Object | **YES** | Canonical verification object (see below). |
| -- `country_code`| String | **YES** | ISO 3166-1 alpha-2 (e.g., "GB"). |
| -- `country_name`| String | **YES** | e.g., "United Kingdom". |
| -- `region` | String | No | Administrative region (e.g., "Scotland"). |
| -- `city` | String | No | Nearest major city name. |
| -- `city_qid` | String | No | QID of the nearest major city. |
| `address` | Object | No | **Wikidata Only (Phase 1)**. `{ street, postcode }`. No reverse geocoding. |

### 1.3 Classification
| Field | Type | Required? | Description |
| :--- | :--- | :--- | :--- |
| `types` | Array | **YES** | List of objects: `[{ qid: "Q...", label: "Castle" }]`. |
| `category_tags` | Array | No | Derived tags for filtering (e.g., `["History", "Nature"]`). |
| `designations` | Array | No | e.g., "UNESCO World Heritage Site". |
| `importance_score` | Int | **YES** | **Deterministic** 0-100 score (see Rubric). |
| `is_hidden_gem` | Bool | **YES** | **Deterministic** flag (see Rubric). |

### 1.4 Media & Licensing
| Field | Type | Required? | Description |
| :--- | :--- | :--- | :--- |
| `image` | Object | No | Main display image. |
| -- `url` | String | Yes | Original file URL. |
| -- `commons_file`| String | Yes | Filename on Commons. |
| -- `license` | String | Yes | **Must be allowlisted:** `CC0`, `Public Domain`, `CC-BY`, `CC-BY-SA`. |
| -- `author` | String | No | Credit line. |
| -- `source_page` | String | Yes | Link to file page. |

### 1.5 Practical Info (Verified Objects)
| Field | Type | Required? | Description |
| :--- | :--- | :--- | :--- |
| `description` | String | No | Wikimedia summary. |
| `website` | String | No | Official website URL. |
| `opening_hours` | Object | No | Raw text or structured. Null if unknown. |
| `fees` | Object | No | Entry price info. Null if unknown. |
| `getting_there` | Object | No | Transport info. Null if unknown. |
| -- `station` | String | No | Nearest train/bus station name. |
| -- `station_qid` | String | No | Wikidata ID of station. |
| -- `directions` | String | No | **Verified** text only (no AI directions). |

### 1.6 Scoring Fields
| Field | Type | Required? | Description |
| :--- | :--- | :--- | :--- |
| `sitelinks_count`| Int | **YES** | Total wikis linking to this QID. |
| `statements_count`| Int | **YES** | Non-null claims on Wikidata entity. |

---

## 2. Omission Rules (Deterministic)

Missing data = Hidden UI.

| UI Block | Logic Check | Action if Fail |
| :--- | :--- | :--- |
| **Header** | `name` is valid string | **Hard Fail** (Skip import). |
| **Map** | `lat` != null AND `lon` != null | **Hard Fail** (Skip import). |
| **Address** | `address` object exists | Hide address line. Use `location.city` as fallback text. |
| **Context** | `description` != null | Hide Context/History block. |
| **Hours** | `opening_hours` != null | Hide "Opening Hours" row. |
| **Fees** | `fees` != null | Hide "Tickets" row. |
| **Transport** | `getting_there` != null | Hide "Getting There" section. |
| **Website** | `website` != null | Hide "Official Site" button. |
| **Image** | `image.license` in Allowlist | Show fallback pattern. |

---

## 3. Importance Score Rubric (Deterministic)

**Score = A + B + C + D (Max 100)**

### A. Popularity (Sitelinks) - Max 40
| Sitelinks Count | Points |
| :--- | :--- |
| 50+ | 40 |
| 30-49 | 30 |
| 15-29 | 20 |
| 5-14 | 10 |
| < 5 | 0 |

### B. Significance (Designations) - Max 30
| Designation | Points |
| :--- | :--- |
| UNESCO World Heritage | +30 |
| Grade I Listed / National Park | +20 |
| Grade II Listed / Nature Reserve | +10 |
| None | 0 |

### C. Data Quality (Completeness) - Max 20
| Field Present | Points |
| :--- | :--- |
| Has valid Image | +10 |
| Has Website | +5 |
| Has Hours/Fees | +5 |

### D. Content Richness (Statements) - Max 10
| Statements Count | Points |
| :--- | :--- |
| > 50 | 10 |
| 20-49 | 5 |
| < 20 | 0 |

### Tier Definition (Ranking)
1.  **Calculate Score** for all candidates.
2.  **Tier A (Top 200):** Sort by Score DESC. Take top 200.
3.  **Tier B (Next 500):** Sort remaining DESC. Take next 500.
4.  **Tier C (Next 1k):** Sort remaining DESC. Take next 1000.
5.  **Exclude:** Score < 10. (Note: Missing description does NOT exclude).

---

## 4. Hidden Gem Rubric (Deterministic)

A place is a Hidden Gem (`is_hidden_gem = true`) if it matches **ALL** criteria:

### 1. Quality Gate
*   `importance_score` >= 25 (Not a stub).
*   `image` != null (Must be visual).
*   `types` NOT IN ["Transport Stop", "School", "Hotel", "Admin Boundary"].

### 2. "Hidden" Constraint
*   `sitelinks_count` <= 25 (Low global fame).

### 3. Proximity Rule (Urban vs Rural)
Distance to **nearest** `city_hub` coordinates:
*   **Urban Gem:** Distance <= 15km.
*   **Rural Gem:** Distance > 15km AND Distance <= 60km.

### UX Labeling (Non-Factual)
*   **Accessibility:** If Distance > 30km, label UI as **"Remote (estimate)"** or **"Best reached by car (estimate)"**.
*   **Warning:** NEVER claim "Accessible by bus" unless `getting_there` data exists.
