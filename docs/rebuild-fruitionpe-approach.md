# Rebuilding a Site Like fruitionpe.com: Approach & Estimates

---

## 1. How would you extract content?

**Source:** fruitionpe.com is WordPress (URLs like `/wp-content/uploads/`). The content lives in the database and media library.

**My extraction approach:**

1. **Structured content (copy, metadata)**  
   - **Option A (preferred):** I’d use the WordPress REST API (`/wp-json/wp/v2/pages`, `/wp-json/wp/v2/posts`, custom post types if exposed) and write a small Node script (e.g. `fetch` + `fs`) to pull each page/post and write to JSON or Markdown.  
   - **Option B:** I’d export XML via Tools → Export, then run a one-off script (e.g. `wp-export-to-markdown` or a custom parser) to turn posts/pages into Markdown + front matter.  
   - **Option C:** If the API/export aren’t available, I’d use a headless browser (Puppeteer/Playwright) to hit each URL and scrape the main content area into structured JSON/MD.

2. **Media (images, SVGs, logos)**  
   - I’d crawl `https://fruitionpe.com/wp-content/uploads/` (e.g. wget with `--accept "*.png,*.jpg,*.jpeg,*.webp,*.svg"`) or mirror the uploads folder.  
   - I’d download into something like `src/assets/images/` (or `src/images/`) and normalize filenames (lowercase, no spaces).  
   - I’d update the extracted content to reference local paths (e.g. `/assets/images/2022-Fruition-Logo-Update-01.png`) instead of full WP URLs.

3. **Cleanup**  
   - I’d strip WordPress shortcodes and inline styles.  
   - I’d convert HTML blocks to Markdown where I’m authoring in MD (e.g. headings, lists, links, bold).  
   - I’d unescape entities (e.g. `&#8217;` → `'`, `&amp;` → `&`).

**Deliverable:** I’d aim for a folder of Markdown/JSON files plus an `assets/images/` (and optionally `assets/icons/`) set, with internal links and image paths pointing at the new static structure.

---

## 2. What collections would you create?

Based on fruitionpe.com’s structure, these are the collections and data shapes I’d use in Eleventy:

| Collection | Purpose | Source / Shape |
|------------|---------|----------------|
| **pages** | Static marketing pages (Home, About, Approach, Investments index) | One `.md` or `.njk` per page with `layout`, `title`, `permalink`; body content in front matter or in file. |
| **team** | Team members (e.g. Jay Coughlon, Mac Hampden, Max Araya, advisors) | `src/team/*.md` with front matter: `name`, `role`, `bio`, `image`, `order`, optional `advisor: true`. Tag: `team`. |
| **investments** | Portfolio companies (Five Star, Avizent, Jacent, etc.) | `src/investments/*.md` with: `title`, `logo`, `description`, `website`, `caseStudyUrl`, `affiliated` (for Lariat asterisk), `order`. Tag: `investments`. |
| **values** | “Our Values” (Entrepreneurship, Partnership, Vision, etc.) | Either a JSON file `_data/values.json` or `src/values/*.md` with `title`, `description`, `icon`, `order`. Used on About. |
| **approach** | Numbered approach points + criteria lists | Could live in About/Approach page front matter or `_data/approach.json` (e.g. `steps[]`, `investmentCriteria[]`, `whoWeServe[]`, `sectors[]`). |

**Eleventy specifics:**

- I’d use `tags` in front matter (e.g. `tags: team`) so `collections.team` and `collections.investments` are auto-generated.  
- I’d sort with `collection.sort((a,b) => a.data.order - b.data.order)` or use the `eleventy-plugin-sort` pattern.  
- I’d filter “illustrative investments” vs “Fruition investments” with a front-matter flag (e.g. `featured: true` for the main ones, rest as illustrative).  
- I’d filter advisors with `collections.team.filter(t => t.data.advisor)`.

**URL structure I’d mirror:**

