# Linear UI Design System (`DESIGN.md`)

> Practical design system specification extracted directly from live `https://linear.app` pages and paired with full-page desktop (`1440×900`) screenshots in [`screenshots/`](./screenshots/) and mobile (`390×844`) screenshots in [`screenshots/mobile/`](./screenshots/mobile/). Use alongside [`tokens.css`](./tokens.css).

---

## 1. Design Philosophy & Visual Atmosphere

Linear's interface is **dark-native**, not a light theme inverted:
- **Near-black canvas, never flat `#000000`:** Marketing floors sit on `#010102` and app surfaces on `#08090a`.
- **Luminance ladder over drop shadows:** Depth comes from subtle 4–6% lightness steps (`#08090a` → `#0f1011` → `#141516` → `#191a1b`) separated by `1px` translucent hairlines (`rgba(255, 255, 255, 0.05–0.08)`).
- **Restrained color budget:** 90%+ of the viewport is neutral charcoal and mercury white (`#f7f8f8`). Chromatic accents (`#5e6ad2` / `#7170ff` indigo, plus semantic status dots) are reserved for brand anchors, focus rings, and data states.
- **High-contrast inverted CTAs:** Primary marketing buttons use a crisp off-white pill (`#e5e5e6` → `#ffffff` on hover) with dark `#08090a` text so they pop cleanly off dark surfaces without glowing gradients.

---

## 2. Color System & Surface Ladder

### Backgrounds & Elevation
| Token | Value | Usage |
|---|---|---|
| `--color-bg-marketing` | `#010102` | Deep marketing page floor |
| `--color-bg-primary` / `level-0` | `#08090a` | Primary app/page canvas |
| `--color-bg-panel` / `level-1` | `#0f1011` | Sidebars, bento panels, pricing cards |
| `--color-bg-level-2` / `tint` | `#141516` | Nested cards, hovered rows, code blocks |
| `--color-bg-level-3` | `#191a1b` | Elevated popovers, dropdowns |
| `--color-bg-secondary` | `#1c1c1f` | Secondary buttons, pill containers |
| `--color-bg-tertiary` | `#232326` | Interactive hover fills |
| `--color-bg-translucent` | `rgba(255, 255, 255, 0.05)` | Subtle glassmorphic badges & secondary CTAs |
| `--header-bg` | `rgba(11, 11, 11, 0.8)` | Sticky navbar with `backdrop-filter: blur(20px)` |

### Text Tiers
| Token | Value | Usage |
|---|---|---|
| `--color-text-primary` | `#f7f8f8` | Headings, active labels, key metrics |
| `--color-text-secondary` | `#d0d6e0` | Body copy, descriptions |
| `--color-text-tertiary` | `#8a8f98` | Subtitles, metadata, nav links |
| `--color-text-quaternary` | `#62666d` | Disabled states, muted captions, footer links |

### Borders & Hairlines
| Token | Value | Usage |
|---|---|---|
| `--color-border-translucent` | `rgba(255, 255, 255, 0.05)` | Default card & panel edges |
| `--color-border-translucent-strong` | `rgba(255, 255, 255, 0.08)` | Header bottom border, active cards |
| `--color-border-primary` | `#23252a` | Solid structural dividers |
| `--color-border-secondary` | `#34343a` | Input borders, table hairlines |

### Accents & Semantic Colors
- **Brand / Interactive:** `--color-brand-bg: #5e6ad2`, `--color-accent: #7170ff`, `--color-accent-hover: #828fff`
- **Inverted Primary CTA:** `#e5e5e6` (hover `#ffffff`) with `#08090a` text
- **Semantic Status:** Green `#27a644`, Blue `#4ea7fc`, Yellow `#f0bf00`, Orange `#fc7840`, Red `#eb5757`, Teal `#00b8cc`

---

## 3. Typography System

- **Primary Sans:** `"Inter Variable", "SF Pro Display", -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif`
  - Always enable OpenType features: `font-feature-settings: "cv01", "ss03";`
- **Monospace:** `"Berkeley Mono", ui-monospace, "SF Mono", Menlo, monospace` (`font-feature-settings: "cv01", "ss02";`)
- **Editorial Serif (e.g. `/method`):** `"Tiempos Headline", ui-serif, Georgia, serif`
- **Signature Weights:** `400` (regular), **`510`** (medium — UI labels & buttons), **`590`** (semibold — headings), `680` (bold).

