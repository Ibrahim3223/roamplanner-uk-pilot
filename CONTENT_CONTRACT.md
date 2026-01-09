# Roam Planner - CONTENT CONTRACT v1.1

This contract defines the editorial standards and content structures for the Roam Planner UK Pilot. All generated and written content must adhere to these rules to maintain the "Premium Independent Guide" status.

---

## 1. Tone & Voice Rules
Roam Planner is a **useful, premium companion**, not a government brochure or a sales catalog.

- **User-First**: Start with what the user gains (e.g., "See the valley from the highest point" instead of "The point is 500m high").
- **Premium & Refined**: Use precise, sophisticated vocabulary. Avoid "amazing," "stunning," or "incredible" unless truly warranted. Favor "exceptional," "commanding," or "atmospheric."
- **Independent (Non-Official)**: We are an outside observer. Never speak as if we are the attraction's staff.
- **Not Salesy**: Do not use marketing jargon like "Best deal," "Book now for savings," or "Must-see attraction of the year."
- **Active & Direct**: Use active voice. Keep sentences punchy but rhythmic.

---

## 2. Place Page Template
Sections must appear in this **exact order**. If data for a section is missing per the **Truth Policy**, the entire block must be omitted (never invented).

### 2.1 [Header]
- **Name**: Canonical English name.
- **City/Region**: Nearest major city or administrative region.
- **Summary**: A one-line summary of the place's essence.
- **NEVER**: Include "Official Website of..." or marketing slogans.

### 2.2 [Quick Facts]
- **Definition**: A data-grid of verified fields (Type, Location, Coordinates, Website, Designations).
- **NEVER**: Include placeholder text for missing fields.

### 2.3 [Why Go] (3 Bullets)
- **Content**: Three distinct user benefits. What makes this place worth the trip?
- **NEVER**: Repeat the name of the place in every bullet.

### 2.4 [What You’ll Experience]
- **Content**: Narrative description of the visit. Set clear expectations (e.g., "Expect a steep climb," "The interior is dimly lit").
- **NEVER**: Assert precise sensory facts that can't be verified (e.g., "Smells like pine" unless it's a pine forest).

### 2.5 [Hidden Gems Nearby]
- **Content**: 5–12 related or nearby suggestions with distance in km.
- **Rules**:
    - **Urban**: Distance must be <= 15km.
    - **Rural**: Distance must be <= 60km.
- **NEVER**: Suggest places further than 60km unless explicitly allowed for remote regions.

### 2.6 [Plan It (Mini)]
- **Content**: Suggested visit duration (labeled "estimate") and visit pace (Quick/Half-day/Full-day).
- **NEVER**: State specific opening hours here.

### 2.7 [Getting There] (Verified Only)
- **Content**: Public transport or driving directions based **only** on verified `getting_there` data.
- **NEVER**: Generate AI directions or guess bus numbers.

### 2.8 [Practical Info] (Verified Only)
- **Content**: Hours, Fees, Booking links, Accessibility.
- **NEVER**: State "Check website for hours" if data is missing. Just hide the section.

### 2.9 [Context]
- **Content**: Brief historical or cultural background.
- **NEVER**: Invent specific dates or names. Only include dates if present in data; otherwise keep it general.

### 2.10 [FAQ]
- **Content**: Safe, general questions (e.g., "Is it family friendly?" based on verified tags).
- **NEVER**: Include questions about hours or fees unless verified data exists.

### 2.11 [Sources & Last Updated]
- **Content**: Link to Wikidata entity and include the `fetched_at` timestamp.
- **NEVER**: Omit the source link.

---

## 3. City Hub Template
Designed for high-level orientation.

1. **City Overview**: A concise intro to the city's character.
2. **Top Places**: Tier A highlights (Top 200 by ranking).
3. **Categories in [City]**: Visual cards for sub-exploration (e.g., "Castles in Bath").
4. **Hidden Gems in/near [City]**: Curated list of high-quality gems (is_hidden_gem = true).
5. **Suggested Itineraries**: 1, 3, and 7-day narrative plans.
6. **CTA**: High-contrast button linking to the Trip Planner.

---

## 4. Category Hub Template
Designed for long-tail search and thematic discovery.

1. **Category Intro**: Define the category and why the UK is notable for it.
2. **Top UK Places**: A ranked list of the best places in this category nationwide.
3. **By Region Filter**: Easy jumps to "Category in [Region]".
4. **Hidden Gems**: A list of gems specific to this category.
5. **Related Categories**: Links to sibling categories (e.g., "Castles" -> "Ruins").

---

## 5. Trip Planner Narrative Rules
Narrative plans must be logical and physically possible.

- **Duration Clusters**: 1/3/7 day options.
- **Geographic Clustering**: Group places by proximity to minimize travel time.
- **The "Gem" Rule**: Every 24-hour block **must** include at least one Hidden Gem.
- **Vertical Timeline**: Use a clear "Morning / Afternoon / Evening" structure.
- **Estimate Labeling**: All durations must be explicitly marked as `(estimate)`.

---

## 6. Blog Patterns
Selected structures for repeatable high-value articles.

1.  **The Roundup**: "12 Hidden Gems in North Yorkshire You Haven't Heard of."
2.  **The Deep Dive**: "How to Spend 7 Days in the Highlands Without the Crowds."
3.  **The Comparison**: "Bath or York? Which Historic City Should You Visit first?"
4.  **The Thematic Route**: "The Ultimate Castle Trail: From London to Edinburgh."
5.  **The Practical Guide**: "Traveling the Cotswolds by Train: A Data-Informed Itinerary."

---

## 7. Guardrails & Forbidden Content

### Hallucination Guardrails
- **If Data Missing**: Omit the block. Never fill with "More info coming soon" or placeholders.
- **No Inferences**: Do not infer accessibility from photos. Do not infer prices from popularity.
- **Data Source**: Only use fields present in the `data/places/` JSON snapshot.

### Forbidden Phrases & Concepts
- **No Officiality**: Never use "Official," "Certified," "Endorsed by," or "Government-approved."
- **No Clichés**: Avoid "Hidden treasure," "Best kept secret" (use "Hidden Gem"), or "Once in a lifetime."
- **No Fake Urgency**: Avoid "Hurry," "Don't miss out," or "Last chance."

### Affiliation Omission
- Never imply any legal or commercial partnership with UNESCO, National Trust, or local councils.
- Disclaimer must be clearly visible (Footer/Sidebar).
