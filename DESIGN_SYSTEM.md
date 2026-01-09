# Roam Planner Design System (v1)

> **Status:** Draft / Pilot
> **Theme:** Premium, Typography-First, Content-Centric
> **Constraint:** Works without images; minimal JS; no logo asset (Use Type).

---

## 1. Visual Principles

1.  **Typography is the UI**
    *   Since we lack heavy assets, type hierarchy does the heavy lifting.
    *   Headings are large, tracking is tight, and line-heights are generous.
    *   *“If it looks cluttered, add whitespace, not lines.”*

2.  **Premium Minimalism**
    *   Avoid decorative borders, heavy gradients, or "playful" shapes.
    *   Use subtle cues: a 1px border is better than a 4px shadow.
    *   Backgrounds are mostly white or very soft gray (`#F8F9FA`).

3.  **Readability & Rhythm**
    *   Strict 4px baseline grid.
    *   Maximum reading width for text (65ch).
    *   High contrast text for accessibility (AAA compliance goal).

---

## 2. Design Tokens

### 2.1 Typography
**Font Stack:**
*   **Headings:** `Outfit` (Google Font) – Weights: 500 (Medium), 600 (SemiBold).
    *   *Why:* Modern, geometric but refined. Premium feel without being "stuffy".
*   **Body / UI:** `Inter` (Google Font) – Weights: 400 (Regular), 500 (Medium).
    *   *Why:* Highly legible at small sizes, neutral character.

**Type Scale:**
| Role | Element | Size (rem/px) | Line Height | Tracking | Weight |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Display** | `h1` (Hero) | 3.0rem / 48px | 1.1 | -0.02em | 600 |
| **Page Title** | `h1` | 2.25rem / 36px | 1.2 | -0.01em | 600 |
| **Section** | `h2` | 1.75rem / 28px | 1.3 | -0.01em | 500 |
| **Subsection** | `h3` | 1.25rem / 20px | 1.4 | 0 | 500 |
| **Body Large** | `p.lead` | 1.125rem / 18px| 1.6 | 0 | 400 |
| **Body** | `p`, `li` | 1.0rem / 16px | 1.6 | 0 | 400 |
| **Small** | `small` | 0.875rem / 14px| 1.5 | 0 | 400 |
| **Micro** | `caption`| 0.75rem / 12px | 1.5 | 0.02em | 500 |

### 2.2 Spacing (4px Grid)
*   **xs:** 4px
*   **sm:** 8px
*   **md:** 16px (Base)
*   **lg:** 24px
*   **xl:** 32px
*   **2xl:** 48px
*   **3xl:** 64px (Section gaps)

### 2.3 Colors
**Neutral (Slate):**
*   `text-primary`: `#0F172A` (Slate 900)
*   `text-secondary`: `#475569` (Slate 600)
*   `text-tertiary`: `#94A3B8` (Slate 400)
*   `bg-page`: `#FFFFFF` (White)
*   `bg-surface`: `#F8FAFC` (Slate 50)
*   `border-subtle`: `#E2E8F0` (Slate 200)

**Accent (Teal - "Roam Blue"):**
*   `brand-primary`: `#0F766E` (Teal 700) - *Trustworthy, natural, premium.*
*   `brand-hover`: `#0D9488` (Teal 600)
*   `brand-light`: `#F0FDFA` (Teal 50) - *Backgrounds for badges/active states.*

**Functional:**
*   `success`: `#10B981` (Green 500)
*   `warning`: `#F59E0B` (Amber 500)
*   `error`: `#EF4444` (Red 500)

### 2.4 Radius & Shadows
*   **Radius-Sm:** 4px (Buttons, Inputs)
*   **Radius-Md:** 12px (Cards)
*   **Radius-Lg:** 16px (Modals)
*   **Shadow-Subtle:** `0 1px 3px rgba(0,0,0,0.05)` (Cards default)
*   **Shadow-Float:** `0 10px 15px -3px rgba(0,0,0,0.05)` (Hover/Dropdowns)

---

## 3. Components