- `/` (home)  
- `/about/`  
- `/approach/`  
- `/investments/` (list)  
- `/investments/five-star/` (and other company slugs)  
- `/team/` (list)  
- `/team/jay-coughlon/`, etc.

---

## 3. How would you match the design?

**My design approach:**

1. **Tokens**  
   - I’d put colors, type scale, and spacing in `tailwind.config.js` (or a CSS custom-property file) to match the site: e.g. brand orange, dark navy/black, white, serif for headings, sans for body.  
   - I’d identify fonts from the live site (e.g. Inspect → Computed) and add them via Google Fonts or self-hosted in `base.njk`.

2. **Layout and components**  
   - **Global:** I’d use one `layouts/base.njk` with `<html>`, meta, and one main CSS file (Tailwind + any custom).  
   - **Header:** Logo, “Investor Login”, “Become A Partner”, nav (About, Approach, Investments, Team). I’d implement this as `_includes/components/header.njk` and include it in the base layout.  
   - **Sections:** I’d build reusable blocks for hero (big headline + subline), two-column text, value cards (icon + title + copy), investment grid (logo + name + link), and team grid (photo + name + link to profile).  
   - **Footer:** I’d keep the “Explore Fruition Partners” link structure from the current site.

3. **Assets**  
   - I’d use the downloaded images/SVGs in `assets/images/` and reference them in my templates.  
   - I’d treat the hero illustration (e.g. growth chart + construction SVG) as a single asset or split it for responsiveness.  
   - I’d keep icons (arrow, value icons) as SVGs inline or as partials for clarity and performance.

4. **Responsive and interactions**  
   - I’d match breakpoints (mobile menu, stacked vs side-by-side sections).  
   - I’d leave “Become A Partner” and “Investor Login” as placeholders or link them to `#partner` and a separate login route.  
   - I’d skip WordPress plugins and keep animations minimal (e.g. CSS only) unless the brief asks for more.

5. **Process**  
   - I’d screenshot key pages (home, about, investments, team) and work section by section.  
   - I’d build one full page (e.g. About) to lock tokens and components, then reuse them for Home, Approach, Investments, and Team.

---

## 4. Estimated effort and timeline

**My assumptions:** I’m the sole developer and I’m familiar with Eleventy and Tailwind; content is already extracted and media downloaded; I’m matching the design from the existing site (no new creative).

| Phase | Tasks | Estimate |
|-------|--------|----------|
| **Content extraction & cleanup** | Script WP API/export → MD + JSON; download media; fix links and paths | 1 day |
| **Eleventy setup & data** | Project from existing 11ty agency starter; define `_data` and front matter for team, investments, values, approach | 0.5 day |
| **Layout and global UI** | Base layout, header, footer, nav, Tailwind theme (tokens, fonts) | 1 day |
| **Page builds** | Home, About (with values), Approach, Investments index + N investment detail pages, Team index + N team profiles | 1 day |
| **Assets, polish & QA** | Drop in images/SVGs, responsive pass, cross-browser check, links, accessibility basics, performance | 0.5 day |

**Total:** **4 working days** (~1 week with buffer).

**If content extraction is unknown or WP is locked down:** I’d add 0.5–1 day for scraping or manual content entry.  
**If “match the design” means pixel-perfect and multiple review rounds:** I’d add 1–2 days.  
**My rough range for a convincing answer:** **4–6 working days** end-to-end with content extraction, build, and one round of client feedback.

---

## One-line summary for the interview

“I’d extract content from WordPress via the REST API or an XML export into Markdown and JSON, download media into the repo, then build in Eleventy with **collections for team, investments, values, and approach**. I’d match the design using Tailwind with custom tokens and reusable Nunjucks components for header, hero, value cards, and investment grid. I’d estimate **about four days** end-to-end including extraction, build, and a first round of QA.”

I’d then go deeper on any one of: extraction script, collection schema, or design tokens/components if they ask for more detail.
