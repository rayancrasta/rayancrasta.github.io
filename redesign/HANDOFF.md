# Portfolio redesign: handoff

This hands the redesign of rayancrasta.com to a **local** Claude Code session. The new site is a **React** project in a **new, private repo**. This repo (`rayancrasta.github.io`, Hugo) stays as the live site and the content reference until cutover.

Everything needed is in this folder:

| Path | What it is |
|---|---|
| `screenshots/desktop_*.png` | Approved desktop designs for all 7 pages (1440×900) |
| `screenshots/mobile_*.png` | Phone mockups (390×844): home, projects, blogs |
| `reference-mockup/desktop.html`, `mobile.html` | The static HTML/CSS the screenshots came from. **Source of truth for exact sizes, colours, shadows, copy.** Open directly in a browser. `desktop.html?p=projects` switches page |
| `content/site-data.json` | Everything from `hugo.toml [params]` as JSON: experience, education, projects, blogs, socials |
| `content/thoughts-snapshot.xml` | Substack RSS snapshot (see "Thoughts") |
| `content/images/` | All current blog, project and profile images |
| `DESIGN_SPEC.md` | Tokens, components, per-page layout, responsive rules |

## 1. What we're building

A portfolio presented as a **tactile device**: a big dark screen showing content, with chunky physical keys below it for navigation.

- Pressing a key changes the screen's content and "presses" the key down.
- The screen carries the content. The keys carry only navigation, **6 section keys + ◀ ▶ + one contextual action button**. Don't add more buttons.
- The "see more" tags and chips inside the screen are keycap-styled and act as filters and toggles.
- Goal: **low cognitive effort**. A visitor should understand it in 2 seconds.
- Tone: techie and nerdy, but clean and professional.

Decisions already made:
- Chosen theme is **"original"**: cream device body, near-black screen, orange (`#f28a1e`) accent. Other themes (mint, midnight, paper, sunset, lavender, terminal, ice, forest) were explored. Build with **CSS variables** so a theme dial can be added later, but ship cream/orange.
- Rejected: agent-themed concepts, space or particle backgrounds, many-button panels, generic template look.

## 2. Pages to migrate (current site → new)

| Key | Source today | New page |
|---|---|---|
| HOME | `layouts/index.html` / `about.html` | Intro, tech chips, 3 headline metrics, 3 "latest" cards |
| EXPERIENCE | `layouts/_default/experience.html` | 3 role cards (select one), detail and bullets, education chips |
| PROJECTS | `layouts/_default/projects.html` | Filter chips, card grid (7 projects), ★ = has own page |
| BLOGS | `layouts/_default/blogs.html` | Search and tag filter, list rows, ▶ = has YouTube video |
| THOUGHTS | `layouts/_default/thoughts.html` | Substack posts, searchable list |
| CONTACT | `layouts/_default/contact.html` | Big email key, 5 social cards |
| DHUNDRA | `layouts/dhundra/single.html` | Product page, reached via the Dhundra AI project card. Has 4 YouTube walkthroughs |

Navigation keys are exactly: HOME · EXPERIENCE · PROJECTS · BLOGS · THOUGHTS · CONTACT. DHUNDRA is a sub-page of PROJECTS, so the PROJECTS key stays lit.

The action button's label and behaviour changes per page, e.g. SEE PROJECTS (go), OPEN LINKEDIN, OPEN ON GITHUB (opens the selected item), READ ON MEDIUM, READ ON SUBSTACK, COPY EMAIL, WATCH WALKTHROUGH. See each screenshot.

### Content notes
- All text, links and images are in `content/site-data.json` and `content/images/`. Data wins over the mockup copy where they differ.
- **Home metrics** (50,000+ customers migrated / 900+ h compliance time cut / 500+ resumes for under $1) come from experience bullets and project copy.
- **Existing typo to fix when porting:** the TCS bullet says "reducingcompliance". There's also an "and lot more." bullet to rewrite or drop.
- Blog "rchitecture..." summary is missing a leading "A". Fix it.
- Mockup details that were **invented** and need the real values: the thought dates and excerpts are from the snapshot but are placeholders. The "01 / 07" counters are decorative.
- Experience has logo fields (`logo`) pointing at images that don't exist (`/images/company/ipsum.png`). Ignore or drop them.
- The Google Analytics ID `G-C0RTF18BT4` is in `layouts/partials/header.html`. Keep tracking.
- The old Hugo pages are SEO-indexed at `/experience/`, `/projects/`, `/blogs/`, `/thoughts/`, `/contact/`, `/dhundra/`. **Keep those exact URLs** as real routes, so links and Google rankings survive.

## 3. Recommended stack (React)

- **Vite + React + TypeScript**, React Router with **real route per page** (matching the URLs above).
- Pre-render each route to static HTML at build time (e.g. `vite-react-ssg` or `vite-plugin-ssr`). **Do not** ship a pure client-side SPA, because Google and link previews need real HTML. If that proves painful, Astro with React islands is the fallback, and the component design still carries over.
- Styling: CSS variables for the tokens in `DESIGN_SPEC.md`, plus CSS modules or Tailwind. Match `reference-mockup/*.html` values exactly.
- Motion: **Framer Motion** for key-press and page transitions. Keep Three.js out of v1. It's optional later, for example a screen-glow effect.
- Fonts: Inter (400–800) and JetBrains Mono (500–800), self-hosted via `@fontsource` (no Google Fonts call).
- Data: typed TS modules or JSON (start from `content/site-data.json`). Put each blog, project and thought in a content file with a `kind` field (`card` or `explainer`) so some items can later get an in-site explainer page and others just link out.
- Hosting: **GitHub Pages** (add `404.html` fallback copy) or **Cloudflare Pages** (free; private repos supported). If the repo is private and you want Pages, use Cloudflare or GitHub Pro.

