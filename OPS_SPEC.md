# Roam Planner - OPS SPEC v1.0

**Role:** Ops/Build Lead
**Scope:** UK Pilot (Phase 1 & Phase 2)
**Authority:** Defines the technical environment, repo architecture, and safety protocols.

---

## 1. Repo & Folder Structure

The repository is structured to separate raw data (snapshots), generative content (Hugo source), and assets, while mapping strictly to the 5 page types.

### 1.1 Recommended Paths
```text
/
├── assets/                 # Processed assets (SCSS/CSS, JS)
│   └── css/                # Design System tokens and vanilla CSS
├── content/                # Hugo Content (Mapping to 5 Page Types)
│   └── uk/
│       ├── places/         # p_place: <slug>/index.md
│       ├── cities/         # p_city: <slug>/index.md
│       ├── categories/     # p_category: <slug>/index.md
│       ├── blog/           # p_blog: <slug>/index.md
│       └── trip-planner/   # p_planner: _index.md and <city-slug>.md
├── data/                   # Data Snapshot System (Source of Truth)
│   ├── places/             # <qid>.json (Standard DATA_SPEC format)
│   ├── cities/             # city_metadata.json (for city hubs)
│   └── categories/         # category_taxonomy.json
├── layouts/                # Hugo Templates
│   ├── places/             # single.html (Place Page Template)
│   ├── cities/             # single.html (City Hub Template)
│   ├── categories/         # single.html (Category Hub Template)
│   ├── blog/               # single.html (Blog Post Template)
│   └── planner/            # single.html (Trip Planner MVP)
├── static/                 # Unprocessed assets (favicons, fonts)
├── config.toml             # Hugo Configuration (SEO & URL rules)
└── .cloudflare/            # Cloudflare Pages specific config (redirects, headers)
```

### 1.2 Data Snapshot Binding
- **Hard Rule**: No `p_place` Markdown file exists without a corresponding `data/places/<qid>.json`.
- **Hugo Integration**: Hugo templates fetch data from local JSON snapshots using `$.Site.Data.places` or `getJSON` for dynamic cross-referencing (e.g., Hidden Gems nearby calculation).

---

## 2. Build & Deploy Standards (Hugo + Cloudflare Pages)

### 2.1 Conceptual Pipeline
1.  **Fetch & Sync**: Data scripts pull from Wikidata/SPARQL and save snapshots to `data/`.
2.  **Generate MD**: Content scripts generate Hugo front-matter/Markdown stubs in `content/` from snapshots.
3.  **Local Dev**: Developers/Agents use `hugo server` for real-time preview of templates.
4.  **CI Validation**: GitHub Actions runs `QA_GATES.md` automated checks (Link checking, Schema validation, Forbidden phrases).
5.  **Build**: `hugo --minify` generates the static `/public` directory.
6.  **Deploy**: Cloudflare Pages monitors the `main` branch and deploys the `/public` folder.

### 2.2 Deployment Modes
- **Preview**: Every Pull Request generates a unique `pages.dev` URL for QA Golden-Set review.
- **Production**: Merges to `main` trigger instant global deployment.
- **Data Refresh**: Nightly builds ensure "Last Updated" timestamps in snapshots remain reasonably fresh (bi-weekly recommendation).

---

## 3. Performance Budget

To maintain the "Premium Typography-First" feel, the site must be lightning fast.

### 3.1 Thresholds (Mobile-First)
| Metric | Threshold | Why? |
| :--- | :--- | :--- |
| **LCP (Largest Contentful Paint)** | < 1.5s | Instant brand impression. |
| **CLS (Cumulative Layout Shift)** | < 0.1 | Typography must not "jump" during font load. |
| **TBT (Total Blocking Time)** | < 100ms | Minimal JS ensures page interactivity. |
| **Page Weight (Primary)** | < 300KB | Excluding hero image; covers CSS + HTML. |
| **Total JS** | < 10KB | Strictly enforced; only for Search/Planner logic. |

### 3.2 Enforcement
- **Build-time Check**: Hugo build fails if CSS bundle exceeds 50KB.
- **Lighthouse CI**: Automated run on Preview URLs; score < 95 in Performance/Accessibility halts deployment.
- **Images**: Mandatory `width`/`height` attributes on all placeholders to prevent CLS.

---

## 4. Safety & Data Protection

### 4.1 "No Destructive Operations" Policy
- **Immutable Snapshots**: Once a `<qid>.json` is used in a release, it cannot be deleted from the repo, only updated with a newer version.
- **Soft Deletion**: If a place must be removed, the `p_place` MD file is deleted, but the `data/` snapshot remains in history for rollback/audit.
- **No Force-Pushes**: `main` branch is protected; all changes must pass through a PR.

### 4.2 Rollback Approach
- **Cloudflare Versioning**: Every deploy has a unique ID. Rollback is a one-click action in the CF Dashboard to the "Last Known Good" deployment.
- **Git Reversion**: If a data-sync corrupts multiple pages, revert the `data/` directory to the previous commit and re-trigger build.

---

## 5. Release Checklist per Phase

### Phase 1: Pilot Launch (Tier A)
- [ ] **Data Integrity**: 200 Tier A snapshots verified for `coordinates` and `types`.
- [ ] **QA Gate**: 0% Forbidden Phrases in all generated content.
- [ ] **Design**: Typography (`Outfit` + `Inter`) verified on 10 mobile screen sizes.
- [ ] **Speed**: LCP < 1.5s on Moto G Power (Chrome Mobile).
- [ ] **Legal**: Disclaimer present in footer on 100% of pages.

### Phase 2: Expansion (Tier B)
- [ ] **Collision Audit**: Run slug generation script to ensure 0 collisions across 700+ entities.
- [ ] **Orphan Check**: Ensure 100% of new Tier B places are linked from at least one City or Category Hub.
- [ ] **Schema Check**: Batch validate 500+ Place pages via Google Rich Results API.
- [ ] **Capacity**: Verify Hugo build time remains < 60 seconds for bulk generation.

---
**Ops Spec Approved for Roam Planner UK.**
