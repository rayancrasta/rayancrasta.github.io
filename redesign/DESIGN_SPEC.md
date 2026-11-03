# Design spec

Values come from `reference-mockup/desktop.html` and `mobile.html`. If this doc and the mockup disagree, **the mockup wins**.

## 1. Tokens

```css
:root{
  /* device (cream body) */
  --body-1:#f1ecde; --body-2:#e2ddcc;          /* body gradient */
  --stage-1:#d9d5c9; --stage-2:#a9a498;        /* page background radial */
  --key:#d9d4c3; --key-text:#6f6a58;           /* idle nav key */
  --key-sm:#cfcab8; --key-sm-text:#4a463a;     /* ◀ ▶ keys */
  /* screen */
  --bezel:#0d0e12; --bezel-ring:#2b2b2e;
  --screen:#15171d;
  --card:#1f2330; --card-hi:#222634;
  --chip:#2a2e3b; --chip-shadow:#0b0c10;
  --line:#343848;  --row-line:#232735;
  --text:#f4f1e6; --text-2:#dfe2ee; --muted:#9da2b4; --muted-2:#8e93a6; --placeholder:#6f7388;
  /* accent */
  --accent:#f28a1e; --accent-dark:#8a4a0a; --accent-light:#ffb35a; --on-accent:#1a1100;
  --video:#ef4444;                              /* ▶ video markers */
}
```

**Section key colours** (pressed state; text is white except Home, which is `#333`):

| Key | Colour |
|---|---|
| HOME | `#f4f4ee` |
| EXPERIENCE | `#3b6fe0` |
| PROJECTS | `#f28a1e` |
| BLOGS | `#3cae6a` |
| THOUGHTS | `#8b5cf6` |
| CONTACT | `#ef4444` |

**Type**
- Inter 800 for headings (tight tracking: `-0.045em` hero, `-0.02em` card titles). Inter 500 for body.
- JetBrains Mono 600–800 for labels, chips, dates, key legends. Labels are uppercase with `letter-spacing: .1–.2em`.
- Hero: 62 px/1.04 desktop, 34 px mobile. Page titles 40–68 px. Card title 15–20 px. Body 14–17 px. Mono labels 10–13 px.

**Shape and depth.** The "chunky key" look comes from a hard solid bottom shadow plus an inner top highlight:

```css
.kc   { padding:7px 13px; border-radius:10px; background:var(--chip);
        box-shadow:0 4px 0 var(--chip-shadow), inset 0 1px 0 rgba(255,255,255,.12); }
.kc.on{ background:var(--accent); color:var(--on-accent);
        box-shadow:0 4px 0 var(--accent-dark), inset 0 1px 0 rgba(255,255,255,.4); }
.card { background:var(--card); border-radius:14px;
        box-shadow:0 5px 0 var(--chip-shadow), inset 0 1px 0 rgba(255,255,255,.07); }
.card.on{ box-shadow:0 5px 0 var(--accent-dark), 0 0 0 2px var(--accent); }   /* selected */
.key  { height:84px; border-radius:16px;
        box-shadow:0 8px 0 rgba(0,0,0,.2), 0 12px 14px rgba(0,0,0,.2), inset 0 3px 0 rgba(255,255,255,.55); }
.key.pressed{ transform:translateY(6px);
        box-shadow:0 2px 0 rgba(0,0,0,.2), inset 0 3px 0 rgba(255,255,255,.4); }
.action{ background:linear-gradient(#ffb35a,#f28a1e); color:#fff;
        font:800 16px 'JetBrains Mono'; letter-spacing:.2em; }
```

## 2. Desktop device geometry (1440×900 reference)

- Device: 1360×820 at (40,40), radius 34, cream gradient, deep drop shadow.
- Screen bezel 1312×660 at (24,24) inside the device, radius 20, 10 px padding. Inner screen radius 12, padding `20px 34px`.
- Key row at y=700 inside the device: six nav keys 120 px wide, 14 px gap, starting x=24. Then ◀ ▶ (64 px wide each, at x=860 and 938), then the action key (302 px wide, x=1034).
- Top bar inside screen: wordmark `rayan.crasta` (the dot is orange) left, mono section name after a vertical divider, page counter right (`01 / 07`).
- Build it **fluid**: use the geometry as a design ratio, and scale the device to fit the viewport (see §5). Don't hard-code pixel positions.

## 3. Components