## 4. Behaviour spec (the part screenshots can't show)

1. **Key press:** on click, key translates down 6px (desktop) / 4px (mobile), shadow shrinks, background becomes that section's colour (see tokens). ~80 ms ease. Release on route change. Add a subtle click sound only if opt-in (off by default).
2. **Screen transition:** content fades and slides up ~12 px, 200 ms. A faint scanline or flicker is optional. Respect `prefers-reduced-motion`.
3. **◀ ▶ keys:** step to previous or next *item within the current page* (for example the next role on Experience, the next card on Projects), and wrap. On Home they step between sections.
4. **Action button:** acts on the selected/highlighted item (orange outline `.card.on`). With nothing selected it performs the page default.
5. **Selection:** one item per list is always selected (first by default). Clicking a card selects it. Clicking an already selected card opens it.
6. **Filters (Projects, Blogs):** chips are toggles. "All" clears. Filtering animates cards out and in. Blogs also has a text search. Keep state in the URL query (`?tag=Go&q=...`) so views are shareable.
7. **Keyboard:** digits 1–6 jump to sections, ←/→ step, Enter triggers the action button, `/` focuses search. Show these in a small help overlay (`?`). Everything must also work with Tab and visible focus rings.
8. **Thoughts data:** the old site fetched the Substack RSS at build time via a git pre-commit hook. In the new build, fetch `https://rayancrasta.substack.com/feed` in a **build script** (`prebuild`) and write JSON. Fall back to the committed snapshot if the fetch fails. Rebuild the site on a schedule (GitHub Actions cron, daily) so new posts appear. Do not fetch from the browser, because of CORS.
9. **YouTube:** embed lazily (thumbnail, then iframe on click).
10. **Images:** blog thumbnails are `object-fit: cover`. The MindIt logo is `contain` on a dark tile. Use `loading="lazy"` and set width and height.

## 5. Responsive plan (must work from 360 px to 4K)

See `DESIGN_SPEC.md` §5 for exact rules. In short:

- **≥1100 px:** the full device as in the desktop screenshots. The device is centred and scales to fit the viewport height (scale down, never crop).
- **700–1099 px (tablet):** the same device, narrower. Home becomes one column. The Projects grid goes 4 → 3 → 2 columns. Keys stay in a single row below the screen.
- **<700 px (phone):** see `screenshots/mobile_*.png`. The screen becomes a **scrolling content pane**. Below it are a full-width action button and a **6-key bar docked to the bottom** with an icon above each short label. The ◀ ▶ keys are dropped (swipe left or right on the screen instead). Chips and filters scroll horizontally. The page, not the device, scrolls on long content such as Blogs.
- Touch targets ≥ 44 px. Text ≥ 12 px. No horizontal page scroll at 360 px.
- If JS fails, content must still be readable: pre-rendered HTML with plain links for navigation.

## 6. Suggested build order

1. Scaffold the repo, tokens (CSS vars), fonts, `Device` shell (screen, key bar, action button), routing and pre-render.
2. `Key`, `Chip`, `Card`, `StatLine`, `SectionLabel` components, with a small page at `/_kit` showing every state (default, hover, pressed, selected, focus).
3. Pages in order: Home → Projects → Blogs → Experience → Thoughts → Contact → Dhundra.
4. Selection, ◀ ▶, action button and keyboard behaviour.
5. Phone layout and tablet layout, then test at 360 / 390 / 768 / 1024 / 1440 / 1920.
6. Thoughts build script and the scheduled rebuild.
7. SEO: titles, meta, OG images, sitemap, canonical URLs, redirects. Plus analytics, favicon (`content/images/profile/favicon.ico`) and Lighthouse pass.
8. Cutover (see §7).

## 7. Cutover

1. Keep the Hugo site live until the React build reaches parity.
2. Preview on the private repo's own Pages or Cloudflare preview URL.
3. Switch: either push the built site to `rayancrasta/rayancrasta.github.io`, or point the custom domain (`rayancrasta.com`, CNAME) at the new host. Check HTTPS works after the DNS change.
4. Verify every old URL in §2 returns 200, then submit the sitemap.

## 8. Open questions to settle early

- Static pre-render approach: `vite-react-ssg` vs Astro islands.
- Whether to add the theme dial in v1 (the CSS variables make it cheap).
- Whether any blog or project gets an in-site **explainer** now, or all link out for v1. The `kind` field keeps both open.
- Real content for the placeholders listed in §2.

## 9. Not verified

- The mockups are static, with no interaction tested.
- The phone mockup covers only Home, Projects and Blogs. The other pages should follow the same pane pattern (card or list stacked in one column).
- Tablet has no mockup. It follows the rules in `DESIGN_SPEC.md` §5 and needs a visual check.
- Contrast, keyboard navigation and screen-reader behaviour haven't been tested.