### 3.1 Global Header
*   **Layout:** Flex row, h-16 (64px). Sticky top.
*   **Logo:** Text-only `<h3>Roam Planner</h3>`, Weight 600, Tracking -0.02em.
*   **Nav:** Simple links (Explore, Trip Planner, Blog).
*   **Search:** Pill-shaped input `bg-surface`, Icon left.
*   **Mobile:** Hamburger menu (keep JS minimal, pure CSS toggle if possible).

### 3.2 Cards
**Principles:** White bg, `border-subtle`, `radius-md`, `shadow-subtle`.
*   **Place Card (Standard):**
    *   Image area (subtle gray pattern #F1F5F9 if missing, no gradients).
    *   Title (`h3`), City (`small text-secondary`), Distance badge.
*   **Fact Card / Grid Item:**
    *   Icon + Label + Value.
    *   Example: [Clock Icon] "2 hours" (Duration).
*   **Category Card:**
    *   Small aspect ratio (16:9 or 3:2).
    *   Title overlaid on bottom or centered.

### 3.3 Buttons & Actions
*   **Primary:** `brand-primary` bg, white text, `radius-sm`, medium weight.
*   **Secondary:** Transparent bg, `brand-primary` text, `border-subtle`.
*   **Text Link:** Underline only on hover.

### 3.4 Breadcrumbs
*   Format: `UK` / `Scotland` / `Edinburgh` / `Edinburgh Castle`
*   Style: Small text, `text-tertiary`, current page `text-secondary`.

### 3.5 Related Lists & Modules
*   **"Hidden Gems Nearby":** Horizontal scroll container (snap-scroll) on mobile, Grid on Desktop.
*   **Fact Grid:** 2-column (mobile) to 4-column (desktop) grid definition list.
*   **Planner Block:** Timeline view. Vertical line connecting points.

---

## 4. Layout Grids

All pages use a centered container max-width: `1280px`.

### 4.1 Place Page Layout.
*   **Left Column (Main - 2/3):** Intro, Why Go, Description, Context.
*   **Right Column (Sidebar - 1/3):** Map (placeholder), Quick Facts, Getting There.
*   **Sticky Bottom (Mobile):** "Add to Plan" button if relevant.

### 4.2 City Hub Layout
*   **Hero:** Centered Title, subtle gradient bg.
*   **Grid:** "Masonry" style or strict 3-col grid for top places.
*   **Banners:** Full-width colored sections for "Itineraries".

### 4.3 Category Hub Layout
*   **Hero:** Minimalist title + short definition. Accent color bar.
*   **Grid:** Strict grid for sub-categories or regions.
*   **List:** Vertical list for top places with ranking badges.

### 4.4 Trip Planner Layout
*   **Split Screen (Desktop):**
    *   Left: Controls (Days, City, Interests).
    *   Right: Results (Timeline).
*   **Stacked (Mobile):** Controls top, Results below.

### 4.5 Blog Post Layout
*   **Reading Mode:** Narrower container (`720px`) for maximum readability.
*   **Sidebar:** Optional "Related Places" sticky on desktop.

---

## 5. Accessibility Rules (A11y)

1.  **Color Contrast:**
    *   All text must pass WCAG AA (4.5:1).
    *   Light gray text (`text-tertiary`) only for non-critical labels.
2.  **Semantic HTML:**
    *   Use `<main>`, `<nav>`, `<article>`, `<aside>`.
    *   Headings must follow order (`h1` -> `h2` -> `h3`). Do not skip levels.
3.  **Focus States:**
    *   Visible focus ring (2px `brand-primary`) on all interactive elements.
4.  **No Hover-Only Info:**
    *   Critical info (e.g., "Open now") must be visible without mouse interaction.

---

## 6. CSS Architecture Constraints
*   **CSS Variables:** Use extensively for tokens (e.g., `var(--font-heading)`, `var(--color-primary)`).
*   **No Frameworks:** Vanilla CSS or minimal utility class system favored over heavy bootstrap/tailwind bundles if avoiding build steps.
*   **Dark Mode:** Variable-driven support (future-proof).