### Scale & Negative Tracking
| Role | Size | Line Height | Letter Spacing | Weight |
|---|---|---|---|---|
| Display Hero (`title-6`..`title-9`) | `48px–72px` (`3rem–4.5rem`) | `1.0–1.06` | `-0.022em` | `590` |
| Section Heading (`title-4`..`title-5`) | `32px–40px` (`2rem–2.5rem`) | `1.1–1.125` | `-0.022em` | `590` |
| Card Title (`title-2`..`title-3`) | `20px–24px` (`1.25rem–1.5rem`) | `1.33` | `-0.012em` | `590` |
| Body Large (`text-large`) | `17px` (`1.0625rem`) | `1.6` | `0` | `400` |
| Body Default (`text-regular`) | `15px` (`0.9375rem`) | `1.6` | `-0.011em` | `400` |
| UI / Small (`text-small`) | `14px` (`0.875rem`) | `1.5` | `-0.013em` | `400 / 510` |
| Mini / Nav (`text-mini`) | `13px` (`0.8125rem`) | `1.5` | `-0.01em` | `510` |
| Micro / Badge (`text-micro`) | `12px` (`0.75rem`) | `1.4` | `0` | `510` |

---

## 4. Spacing, Grid & Layout Rhythm

- **4px Baseline:** `4px`, `8px`, `12px`, `16px`, `24px`, `32px`, `48px`, `64px`.
- **Containers:**
  - Standard content / pricing / docs: `--page-max-width: 1024px` with `24px` inline padding.
  - Wide marketing / bento showcases: `--homepage-max-width: 1436px` (`1344px` inner + `46px` outer padding).
  - Long-form editorial prose: `--prose-max-width: 624px`.
- **12-column CSS Grid:** Used for asymmetric bento showcases (e.g. `7fr / 5fr` or `6fr / 6fr` splits) and 4-column pricing tiers (`repeat(4, minmax(0, 1fr))`).
- **Generous vertical breathing room:** `64px–128px` between major sections so dense product UI mockups never feel cramped.

---

## 5. Borders, Radii & Elevation

- **Radii:**
  - `4px–6px`: Small chips, kbd shortcuts, table cells, checkboxes
  - `8px`: Standard buttons, inputs, dropdown items
  - `12px–16px`: Bento cards, feature panels, app preview frames
  - `9999px`: Primary/secondary marketing pills, status badges, announcement bars
- **Glassmorphic Header:** `height: 72px`, `background: rgba(11, 11, 11, 0.8)`, `backdrop-filter: blur(20px)`, `border-bottom: 1px solid rgba(255, 255, 255, 0.08)`.
- **Shadows:** Keep subtle (`--shadow-low`, `--shadow-medium`, `--shadow-high`) — rely on `1px` borders rather than heavy drop shadows.

---

## 6. Core Component Patterns

1. **Top Navigation Bar:** Left brand mark + wordmark, center 6–7 muted `13px` (`#8a8f98` → `#f7f8f8` on hover) links, right `Log in` ghost link + `Sign up` inverted white pill.
2. **Hero Section:** Optional top announcement pill (`New · Workbench →`), `44px–64px` tight-tracked headline (`#f7f8f8`), `17px` muted subtitle (`#8a8f98`), dual CTAs (`Get started` white pill + `Request a demo` translucent dark pill), anchored by a full-width tilted/framed product UI screenshot fading into `#010102` at the bottom.
3. **Bento Feature Cards:** `1px solid rgba(255, 255, 255, 0.08)` border, `#0f1011` background, `12px–16px` radius, crisp UI illustration on top or right, concise title + 1–2 line `#8a8f98` copy.
4. **Pricing Cards & Feature Matrix:** 4-column card grid (`Free`, `Basic`, `Business`, `Enterprise`) with toggleable billing pill, followed by a clean `1px` hairline comparison table grouped by category (`Core`, `Code`, `Reviews`, `AI and agent workflows`, `Security`).
5. **Footer:** 5-column link directory (`Core product`, `Features`, `Company`, `Resources`, `Connect`) in `13px` `#8a8f98` over `#08090a`.

---

## 7. Mobile UI Design System (Responsive Web & Native iOS/Android)

### 7.1 Responsive Web Breakpoints & Layout Adaptation

Linear's marketing and web surfaces adapt smoothly down to `390×844` mobile viewports using progressive token overrides:

| Breakpoint / Media Query | Token / Layout Change | Behavior |
|---|---|---|
| `max-width: 1024px` | `--homepage-outer-padding: 28px`, `--homepage-padding-inset: 8px` | Tablet gutter tightening |
| `max-width: 768px` | `--page-padding-block: 48px`, `--grid-columns: 8` | Section vertical padding tightens from `64px` to `48px`; pricing & bento grids collapse |
| `max-width: 640px` | `--header-height: 64px`, `--page-padding-inline: 16px`, `--homepage-outer-padding: 16px`, `--grid-columns: 4` | Mobile 4-column grid; `64px` compact top bar with hamburger drawer |
| `min-resolution: 2dppx` | `--border-hairline: 0.5px` | Sub-pixel hairline borders on `@2x`/`@3x` Retina displays |
| `hover: none` / `pointer: coarse` | Touch-first hit areas (`≥44px`) | Hover-only previews disabled; tap-friendly cards and drawers |

- **Mobile Header & Nav Drawer:** Top bar collapses from `72px` to `64px` (`rgba(11, 11, 11, 0.8)` + `blur(20px)`), keeping the brand mark on the left and `Log in` / `Sign up` + menu trigger on the right. Tapping the menu button opens a full-viewport (`100dvh`) dark drawer on `#08090a`.
- **Mobile Typography:** Hero `<h1>` scales down to `24px–32px` (`1.5rem–2rem`) with `font-weight: 590` and `-0.012em` to `-0.022em` tracking so headlines stay 2–3 lines without horizontal overflow.
- **Dynamic Viewport Sizing:** Full-screen overlays, drawers, and sheets use `100dvh` (`--viewport-height-full`) instead of `100vh` to prevent layout jumps when mobile browser chrome expands/collapses.

### 7.2 Native Mobile App Patterns (Linear Mobile — iOS & Android)

Linear Mobile is built natively in Swift (iOS) and Kotlin (Android) as a fast, thumb-ergonomic companion for "away from keyboard" triage and capture (see [`screenshots/07-mobile.png`](./screenshots/07-mobile.png)):

1. **Bottom Tab Bar:**
   - `56px` bar height (`--mobile-tab-bar-height`) + `env(safe-area-inset-bottom)` padding so controls clear the iOS Home Indicator and Android gesture bar.
   - Frosted surface (`rgba(11, 11, 11, 0.85)` + `backdrop-filter: blur(20px)`) with a `0.5px` top hairline (`rgba(255, 255, 255, 0.08)`).
   - 4 core thumb-zone tabs (`Inbox`, `My Issues`, `Projects`, `Search`) paired with a persistent global `Create Issue` entry point.
2. **Inbox & Swipe-to-Triage List:**
   - `#08090a` canvas, `≥52px` row height (`--mobile-list-row-min-height`), `16px` horizontal padding, and `0.5px` `#202122` row dividers.
   - Minimalist `#5e6ad2` unread indicator dot instead of heavy badges.
   - **Spring-physics swipe gestures:** Swipe right to **Snooze** (`#5e6ad2`), swipe left to **Archive / Delete** (`#eb5757`), tap to take action.
3. **Bottom Sheets (Status, Priority, Snooze Pickers):**
   - `#141516` (`--mobile-sheet-bg`) elevated surface over `rgba(0, 0, 0, 0.65)` backdrop.
   - `20px` top corner radius (`--mobile-sheet-radius`) with a centered `36×4px` drag handle (`rgba(255, 255, 255, 0.2)`).
   - `44px–48px` touch-friendly option rows with `1px` translucent dividers.
4. **Quick-Access Issue Composer:**
   - Thumb-zone ergonomic layout: `17px–20px` title field, clean body editor, and a keyboard-attached horizontal scrolling metadata pill bar (`Status`, `Priority`, `Assignee`, `Labels`, `Project`).
   - Supports **Screenshot-to-Triage**: sharing a screenshot directly into Linear pre-attaches the image and opens the composer in 1–2 taps.
5. **Touch Targets & Safe Areas:**
   - Minimum hit area of `44×44pt` (Apple HIG) / `48×48dp` (Material Design 3), with at least `8px` (`--touch-target-gap`) between adjacent interactive targets.
   - Always combine `env(safe-area-inset-*)` with baseline padding on fixed headers, bottom bars, and floating action buttons.

---

## 8. Screenshot Reference Index (`screenshots/`)

### Desktop (`1440×900`)