| Component | Notes |
|---|---|
| `Device` | Body, screen bezel, key row. Holds route outlet and the action-button context |
| `NavKey` | Label bottom-centred, mono 11.5 px. Pressed = section colour and translateY |
| `StepKey` | ◀ ▶, centred glyph |
| `ActionKey` | Orange gradient, label from page context |
| `Chip` (`.kc`) | Used for tech tags, filters. `on` state is orange. `big` variant is 13/24 padding, Inter 800 15 px, used for CTAs |
| `Card` (`.card`) | Container for everything on the screen. `on` = selected |
| `SectionLabel` | Mono 11 px, uppercase, `.16em`, muted. e.g. WHAT I WORK WITH, LATEST |
| `StatLine` | Big orange number (Inter 800 34 px) and muted description |
| `Thumb` | 74×52 (cards), 78×38 (blog rows), 142 px tall (project cards). Rounded 6–8 |
| `SearchBox` | 1 px `--line` border, radius 10, mono placeholder `⌕ Search blogs by title…` |
| `VideoMark` | Red ▶ at row end or `▶ VIDEO` tag |

## 4. Page layouts (desktop; see `screenshots/desktop_*.png`)

- **Home:** left column holds the avatar (76 px, orange 3 px ring), "Software Engineer", location, the hero line (`solving problems` in orange) and two big chips (See projects → [on], Read my blogs). The right column (380 px) holds WHAT I WORK WITH (9 chips: Python, FastAPI, React, React Native, Redis, MongoDB, SQL, Kafka, Azure) and FROM MY WORK (3 stat lines). The bottom strip LATEST holds 3 equal cards: newest project, newest blog, newest thought.
- **Experience:** 3 role cards across the top (selected one has the orange outline). Below: 40 px role title, company in orange, description, one big stat. Right: responsibility bullets with orange `→`. Bottom strip: education chips.
- **Projects:** filter chip row (All, Python, Go, React, FastAPI, Redis, PostgreSQL, Kafka, Android). 4-column grid of 7 cards plus a dashed "OLDER PROTOTYPES ON GITHUB ↗" tile. ★ marks Dhundra AI (has its own page). Card: 142 px thumb, name, mono tech line.
- **Blogs:** search box (280 px) and tag chips on one line. 9 list rows: thumb, date, title (one line, ellipsis), first 2 tags right-aligned, ▶ if it has a video. Selected row has a left orange bar.
- **Thoughts:** 46 px title, subtitle, search. Cards with date, title, one-line excerpt and ↗. First is selected.
- **Contact:** 66 px headline "Let's talk about *what you're building.*", paragraph, big orange email chip. Right: 5 cards (X, LinkedIn, GitHub, Medium, LeetCode), each with handle and ↗.
- **Dhundra:** left, 68 px orange title, subtitle, description, feature chips (5), tech chips (orange). Right, the 4 walkthrough videos as cards with a red ▶ chip. The real page also has a Key Features block and a Technology Stack block. Use content from `layouts/dhundra/single.html`.

## 5. Responsive rules

| Width | Layout |
|---|---|
| **≥ 1100** | Full device. Compute `scale = min(vw/1440, vh/900)` (cap at ~1.25 on big monitors) and scale the whole device. Pages keep their desktop columns. |
| **700–1099** | Device fills the width with 16 px margins. Screen is allowed to scroll internally. Home: single column (hero, then chips and stats, then latest cards in a row of 3 → stacked if < 900). Projects grid 3 columns (2 below 850). Blogs rows drop the tag column. Experience: role cards stack 3 across → horizontal scroll if < 800. Keys stay in one row; the action key shrinks to icon plus short label. |
| **< 700** | See `screenshots/mobile_*.png`. Page = flex column: screen pane (flex 1, scrolls), action button (50 px), docked key bar (6 equal keys, 54 px, icon over 8.5 px mono label: ⌂ HOME, ▤ EXP, ◧ PROJ, ✎ BLOGS, ❝ THINK, @ CONTACT). No ◀ ▶: use horizontal swipe on the pane. Hero 34 px. Projects grid 2 columns. Blogs rows become cards (56×44 thumb). Filter chips scroll horizontally. Top-bar page counter is hidden. |

Always:
- Use `100dvh` (not `100vh`) for the phone layout, and add `env(safe-area-inset-bottom)` padding under the key bar.
- Touch targets ≥ 44 px, visible focus ring (2 px accent outline, 2 px offset).
- `prefers-reduced-motion`: replace the slide and press animations with instant state changes.
- `prefers-color-scheme` is not used: the screen is always dark.

## 6. Motion

| Interaction | Spec |
|---|---|
| Key press | translateY 6 px, shadow collapse, 80 ms ease-out. Colour fills in over 120 ms |
| Page change | outgoing content fades (100 ms), incoming slides up 12 px and fades in (200 ms) |
| Hover (desktop) | chips and cards lift 2 px, brightness +4% |
| Stats | count up once on first view (600 ms), skipped if reduced motion |
| Home hero | optional blinking caret after "them." |

## 7. Do and don't

- Do keep the screen the focus. Keys are navigation only.
- Don't add extra buttons, knobs or toggles to the body in v1.
- Don't use stock-template card styles. Keep the hard-shadow keycap look everywhere.
- Don't use Three.js or heavy canvas in v1.