| File | URL | Best Used As Reference For |
|---|---|---|
| `00-homepage-hero.png` | `/homepage` (above fold) | Hero typography, navbar, inverted CTA pills, app preview framing |
| `01-homepage.png` | `/homepage` | Full marketing cadence, bento grids, logo wall, product sections |
| `02-agents.png` | `/agents` | AI agent workflows, timeline/activity UI mockups |
| `03-customer-requests.png` | `/customer-requests` | Split-pane intake & customer feedback UI |
| `04-insights.png` | `/insights` | Dark-mode charts, analytics dashboards, metric cards |
| `05-asks.png` | `/asks` | Form intake, Slack-style thread previews |
| `06-integrations.png` | `/integrations` | Integration directory grid, icon badges, category filters |
| `07-mobile.png` | `/mobile` | Mobile app showcase frames on dark canvas |
| `08-enterprise.png` | `/enterprise` | Enterprise trust grid, security badges, high-scale layout |
| `09-security.png` | `/security` | Compliance cards, structured trust documentation |
| `10-pricing.png` | `/pricing` | 4-tier pricing cards + full feature comparison matrix |
| `11-customers.png` | `/customers` | Case study cards, quote blocks, monochrome logo grids |
| `12-method.png` | `/method` | Editorial serif (`Tiempos Headline`) + numbered chapter index |
| `13-changelog.png` | `/changelog` | Release notes feed, date-anchored timeline, media embeds |
| `14-brand.png` | `/brand` | Brand guidelines, asset download cards, SVG/theme toggles |
| `15-now.png` | `/now` | Editorial blog index, article cards, category tags |
| `16-download.png` | `/download` | OS download cards (macOS, Windows, Linux, iOS, Android) |
| `17-documents.png` | `/documents` | Rich-text editor & collaborative doc UI showcase |
| `18-code.png` | `/code` | Code intelligence, diff previews, `Berkeley Mono` usage |
| `19-workbench.png` | `/workbench` | Workspace/agent orchestration UI |
| `20-signals.png` | `/signals` | Signal monitoring & alert stream layout |

### Mobile (`390×844` — `screenshots/mobile/`)
| File | URL | Best Used As Reference For |
|---|---|---|
| `mobile/00-homepage-hero.png` | `/homepage` (above fold) | `64px` mobile header, mobile hero typography (`24px–32px`), stacked CTAs |
| `mobile/01-homepage.png` | `/homepage` | Full mobile marketing cadence, 4-column bento stacking, mobile footer |
| `mobile/02-homepage-nav-open.png` | `/homepage` (nav open) | Full-viewport (`100dvh`) dark mobile navigation drawer |
| `mobile/03-mobile.png` | `/mobile` | Mobile companion showcase on `390px` viewport |
| `mobile/04-pricing.png` | `/pricing` | Stacked mobile pricing cards + responsive comparison layout |
| `mobile/05-agents.png` | `/agents` | Mobile AI agent workflows & stacked feature cards |
| `mobile/06-insights.png` | `/insights` | Mobile analytics cards & dark-mode chart stacking |
| `mobile/07-changelog.png` | `/changelog` | Single-column mobile release notes timeline |
| `mobile/08-download.png` | `/download` | Mobile OS download cards (iOS, Android, Desktop) |
| `mobile/09-documents.png` | `/documents` | Mobile rich-text & collaborative document showcase |

---

## 9. Do's & Don'ts

- **Do** use `#08090a` / `#0f1011` / `#141516` surface steps with `1px` (desktop) / `0.5px` (Retina mobile) `rgba(255,255,255,0.08)` borders.
- **Do** apply negative letter-spacing (`-0.022em` on headings, `-0.011em` on body) and `font-weight: 510` / `590` with Inter Variable.
- **Do** enforce `≥44px` (`--touch-target-ios`) / `≥48px` (`--touch-target-android`) touch targets, `env(safe-area-inset-bottom)` on bottom bars, and `100dvh` on full-height mobile drawers/sheets.
- **Don't** use generic purple-to-pink gradients, heavy blurred neon glows on every card, or pure `#000000` backgrounds with `#ffffff` borders.
- **Don't** overcrowd cards — Linear's density comes from crisp `13px–15px` UI typography and generous outer margins.

---

## 10. Attribution & Legal Disclaimer

- **Source & Credit:** The visual design language, live page layouts, and reference screenshots in this directory originate from **[Linear](https://linear.app)** by **Linear Orbit, Inc.**
- **Non-Affiliation:** This is an independent community/educational reference extracted for design study and documentation purposes. It is **not** affiliated with, endorsed by, or sponsored by Linear Orbit, Inc.
- **Intellectual Property & Trademarks:** All trademarks, brand names, logos, product names, and website screenshots remain the property of **Linear Orbit, Inc.** Proprietary typefaces referenced in this specification (`Berkeley Mono` by U.S. Graphics Company; `Tiempos Headline` by Klim Type Foundry) are **not** included in this repository and require separate commercial licenses from their respective foundries.
- **Takedown / Removal:** Rights holders may open an issue or contact the repository maintainer for immediate removal of any screenshots or reference materials.
